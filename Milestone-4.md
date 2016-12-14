In this Milestone, we have implemented Job Submission. The jobs are submitted asynchronously to the Mesos cluster. Every User can monitor the progress of the job and retrieve details of it. Finally, we are displaying a .gif gile that is created as a part of the job submission on our UI.

We have used Apache Mesos with Apache Aurora for the Java micro service - Data Ingestor using the Apache Thrift Framework.
Reference - [https://github.com/gouravshenoy/airavata/tree/aurora-thrift-client/modules/cloud/aurora-client](https://github.com/gouravshenoy/airavata/tree/aurora-thrift-client/modules/cloud/aurora-client)

> The status of the submitted job can be PENDING, ASSIGNED, STARTING, RUNNING, FINISHED, FAILED.
> The JOBS page on the UI will display a list of jobs submitted by the User and their corresponding status.
> If a job fails for some reason, there is a provision for the User to re-submit the job