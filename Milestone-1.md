User Interface -
> The UI, being the end point to the system, accepts the Station, Date and Time from the user and passes it on to the Data Ingestor. It also displays the output generated. Another functionality of the UI is to allow the user to query the database for his or her previous logs (which is done using the Registry microservice).
The UI is served by the Gateway, using Express, Pug(Jade), and a few other Node packages.
Used [Hackathon Starter](https://github.com/sahat/hackathon-starter) as a boilerplate for this part of the project

API Gateway - 
> This is an interface between the UI and the microservices. It is used to invoke the appropriate microservices and receive response statuses from them and perform any error handling which is then displayed on the UI.
Technologies used: Node, Express, MongoDB, Passport.js and other neccessary packages. 
Used [Hackathon Starter](https://github.com/sahat/hackathon-starter) as a boilerplate for this part of the project

Microservices Implemented:

1. Microservice A - Registry
> This microservice is used to communicate with the database. We have implemented a database to store logs. Every microservice sends its logs to the registry which later commits it to the database. Also, the registry can can retrieve a list of user logs from the database.
Technology Used - Java (REST, JAX-RS)
Database Used - MySQL

2. Microservice B - Data Ingestor
> This microservice takes the inputs - Station, Date and Time from the UI and processes it to find out the filename and forms the URL which is required to process a storm.
Technology Used - Java (REST, JAX-RS)

3. Microservice C - Storm Detection
> This microservice takes the generated URL and mocks the detectection of a 3D storm. It then sends a dummy kml file to the next microservice.
Technology Used - Python (Flask)

4. Microservice D - Storm Clustering
> This microservice mocks the grouping of the storm events detected into spacial clusters. It then sends a dummy cluster to the next microservice.
Technology Used - Python (Flask)

5. Microservice E - Forecast Trigger
> This microservice decides whether we must run a weather forecast or not. We have implemented a random function (with the probability being 50%) to return 'Yes' or 'No' to the API Gateway.
Technology Used - Python (Flask)

6. Microservice F - Run Weather Forecast
> This microservice will generate dummy forecast outputs which are then displayed on the UI.
Technology Used - Python (Flask)


CI/CD Instructions -
==============================

Prerequisite - MySQL and Mongo are installed in the EC2 instance.

* Each one of the microservices (Registry, Data Ingestor, Storm Detector, Storm Clustering, Forecast Trigger, Run Weather Forecast) is created in a seperate branch under master in our repository (TeamAviato - https://github.com/airavata-courses/TeamAviato). 
* We have used Travis CI to continuously integrate and Amazon AWS to continuously deploy the changes made to the system.
* Each feature branch has a .travis.yml and appspec.yml file which provide build instructions along with deploy instructions.
* Every commit will trigger the Travis CI build. Create a TryDeploy.txt file under each branch to initiate the Travis CI/AWS Code Deploy.
* The artifacts (zip files) will be uploaded to the S3 bucket and deployed to the EC2 instance.
* Once deployed, one can test the services by opening a browser and entering the IP address of the EC2 instance along with the port number 3000. After login, by entering the required Station Name, Date and Time, the user can run the Weather Forecast. After all the services are executed, the output will then be generated on the UI. The user may also check his or her log history by clicking on the appropriate tab on the UI.