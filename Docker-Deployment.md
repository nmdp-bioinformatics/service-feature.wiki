
**Pre-requisites:**
 * Install [Docker](https://www.docker.com/get-docker)

# Non-development Local Deployment
The process of deploying our feature service is very easy if you are only concerned with deploying the feature service locally but not developing code.  

First start off by downloading the [docker-compose.yml](https://github.com/nmdp-bioinformatics/service-feature/blob/master/docker/docker-compose.yml) file with the following command.

```
curl -LO https://github.com/nmdp-bioinformatics/service-feature/raw/master/docker/docker-compose.yml
```
Next, issue the docker-compose command to start up the necessary docker containers.
```
docker-compose up -d
```

**Note:** This could take a while the *first time* you deploy as the various images need to be downloaded. The subsequent startups should be a lot faster. 

Upon successfully completing these easy steps the feature service should then be accessible through your localhost.
 * The service endpoint is on port 80. You should be able to find the Swagger Interface to the service there as well.
   * http://localhost:80
 * The health endpoint is on port 81.
   * http://localhost:81
 * The phpMyAdmin interface is on port 8080
   * http://localhost:8080

# Development Local Deployment
If you are interested in modifying the feature service code, you will want to follow the following steps.

**Pre-requisites:**
 * [Java JDK 7 or 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
 * [Apache Maven](https://maven.apache.org/download.cgi)
 * [Git](https://git-scm.com/downloads)
 * An Integrated Development Environment of your choice.

Firstly, you will need to clone the feature service repository from GitHub. You can do this easily with the following command.
```
git clone https://github.com/nmdp-bioinformatics/service-feature
```
Next, in your command line, move to your newly created directory.
```
cd service-feature
```
At this point you will have all of the files pertaining to the feature service. You can now bring them up in your preferred IDE and make any modifications you deem necessary for your specific use.

Once you are finished with your modifications you can go ahead and build the project with the following command issued from the service-feature directory.
```
mvn clean package
```
You will then need to copy the JAR artifact (Database backed service) that the above command just made for you into your docker directory. The below command does this and renames the file feature-dropwizard.jar .
```
cp -v  dropwizard-jdbi/target/feature-dropwizard-jdbi-1.0.6-SNAPSHOT.jar docker/feature-dropwizard.jar
```

You will then be able to deploy your newly-minted service. Navigate to your docker directory and issue the following command.
```
docker-compose -f docker-compose-dev.yml up -d
```
**Potential Error:** If you happen to come across this error message there's a simple fix.
```
ERROR: for featuredb  Cannot start service featuredb: Mounts denied: 
The path /data
is not shared from OS X and is not known to Docker.
You can configure shared paths from Docker -> Preferences... -> File Sharing.
See https://docs.docker.com/docker-for-mac/osxfs/#namespaces for more info.
.
ERROR: Encountered errors while bringing up the project.
```
Simply open up your docker-compose-dev.yml file and find this snippet
```
volumes:
    - /data:/var/lib/mysql
```
Delete the / in front of data, save, exit, re-run the command and voila. 
The feature service should then be accessible through your localhost. 
* The service endpoint is on port 80. You should be able to find the Swagger Interface to the service there as well.
   * http://localhost:80
 * The health endpoint is on port 81.
   * http://localhost:81
 * The phpMyAdmin interface is on port 8080
   * http://localhost:8080

# Production Deployment

When deploying to production there are various configuration that can be set through environment variables.

```
LOGGING_LEVEL_DEFAULT
LOGGING_LEVEL_FEATURE
LOG_DIR
MYSQL_USER
MYSQL_PASSWORD
MYSQL_HOST
MYSQL_PORT
```

Create a startup shell script that exports the environment settings that are different for production environment and finally a docker-compose up to start up the service. There's a suitable production docker-compose file `docker-compose-prod.yml` that's used for deploying the service and the tools together.

```
!/bin/bash

export PRODUCTION_MYSQL_HOST=productiondb.feature-service.com

export PRODUCTION_MYSQL_USER=root
export PRODUCTION_MYSQL_PASSWORD=myproductionpassword

docker-compose -p production -f docker-compose-prod.yml up -d
```