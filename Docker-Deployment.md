
Pre-requisites:
 * Install [Docker Toolbox](https://www.docker.com/products/docker-toolbox)

# Non-development Local Deployment
If you are only concerned with deploying the feature service locally but not developing code, there is a `docker-compose.yml` file that makes it very easy. It requires only 3 steps.

1. Download the [docker-compose.yml](https://github.com/nmdp-bioinformatics/service-feature/blob/master/docker/docker-compose.yml) file.
```
curl -LO https://github.com/nmdp-bioinformatics/service-feature/raw/master/docker/docker-compose.yml
```

2. Start up the docker containers.
This could take a while the *first time* you deploy as the various images need to be downloaded. The subsequent startups should be a lot faster. 
```
docker-compose up -d
```

3.  Get the default machine's IP address. 
If you're using Docker Toolbox, you need to get the IP address of the machine the docker services are deployed in.
```
docker-machine ip default
```

Open your browser to the address returned from Step 3. 
 * The service endpoint is on port 80. You should be able to find the Swagger Interface to the service there as well.
    eg. [http://192.168.99.100](http://192.168.99.100)
 * The health endpoint is on port 81.
    eg. [http://192.168.99.100:81](http://192.168.99.100:81)
 * The phpMyAdmin interface is on port 8080
    eg. [http://192.168.99.100:8080](http://192.168.99.100:8080)

# Development Local Deployment

# Production Deployment