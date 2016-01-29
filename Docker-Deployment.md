
Pre-requisites:
 * Install [Docker Toolbox](https://www.docker.com/products/docker-toolbox)

# Non-development Local Deployment
The process of deploying feature service is very easy if you are only concerned with deploying the feature service locally but not developing code.

  * Download the [docker-compose.yml](https://github.com/nmdp-bioinformatics/service-feature/blob/master/docker/docker-compose.yml) file.
```
curl -LO https://github.com/nmdp-bioinformatics/service-feature/raw/master/docker/docker-compose.yml
```
  * Start up the docker containers.
This could take a while the *first time* you deploy as the various images need to be downloaded. The subsequent startups should be a lot faster. 
```
docker-compose up -d
```
  * Get the default machine's IP address. 
If you're using Docker Toolbox, you need to get the IP address of the machine the docker services are deployed in.
```
docker-machine ip default
```

Open your browser to the address returned from the last step. 
 * The service endpoint is on port 80. You should be able to find the Swagger Interface to the service there as well.
    eg. [http://192.168.99.100](http://192.168.99.100)
 * The health endpoint is on port 81.
    eg. [http://192.168.99.100:81](http://192.168.99.100:81)
 * The phpMyAdmin interface is on port 8080
    eg. [http://192.168.99.100:8080](http://192.168.99.100:8080)

# Development Local Deployment
If you are interested in modifying the feature service code, you would want to follow the following steps to deploy.

Pre-requisites:
 * Java JDK 7 or 8
 * Apache Maven
 * Git

  * Checkout the code from GitHub.
```
git clone https://github.com/nmdp-bioinformatics/service-feature
```

  * Modify the software as needed.

  * Build the project.
```
mvn clean package
```

  * Copy the JAR artifact( Database backed service) to the docker folder
```
cp -v  dropwizard-jdbi/target/feature-dropwizard-jdbi-*-SNAPSHOT.jar docker/feature-dropwizard.jar
```

  * Build the docker image from the newly built service. Don't forget the period (.) at the end.
```
cd docker
docker build -t feature-service:1.0.5-SNAPSHOT .
```

  * Deploy the newly-minted service.
```
docker-compose -f docker-compose-dev.yml up -d
```
  * Get the default machine's IP address. 
If you're using Docker Toolbox, you need to get the IP address of the machine the docker services are deployed in.
```
docker-machine ip default
```

Open your browser to the address returned from the last step. 
 * The service endpoint is on port 80. You should be able to find the Swagger Interface to the service there as well.
    eg. [http://192.168.99.100](http://192.168.99.100)
 * The health endpoint is on port 81.
    eg. [http://192.168.99.100:81](http://192.168.99.100:81)
 * The phpMyAdmin interface is on port 8080
    eg. [http://192.168.99.100:8080](http://192.168.99.100:8080)

# Production Deployment