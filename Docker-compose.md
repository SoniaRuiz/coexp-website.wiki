1. To establish communication between both docker images, it is first necessary to generate a file called 'docker-compose.yml'. The 'docker-compose.yml' file could have the following content:

```console
version: '3.4'

services:
  mvccoexp:
    image: coexp:ui
    ports:
      - "8088:80"
  rcoexp:
    image: coexp:r
    ports:
      - "8800:8800"

```

2. Execute the docker-compose file:

```console
docker-compose up
```

3. To test this configuration works, disable your Internet connection and try the following URL:

```console
localhost:8088
```

If everything has gone as expected, you should now be able to work with your local (and dockerized) version of CoExp Web Application.