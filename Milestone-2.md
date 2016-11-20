1. Security (OAuth)
> The system implements authentication primarily via a user's email address. Another way a user can login is directly via his/her Google account. If a user has already signed up via email, then he/she has to first log in and link that email as his/her Google account.
OAuth is implemented with the Passport library (http://passportjs.org/). The two authentication mechanisms used are: passport-local, and passport-google-oauth. The passport library acts as a middleware, which is called when there's a request for a path that requires authentication. Only if the middleware authenticates the request, the controller corresponding to the required view is called.

2. Containerization
> We have containerized each of the services (except for registry). The tool used is Docker. The Dockerfile contains the instructions for creating the container. We have updated Travis CI and Script files to build the docker image when ever the service is built and deployed. Once the docker image is built, it created the containers. The Data Ingestor docker image is created on Docker Hub and pulled when ever required -
[Data Ingestor Docker Hub Image](https://hub.docker.com/r/tilaks/dataingestor/). The other images are built on the EC2 instance itself.The docker containers of the three services i.e storm detector, storm clustering and forecast trigger communicate with each other using docker network which acts like a bridge between the 3 containers.In this network the containers are assigned static ip adresses, which makes it easier for one container to identify the others.

3. Multilevel Testing
> For Unit Testing, we have followed Test Driven Development (JUnit for Java services and Nosetests for Python services).  For Acceptance Testing and Capacity Testing, we have used the SOAP UI tool (graphs are included in the respective release branches).

***

URLs:

1. Gateway -
> Development: [http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:4000](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:4000)
> Test:
 
2. Registry -
> Development: [ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8080/registry/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8080/registry/)
> Test: [ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8080/registrytest/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8080/registrytest/)

3. Data Ingestor -
> Development: [http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:9000/dataingestor/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:9000/dataingestor/)
> Test: [http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:11000/dataingestor/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:11000/dataingestor/)

4. Storm Detector -
> Development: [http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8000/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8000/)
> Test: http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:9500/stormdetector/v1/service

5. Storm Clustering - 
> Development: [http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:31000/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:31000/)
> Test: http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:41000/stormclustering/v1/service/kml

6. Forecast Trigger -
> Development: [http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:32000/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:32000/)
> Test: http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:42000/forecasttrigger/v1/service/trigger

7. Run Forecast -
> Development: [http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8050/](http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:8050/)
> Test: http://ec2-35-160-243-251.us-west-2.compute.amazonaws.com:9050/runforecast/v1/service

***

CI/CD Instructions -
==============================

Prerequisite - MySQL is installed in the EC2 instance.

* Each one of the microservices (Registry, Data Ingestor, Storm Detector, Storm Clustering, Forecast Trigger, Run Weather Forecast) is created in a seperate release branch in our repository (TeamAviato - https://github.com/airavata-courses/TeamAviato). 
* We have used Travis CI to continuously integrate and Amazon AWS to continuously deploy the changes made to the system.
* Each release branch has a .travis.yml and appspec.yml file which provide build instructions along with deploy instructions.
* We have containerized all the services (except for Registry) and the Dockerfile with the instructions can be found in each of the release branches. 
* Every commit will trigger the Travis CI build. Create a TryDeploy.txt file under each branch to initiate the Travis CI/AWS Code Deploy.
* The artifacts (zip files) will be uploaded to the S3 bucket and deployed to the EC2 instance. The Docker images and containers will be created.
* Once deployed, one can test the services by opening a browser with the Gateway URL mentioned above. If the user doesn't already have an account, he or she may choose to create an account or login using their Google credentials (OAuth). After login, by entering the required Station Name, Date and Time, the user can run the Weather Forecast. After all the services are executed, the output will then be generated on the UI. The user may also check his or her log history by clicking on the appropriate tab on the UI.