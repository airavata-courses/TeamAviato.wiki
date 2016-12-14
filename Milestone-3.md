1. Load Balancing
> For this, we first created multiple instances and deployed our micro-services in each of the instances. We have used Apache Zookeeper to route the requests to the services present in the instances in a Round Robin fashion. Apache Zookeeper, if not present on the instance is installed during deployment (from the before-install.sh script). Every time we deploy a micro-service, it registers itself on to the Zookeeper server as an Ephemeral Node. We have created a new micro-service to delegate or route the incoming requests to the respective service end points. This router is invoked by the gateway which then receives the URL to send the request to. 

2. Fault Tolerance
> Each of the instance has its own Zookeeper server which makes a note of the other two Zookeeper servers. Thus, it knows when a container or an instance goes down and does not route any requests to the failed component. Once the container comes back up, the service registers itself on the respective Zookeeper server and the other Zookeeper servers get to know about this. 

To test the Fault Tolerance feature, we can stop any of the containers on one of the instances.

SSH into _ec2-user@ec2-52-15-57-97.us-east-2.compute.amazonaws.com_ and execute the following command - 

    sudo docker stop api-di

Now, if we open the Browser and try to hit the service, it should work as the service is still running on the other two instances (Zookeeper servers)

In our architecture, the API Gateway microservice is highly available. However, it is a single point of failure. Gateway can be accessed at http://ec2-35-164-24-104.us-west-2.compute.amazonaws.com:4000/ .

Load Test Results are available [here](https://github.com/airavata-courses/TeamAviato/tree/M3-Capacity-Test-Results).

Zookeeper installation steps:

	echo 'check if Zookeeper is installed'
	install_dir="/usr/local"
	dir="/usr/local/zookeeper-3.4.8"
	if [ ! -d "$dir" ] ; then
		cd "$install_dir"
		sudo wget http://www-us.apache.org/dist/zookeeper/zookeeper-3.4.8/zookeeper-3.4.8.tar.gz
		sudo tar xzf zookeeper-3.4.8.tar.gz
		sudo rm zookeeper-3.4.8.tar.gz
		cd "$dir/conf"
		sudo touch zoo.cfg
		sudo chmod 777 zoo.cfg
		echo "tickTime=2000" > zoo.cfg
		echo "initLimit=10" >> zoo.cfg
		echo "syncLimit=5" >> zoo.cfg
		echo "dataDir=/var/lib/zookeeper" >> zoo.cfg
		echo "clientPort=2181" >> zoo.cfg
		echo "server.1=52.15.57.97:2888:3888" >> zoo.cfg
		echo "server.2=52.15.40.136:2888:3888" >> zoo.cfg
		echo "server.3=35.164.24.104:2888:3888" >> zoo.cfg
	fi

	cd "$dir/bin"
	./zkServer.sh stop
	./zkServer.sh start
