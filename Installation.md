## Local installation

### Make shortcuts

There is a `Makefile` at the root of the project to help you installing and running the application easily.

#### to run
make start

#### to stop
make stop

#### to log
make log


### Docker setup

The project is using Docker to manage the installation of the 4 services we mentioned in the previous part.

They are configured thanks to [Docker Composer](https://hub.docker.com/_/composer).

It is then really easy to setup the prototype locally, you just need to

1. Get the code from our Github respository
```
git clone git@github.com:datafoodconsortium/dfc-prototype-V3.git
```

2. Go to the app directory
```
cd dfc-prototype-V3.git
```

3. Call Docker Composer
```
docker-compose up --build
```

4. Access the Web application from https://localhost:8090 url


### Configuration

There is a general configuration file hosted externally to the project.

You can find it there: https://simonlouvet.github.io/config-private/DFC-Proto/config.json.

It will help to set some required static data and also the endpoints (sources) of connected platforms.



