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

Prerequisite - 

> MySQL is installed in the Oregon EC2 instance.

Steps:

    #Check if MySQL is already installed
    rpm -qa | grep mysql

    if [ "$?" -ne 0 ]; then
        echo 'Installing MySQL...'
        sudo yum install -y mysql mysql-server

        echo 'Change directory to that of MySQL'
        cd /etc/rc.d/init.d/
        sudo service mysqld status
        sudo service mysqld start
	
        #Check if MySQL is already installed
        rpm -qa | grep mysql
    fi

    mysql -u root -p
    echo 'root'

    #Drop existing database
    echo 'DROP DATABASE IF EXISTS registry;'

    #Create database
    echo 'CREATE DATABASE IF NOT EXISTS registry;'

    #Use database
    echo 'use registry;'

    #Create table
    echo 'CREATE TABLE logservice(timestamp VARCHAR(45) NOT NULL,requestid TINYTEXT NOT NULL,username VARCHAR(45) NOT NULL,servicename VARCHAR(45) NOT NULL,description MEDIUMTEXT NOT NULL,PRIMARY KEY (timestamp));'

    #Exit from database
    echo 'exit;'