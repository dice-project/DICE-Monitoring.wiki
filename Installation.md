The installation is mostly based on bash scripts. Future versions will likely be based on chef recepies and/or deb/rpm packages. Currently there are two types of supported installation procedures.

# Cloud

This type of installation is for client/cloud deployment. It installs all python modules as well as the ELK stack (ElasticSearch, logstash and kibana 4). In this particular case only local deployment is currently supported.

Download the installation script to the desired host and make it executable, example using wget and chmod
```bash
wget https://github.com/igabriel85/IeAT-DICE-Repository/releases/download/v0.1-install/install-dmon.sh && sudo chmod +x install-dmon.sh
```

Afterwards execute the installation script using sudo
```bash
sudo ./install-dmon.sh
```
**Note**: This script will clone the D-Mon repository into /opt and change the owner of this directory to ubuntu.ubuntu!

Next change directory to the newly cloned repository and run

```bash
sudo ./dmon-start.sh -i -p 5001
```

The '_-i_' flag will install all Core components of the monitoring platform (i.e. ELK stack) and sets the appropriate permissions for all folders and files. The '_-p_' flag specifies the port on which D-Mon will be deployed.

For local deployment of D-Mon one needs to issue the following command:
```bash
./dmon-start.sh -l -p 5001
```
By using '_-l_' flag it signals to the service that this is a local deployment of both ElasticSearch and Logstash server. The service will start logging into stdout.

Note: Do not execute this command as root! It will corrupt the previously set permissions and the service will be inoperable.

In case one is not interested in creating a local deployment of the service, issue the following command:

```bash
./dmon-start.sh -p 5001
```
By doing so it will only start the service and does not load the local deployment module.

Note: By default all the IP's are set to **0.0.0.0.** This can be change using the '_-e_' flag when issuing the command.

Observation: Kibana 4 service is started during the bootstrapping process. After this step one can check the service status by running:

```bash
sudo service kibana4 status
```
In order to start the top-ing service replace the status command with start, stop or restart.

# Vagrant

There are two vagrant files in this repository. The first file creates a deployment of 4 VM on which it automatically installs the Cloudera Manager suite.

The second file is a script that installs DMon and the ELK stack. This script replaces the use of '_-i_' flag in the above presented instructions. In order to create a local deployment for the DMon one has to follow the same steps as the ones previously described.

# Chef

TODO This feature is still under investigation (not scheduled for M18)


The work is a part of the [DICE](http://www.dice-h2020.eu/)
project results. 

![European Union](https://github.com/dice-project/DICE-Deployment-Service/raw/master/doc/images/EUFlag.png)