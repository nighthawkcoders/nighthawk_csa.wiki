## Enable Buildkit
* Buildkit lets you build docker images, edit docker daemon `$ sudo nano /etc/docker/daemon.json`, add the lines: 
```
{
     "features":{"buildkit" : true}
}
```
* Set maven default port `$sudo nano /SwanSonsOfLiberty1/src/main/resources/application.properties`, add the line:
```
server.port=8082
```

## Make sure application works without docker
* change directory to where code is stored
```
$ cd ~/SwanSonsOfLiberty1
```
* change script from dos to unix
```
$ sudo apt install -y dos2unix
$ dos2unix ./mvnw
```
* Run script
```
$ ./mvnw spring-boot:run
```
* you can end the script with ctrl+c

## Create dockerfile to use docker build
* edit Dockerfile `$ sudo nano Dockerfile`, add lines: 
```
# syntax=docker/dockerfile:1
FROM openjdk:16-alpine3.13
WORKDIR /app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
COPY src ./src
CMD ["./mvnw", "spring-boot:run"]
EXPOSE 8082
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
$ docker run -d -p 80:8082 java-docker:v1.0.0
```
* Check if it works
```
$ curl --request GET --url http://localhost:80 
```
* List containers/running images
```
$ docker ps
```
* If you need to stop a container, run:
```
$ docker stop [container name]
$ docker rm [container name]
```

## Final check
* try to access site online: http://13.57.221.100