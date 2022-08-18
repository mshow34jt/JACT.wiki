Job Anomaly Continuous Testing Suite

This is the Document that describes the Suite of containerized software for parsing, storing, doing automated analysis, and visualition of HPC systems monitoring data

The Suite consists of 4 basic containers:
At the core is a parallel datastore built on Vitess
There is an analysis container that reads in monitoring and job data, parses it and inserts it into the datastore
An web interface that provides an http query interface to the datastore
And a grafana container that provides the built plugin and example dashboards
This demonstration will assume a single host, but configuration options will allow of a multi-host implementation of the containers

![image](https://user-images.githubusercontent.com/20071427/184017704-31e278c5-f9ed-4d50-8179-f449cb50761b.png)



The initial component to be deployed is the datastore container here:
https://github.com/mshow34jt/datastore_container
This will require you to download vitess from github and install the prerequisites for building the docker local example container. The datastore container projects will overlay the actual implementation files over the Vitess example. When starting with a new installation, there are 2 example initialization scripts provided as examples to demonstrate both a 2 way sharded or a 16 way sharded database and to load the schema.
To keep the database from growing, there is an example database trim.sh that is in the /vt/local directory to delete data older than the specified date. it is to be run periodically

The second component to build is the analysis container located here:
https://github.com/mshow34jt/analysis_container
It has a base assumption of the LDMS function data, and the slurm data being available and removable from a spool directory. if the location of the datastore or authentication information has changed, the $dsn and $dsnLocal variable will need to be adjusted in checkJobs.pl in the jobmon code:
https://github.com/mshow34jt/jobmon Likewise, parsers are modified in the LDMSParsers repository
https://github.com/mshow34jt/LDMSParsers

Before the analysis will be effective at automated analysis, the database will need to be primed with some data An example file for tests and metadata are provided in /jobmon/bin within the container named tests.csv and md.csv respectively from within the container, inserttests.pl and insertmd.pl can be run with your own version of these csv files to fill out the database.
A utility is provided to compare the database's perspective of running jobs vs the most recent slurm output named runjcc. To sync the current state of jobs to the most recent slurm status, execute runjccfix

There are components that at the time of this writing are incomplete in the analysis engine:
![image](https://user-images.githubusercontent.com/20071427/185489200-5031149f-cc69-4674-9663-a21765e8dbac.png)



The 3rd component to implement is the web service container:
https://github.com/jeremyenos/wscont
detailed instructions are container within

Finally, the frontend is implemented using a standard grafana container and extended using the implementation here:
https://github.com/mshow34jt/grafana_container


Notes:
If you will be making changes to configuration files that are being cloned from the github, you will need to modify the docker or singularity container files. My suggestion would be to clone the relevant repositories, make the changes and point the docker/singularity definition to clone from the local modified copy.