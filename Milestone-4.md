In this Milestone, we have implemented Job Submission. The jobs are submitted asynchronously to the MESOS Cluster. Every User can monitor the progress of the job and retrieve details of it. Finally, we are displaying a .gif gile that is created as a part of the job submission on our UI.

We have used Apache MESOS with Apache AURORA using the Apache Thrift Framework.
Reference - [https://github.com/gouravshenoy/airavata/tree/aurora-thrift-client/modules/cloud/aurora-client](https://github.com/gouravshenoy/airavata/tree/aurora-thrift-client/modules/cloud/aurora-client)

> The status of the submitted job can be PENDING, ASSIGNED, STARTING, RUNNING, FINISHED, FAILED. The JOBS page on the UI will display a list of jobs submitted by the User and their corresponding statuses. If a job fails for some reason, there is a provision for the User to re-submit the job.

There is a MESOS master node which manager two MESOS slave nodes. Each of these nodes run as dockers. The ZOOKEEPER decides on which slave gets the job creation.

We have modified our Data Ingestor JAVA micro service in order to submit a Job to the MESOS Cluster. We run a couple of **_docker run_** commands as processes and pass them to the Apache AURORA client for Job creation. We also have a method to retrieve the details of the Job such as the status and files created on the node. We can also monitor the status of the Job on the MESOS master's Scheduler. Also, we must retrieve a file (.gif) from the MESOS slave node on which the Job is created.

The details passed to the MESOS master node for Job creation -

1. Role: ‘team-aviato’
2. Environment: ‘devel’
4. CPU: 0.2
5. RAM: 400 MB
6. DISK: 400 MB

> Once you Login to [http://ec2-35-164-24-104.us-west-2.compute.amazonaws.com:4000/](http://ec2-35-164-24-104.us-west-2.compute.amazonaws.com:4000/), you can enter the Station Name, Date and Time to trigger the Job creation. The Job Creation Successful/Unsuccessful message pops up at the top. One can check the status of the Job created by clicking on the JOBS Tab on the top of the page. Once Completed, the .gif file's link is displayed on the UI and you can view the same. Following is a screenshot of the successfully retrieved .gif file -

![https://drive.google.com/file/d/0B0RhpRuTSPTdSU5oSF9CUWhqSEk/view?ths=true](https://drive.google.com/file/d/0B0RhpRuTSPTdSU5oSF9CUWhqSEk/view?ths=true)
