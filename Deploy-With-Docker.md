## Clone and change directory to where project is stored, my HTTP Link is: https://github.com/nighthawkcoders/nighthawk_csa.git.
```
$ cd
$ git clone https://github.com/nighthawkcoders/spring_portfolio.git
$ cd spring_portfolio
```
* Make sure Maven script is ready for use on Linux with execute permissions.
```
$ sudo apt install -y dos2unix
$ dos2unix ./mvnw
$ chmod +x ./mvnw
```

* Build script
```
$ ./mvnw package
```

* Run jar file, look in target directory for recently built jar file, mine is 
```
$ java -jar target/spring-0.0.1-SNAPSHOT.jar
```

* At this point we will type ctrl+c as we will now run a Docker File to do this step

## Create dockerfile to use docker build
* edit Dockerfile `$ sudo nano Dockerfile`, add lines: 
```dockerfile
# syntax=docker/dockerfile:1
FROM openjdk:16-alpine3.13
WORKDIR /app
RUN apk update && apk upgrade && \
    apk add --no-cache git 
RUN git clone https://github.com/nighthawkcoders/spring_portfolio.git /app
RUN ./mvnw package
CMD ["java", "-jar", "target/spring-0.0.1-SNAPSHOT.jar"]
EXPOSE 8080
```
* Here's what these lines mean: 
     * `# syntax=docker/dockerfile:1`: This tells docker which syntax you want to use
     * `FROM openjdk:16-alpine3.13`: imports openjdk so that you can actually run java stuff
     * `WORKDIR /app`: Sets the directory to /app
     * `COPY .mvn/ .mvn` and `COPY mvnw pom.xml ./`: Copy all necessary files into running directory
     * `RUN ./mvnw dependency:go-offline`: Run script
     * `COPY src ./src`: Copy source code
     * `CMD ["./mvnw", "spring-boot:run"]`: Run ./mvnw spring-boot:run
     * `EXPOSE 8082`: Set to use port 8082
* Create a .dockerignore file in the same directory as the Dockerfile `sudo nano .dockerignore` add to file:
```
target
```
* Build image
     * In the same directory as the Dockerfile run the following command to create a image that can be used for running with the tag java-docker:latest `$ docker build --tag java-docker .`
     * Create a new image with a tag of javak-docker:v1.0.0 based on java-docker:latest: `$ docker tag java-docker:latest java-docker:v1.0.0`

          * If you need to remove a tag, run: `$ docker rmi java-docker:v1.0.0`
     * To view images: `$ docker images`

## Run the image/start a container
* run java-docker:v1.0.0 image in detached mode so it's running in the
background with the port as 80
```
$ docker run -d -p 8085:8080 java-backend:v1.0.0
```
* Check if it works
```
$ curl --request GET --url http://localhost:8085 
```
* List containers/running images
```
$ docker ps
```
* At this point, we will stop and remove container as we will do this command via docker-compose:
```
$ docker stop [container name]
$ docker rm [container name]
```

* edit docker-compose.yml `$ sudo nano docker-compose.yml`, add lines: 

```yml
version: '3'
services:
  web:
    image: java_springv1
    build: .
    ports:
      - "8085:8080"
    volumes:
      - persistent_volume:/app/volumes
volumes:
  persistent_volume:
    driver: local
    driver_opts:
      o: bind
      type: none
      device: /home/ubuntu/spring_portfolio/volumes
```


## Final check
* try to access site online: http://13.57.221.100