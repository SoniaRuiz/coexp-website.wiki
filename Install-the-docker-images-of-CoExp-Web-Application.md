# How to install a dockerized version of the CoExp Web Application

This tutorial contains the instructions to install a local version of the CoExp Web Application by making use of the Docker technology.
All the commands shown in this document have been tested in a Ubuntu18.04 machine.

## Software requirements

Before downloading the CoExp Docker images, we first need to prepare the environment for the correct execution of Docker.

Let's download/fetch new versions of the packages that are already installed in our Linux machine (all these commands have been tested in a Ubuntu18.04 machine):

```console
$ sudo apt update
$ sudo apt upgrade
```

*curl* is a tool used to transfer data. We will make use of it later when we download the CoExp Docker images.
To install *curl* in the machine:

```console
$ sudo apt install curl
$ sudo curl --version
```

Now, we are ready to install the Docker technology in the machine. So, let's download it:

```console
$ sudo apt install docker.io
```

Once the Docker installation has finished, we can enable and start it. The last instruction *sudo docker --version* will return the current Docker version installed: 
```console
$ sudo systemctl start docker
$ sudo systemctl enable docker
$ sudo docker --version
```

Finally, we need to install Docker-compose (more info [here](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04)). Docker-compose is a brach of the Docker technology, which allows communicating different Docker images between them:
```console
$ sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
$ docker-compose --version
```

## Downloading the Docker images of CoExp Web Application

If everything has gone as expected, the system should now be ready to download the two CoExp Docker images.

First, let us download the docker image corresponding to the user interface (UI) of the CoExp Web Application:

```console
$ sudo docker pull soniaruiz/coexp:ui
```

Let's now download the docker image that corresponds to the back-end of the CoExp Web Application. Two different docker images are here available:

1. **Complete version**: this docker image contains the totality of all CoExp networks, and it is about ~4.5GB of size. Additionally, the plot functionality is not available in this extended version.
2. **Lite version**: this smaller docker image contains only the ROSMAP co-expression network. This image is about ~1.3GB of size.

Depending on which image you are interested in, the commands to execute are:

To download the complete version:
```console
$ sudo docker pull soniaruiz/coexp:r
```

To download the lite version:
```console
$ sudo docker pull soniaruiz/coexp:r-lite
```

## Using Docker-Compose to build the images

The next step is to make communication possible between the docker image that contains the UI and the docker image that contains the back-end. For that purpose, we need to download this [**docker-compose.yml**](https://github.com/SoniaRuiz/IPDGC/blob/master/complete/docker-compose.yml) file (in case you have opted by the complete backend version), or this [**docker-compose.yml**](https://github.com/SoniaRuiz/IPDGC/blob/master/lite/docker-compose.yml) file (if you have opted by the r-lite version). In any case, this file will make possible the correct communication between the two Docker images that we mentioned before.

![Docker CoExp architecture](https://github.com/SoniaRuiz/IPDGC/blob/master/docker_coexp_architecture.png?raw=true)

Additionally, the location of the downloaded **docker-compose.yml** file is not really important, but we recommend to place it in your **Home** folder (in case you are using a Linux machine).

Once the download has finished, use the following command to execute the **docker-compose** file and, therefore, to run your own Docker CoExp webpage:
```console
$ sudo docker-compose up
```

## Testing the final result

Finally, to test whether the execution has been correct, please disable your Internet connection and type the following URL into the address bar of your browser:
```console
http://localhost:8088/
```

If everything has gone as expected, you should now be able to visualize your dockerized version of the CoExp Web Application in your browser. Congratulations!

