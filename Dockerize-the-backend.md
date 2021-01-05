1. Copy the file [coexp_api.R](https://github.com/SoniaRuiz/coexp-website/blob/master/coexp_api.R) into your folder. In this example, we will copy it into the folder '/var/www/R-coexp'.

2. Generate a Dockerfile with the following content and place it within the folder '/var/www/R-coexp'. This example contains the basic commands to install the ROSMAP networks from the family of CoExpNets R packages. This is just an example, so please modify the following file to install any other R package you may need. 

```console
FROM rocker/tidyverse

RUN R -e "install.packages('plumber')"
RUN R -e "install.packages('BiocManager')"

RUN R -e "BiocManager::install('preprocessCore')"
RUN R -e "BiocManager::install('impute')"
RUN R -e "BiocManager::install('GO.db')"
RUN R -e "BiocManager::install('sva')"
RUN R -e "BiocManager::install('GOSim')"
RUN R -e "install.packages(c('swamp'), repos='http://cran.rstudio.com/', dependencies=T)"
RUN R -e "install.packages(c('outliers'), repos='http://cran.rstudio.com/', dependencies=T)"
RUN R -e "install.packages(c('WGCNA'), repos='http://cran.rstudio.com/', dependencies=T)"
RUN R -e "install.packages(c('flashClust'), repos='http://cran.rstudio.com/', dependencies=T)"
RUN R -e "install.packages(c('gProfileR'), repos='http://cran.rstudio.com/', dependencies=T)"

RUN R -e "devtools::install_github('juanbot/CoExpNets', force=T)"
RUN R -e "devtools::install_github('juanbot/CoExpROSMAP', force=T)"

WORKDIR /app
RUN R -e "install.packages(c('WGCNA'), repos='http://cran.rstudio.com/', dependencies=T)"

COPY coexp_api.R /app

RUN mkdir -p /app/toms

RUN R -e "library(CoExpNets); \
library(CoExpROSMAP); \
library(WGCNA); \
CoExpROSMAP::initDb(mandatory=T); \
CoExpNets::getModuleTOMs(tissue='ad',beta=8,out.path='/app/toms/',which.one='CoExpROSMAP'); \
CoExpNets::getModuleTOMs(tissue='notad',beta=8,out.path='/app/toms/',which.one='CoExpROSMAP'); \
CoExpNets::getModuleTOMs(tissue='probad',beta=8,out.path='/app/toms/',which.one='CoExpROSMAP'); \
CoExpNets::getModuleTOMs(tissue='allsamples',beta=8,out.path='/app/toms/',which.one='CoExpROSMAP')"


EXPOSE 8800
ENTRYPOINT ["R", "-e", "r <- plumber::plumb('/app/coexp_api.R'); r$run(host='0.0.0.0',port=8800)"]

```

3. Build the docker image. The resulted image will contain the dockerized version of the backend of CoExp Web Application (i.e. the family of CoExpNets R packages):

```console
sudo docker build -t coexp:r -f Dockerfile .
```

4. Run the 'coexp:r' docker image:

```console

sudo docker run --rm -p 8800:8800 coexp:r

```

5. Test the docker image is working correctly:

```console

curl "http://localhost:8800/getNetworkCategories"

```


