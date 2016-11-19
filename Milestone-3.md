1. Load Balancing
> For this, we first created multiple instances and deployed our micro-services in each of the instances. We have used Apache Zookeeper to route the requests to the services present in the instances in a Round Robin fashion. Apache Zookeeper, if not present on the instance is installed during deployment (from the before-install.sh script). Every time we deploy a micro-service, it registers itself on to the Zookeeper server. We have created a new micro-service to delegate or route the incoming requests to the respective service end points. This router is invoked by the gateway which then receives the URL to send the request to. 

2. Fault Tolerance
> Each of the instance has its own Zookeeper server which makes a note of the other two Zookeeper servers. Thus, it knows when a container or an instance goes down and does not route any requests to the failed component. Once the container comes back up, the service registers itself on the respective Zookeeper server and the other Zookeeper servers get to know about this.


CI/CD Instructions -
==============================

Prerequisite - MySQL and Mongo are installed in the EC2 instance.

* Each one of the micro-services (Gateway, Route Manager, Registry, Data Ingestor, Storm Detector, Storm Clustering, Forecast Trigger, Run Weather Forecast) is created in a seperate branch under master in our repository (TeamAviato - https://github.com/airavata-courses/TeamAviato). 
* We have used Travis CI to continuously integrate and Amazon AWS to continuously deploy the changes made to the system.
* Each feature branch has a .travis.yml and appspec.yml file which provide build instructions along with deploy instructions. 
* Make a change to the Deploy.txt file under each branch (one at a time) to trigger the Travis CI build.
* Once the build is successful, it will start deploying on Amazon AWS.
* The artifacts (zip files) will be uploaded to the S3 bucket and deployed to the EC2 instance.
* The containers will get created. The Registry, Gateway and Route Manager micro-services are considered to be single point of failure. The other micro-services will be deployed to all three instances (1 Oregon and 2 Ohio) and register themselves on the Zookeeper servers.
