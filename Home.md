# Overview
This document covers topics about aws-mock's introduction, usage, deployment and testing with photon-model.

#What is aws-mock?
* [aws-mock](https://github.com/treelogic-swe/aws-mock) is an open source tool for testing essential AWS services in a mock EC2 environment. aws-mock is a pure servlet web application, conforming to the protocols described in the WSDL defined by AWS.
* aws-mock allows a client side applications of AWS to test all their interfaces that work with EC2 APIs without accruing any cost.
* For performance related work, it is easy to determine the latency of the real AWS APIs as aws-mock when running locally can be used to emulate ~0 network latency.

#Why aws-mock?
aws-mock is useful in many cases, for example, it can save time and money.

Running a large number of instances on AWS costs a lot of money and time. [TestAWSEnumerationAtScale](https://github.com/vmware/photon-model/blob/master/photon-model-adapters/aws/src/test/java/com/vmware/photon/controller/model/adapters/awsadapter/TestAWSEnumerationAtScale.java) is a test for running large amount of instances, so in order to save time and money, we need aws-mock to mock the essential AWS operations.

#How to use it?
Use the command to get,  build and run aws-mock itself.
```
git clone https://github.com/treelogic-swe/aws-mock.git
cd aws-mock
gradle jettyRun
```
That's all.
Now aws-mock can be accessed by http://localhost:8000/aws-mock/ec2-endpoint/
Examples can be found [here](https://github.com/treelogic-swe/aws-mock/tree/master/example)

#Use aws-mock with photon-model
Now aws-mock is almost compatible with photon-model, to use it we just need to make small changes.

##1. Set up aws-mock for photon-model

In order to use aws-mock, a mock AWS EC2 client is necessary. So we need to set the **aws-mock flag** and mock **EC2 endpoint**. We can use JVM xenon property for the setup:
```
-Dxenon.isAwsClientMock=true
-Dxenon.awsMockEndpointReference=http://<ip-address>:<port>/aws-mock/ec2-endpoint/
```

##2. Docker for aws-mock
###2.1 Deploy your own aws-mock docker container
1. **Build and tag aws-mock docker image**

   **(1) Clone aws-mock source code**
   ```
   git clone https://github.com/treelogic-swe/aws-mock.git
   ```
   **(2) Add placement value in property file**

   [aws-mock-default.properties](https://github.com/treelogic-swe/aws-mock/blob/master/src/main/resources/aws-mock-default.properties) provides the default properties. In order to make it compatible with photon-model, follow the two steps:

   - Create user-defined properties file **"aws-mock.properties"** in this [directory](https://github.com/treelogic-swe/aws-mock/tree/master/src/main/resources).
   - Add the property "ec2.placement=us-east-1a" in "aws-mock.properties".

   **(3) Run the build & tag command**

   Dockerfile for aws-mock already exists [here](https://github.com/treelogic-swe/aws-mock/blob/master/Dockerfile).

   ```
   $ cd aws-mock
   $ docker -H <ip-address>:<port> build --tag=aws-mock .
   ```
   Now with command: ```docker -H <ip-address>:<port> images``` we can see aws-mock image is created.

2. **Run aws-mock docker container**
   Use the command to run:
   ```
   $ docker -H <ip-address>:<port> run -d -p 8000:8000 --name aws-mock
   ```
   That’s the mock EC2 endpoint:
   http:///<ip-address>:<port/>/aws-mock/ec2-endpoint/

##3. Run aws-mock with photon-model scale test
To run TestAWSEnumerationAtScale with aws-mock, use the command below:
```
mvn -U  -DfailIfNoTests=false  -Dtest=TestAWSEnumerationAtScale -Dxenon.isAwsClientMock=true -Dxenon.awsMockEndpointReference=http://<ip-address>:<port>/aws-mock/ec2-endpoint/ -Dxenon.isMock=false -Dxenon.instanceCountAtScale=1000 -Dxenon.modifyRate=10 -Dxenon.errorRate=5 test
```
Here we set the aws-mock flag and mock EC2 endpoint.

##4. Performance
Testing with aws-mock is much faster than the real AWS.
Based on the latest (Aug 12, 2016) Jenkins job's result, here is the comparision of running TestAWSEnumerationAtScale:
* For real AWS, TestAWSEnumerationAtScale takes about **43 seconds** to run 1000 instances.
* For aws-mock, the time is about **1.3 seconds**.
