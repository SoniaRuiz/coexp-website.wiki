1. Download the web from Github and build the libraries. In this example, the Github repo will be downloaded in the '/var/www/CoExp_docker' path:

```console

cd /var/www/CoExp_docker
sudo rm -R CoExp_Web
sudo git clone --branch master https://github.com/SoniaRuiz/CoExp_Web.git
cd CoExp_Web
sudo dotnet publish -f netcoreapp2.1 -c Release

```


2. Generate a Dockerfile with the following content (the Dockerfile will be placed in the '/var/www/CoExp_docker' path):


```console

FROM mcr.microsoft.com/dotnet/core/sdk:2.1-alpine AS build
WORKDIR /mvc

COPY CoExp_Web/bin/Release/netcoreapp2.1/publish/ mvc/
ENTRYPOINT ["dotnet", "mvc/CoExp_Web.dll"]
```


3. Build the docker image:

```console

cd /var/www/CoExp_docker
sudo docker build -t coexp:ui -f Dockerfile .

```


4. Run the docker image to test it works: 

```console

sudo docker run --rm -p 8500:80 coexp:ui

```

