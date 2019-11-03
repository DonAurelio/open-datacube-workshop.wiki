### Introduction

We will use a Docker container as a development environment. You will be able to setting up docker using the commands described below. At the end of this section you will have a container ready for the analysis of satellite images.

### Install Docker

Update the source list

```sh 
sudo apt-get update
```

Install the ubuntu distribution of docker

```sh 
sudo apt-get install docker.io
```

Create the **docker** group

```sh 
sudo groupadd docker
```

Add the current user to the docker group

```sh 
sudo usermod -aG docker $USER
```

Reboot your system 

```sh 
sudo reboot now
```

### Setting up Open Datacube

Create a directory to work with OpenDatacube related projects

```sh 
mkdir datacube && cd  datacube
```

Run the open datacube container, **Note:** if you are asked for a password don't worry this is provided automatically, you only have to wait a few seconds.

```sh 
docker run -it --name datacube -p 8888:8888 -v ${PWD}:/home/datacube/shared donaurelio/open-datacube:1.6.1-stand-alone bash
```

You will get something like, you don't need to provide a password, this is just information that is provided by the container during the initialization process.

```sh 
[sudo] password for datacube: 
*** Create datacube Database ***
CREATE ROLE
ALTER ROLE
ALTER ROLE
ALTER ROLE
CREATE DATABASE
GRANT
datacube@f66280b3439c:~$
```

Create the open datacube database tables 

```sh
datacube -v system init

2019-11-03 02:56:41,462 144 datacube INFO Running datacube command: /usr/local/bin/datacube -v system init
Initialising database...
2019-11-03 02:56:41,567 144 datacube.drivers.postgres._core INFO Ensuring user roles.
2019-11-03 02:56:42,017 144 datacube.drivers.postgres._core INFO Creating schema.
2019-11-03 02:56:42,019 144 datacube.drivers.postgres._core INFO Creating tables.
2019-11-03 02:56:43,188 144 datacube.drivers.postgres._core INFO Adding role grants.
2019-11-03 02:56:43,198 144 datacube.index.index INFO Adding default metadata types.
Created.
Checking indexes/views.
2019-11-03 02:56:43,381 144 datacube.drivers.postgres._api INFO Checking dynamic views/indexes. (rebuild views=True, indexes=False)
Done.
```

Check that everything is working well, that is the open datacube cube is able to connect to the database

```sh 
datacube system check

Version:       1.6.1+0.gee3c3d81.dirty
Config files:  /opt/custom-config.conf
Host:          localhost:5432
Database:      datacube
User:          cube
Environment:   None
Index Driver:  default

Valid connection:	YES
```

Clone the following repository. This repository contains files and scripts that will be used during the workshop

```sh
git clone https://github.com/DonAurelio/open-datacube-workshop.git
```