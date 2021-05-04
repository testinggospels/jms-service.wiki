# Welcome to the jms-service wiki!
## WHAT
JMS Service is a spring boot application built to simplify testing JMS based applications. This application provides you with a configurable test producers for Kafka and RabbitMQ, ability to post templated payloads (inspired by [Handlebar.java](https://github.com/jknack/handlebars.java) and [Wiremock's templating helpers](http://wiremock.org/docs/response-templating/)). See **HOW** section for more details. See [Response Templating](https://github.com/fauxauldrich/kafka-service/wiki/Response-Templating) for available templating options and examples.

## WHY
Most testing tools (Licensed such as Loadrunner and Cavisson Netstorm, or Open Sourced such as JMeter and Locust), are built with a primary focus on testing HTTP Based applications. Though all of these applications can be used to send payloads to Kafka or RabbitMQ, they often don't provide great APIs for usability. JMS Service was built to bridge that gap.

Using JMS Service, you can now build your scripts the same way you'd build them if you were testing a HTTP web/microservices based application. Your scripts will call JMS Service APIs, which would in turn process your requests and post the messages to Kafka/RabbitMQ for you.

Additionally you can use handlebars in your payload and JMS Service will automatically generate random numbers, strings, UUIDs, timestamps, dates etc for you.

**Example**:

`curl -X POST "http://localhost:8080/kafka/publish?topic=Test" -H  "accept: */*" -H  "Content-Type: application/json" -d "{\"message\":\"Hello World\"}"`

This posts a message "Hello World" to a Kafka topic named "Test" to a Kafka cluster hosted locally on your machine. See **HOW** section for more details about configuring the application to post messages to a remote Kafka cluster, a SSL secured Kafka cluster, with templated messages and more.
## HOW
## Running the application locally

**Run as a Docker container**
Fastest way to get started is by using the image available on [Docker Hub](https://hub.docker.com/r/shubhendumadhukar/kafka-service):

- Use the `docker-compose.yml` to bring up your container. (Modify `docker-compose.yml` to reflect the dir path for your truststore files under volumes and update environment variables accordingly)
- Or alternatively, to build image locally use Dockerfile provided.
- Build with : `docker build -t kafka-service:${VERSION} .`
- Run as a container using: `docker run -d -env spring.kafka.bootstrap-servers=127.0.0.1:9092 -env kafkaservice.truststore.location=/home/truststore.jks -env kafkaservice.truststore.password=Password@123 --name kafka-service -p 8080:8080 -v /dir/containing/truststore.jks/files:/app/certs kafka-service:${VERSION}`

There are several other ways to run a Spring Boot application on your local machine. One way is to execute the `main` method in the `com.fauxauldrich.kafkaservice.KafkaServiceApplication` class from your IDE.

Alternatively you can use the [Spring Boot Maven plugin](https://docs.spring.io/spring-boot/docs/current/reference/html/build-tool-plugins-maven-plugin.html) like so:

```shell
mvn spring-boot:run
```

You can also download the JAR file from [Releases](https://github.com/fauxauldrich/kafka-service/releases) and run it locally:

- `java -Dspring.kafka.bootstrap-servers=127.0.0.1:9092 -Dkafkaservice.truststore.location=/home/truststore.jks -Dkafkaservice.truststore.password=Password -jar kafka-service-${VERSION}.jar`

Or, you can build locally and run the jar file

- `./mvnw clean install package -f pom.xml`
- `java -Dspring.kafka.bootstrap-servers=127.0.0.1:9092 -Dkafkaservice.truststore.location=/home/truststore.jks -Dkafkaservice.truststore.password=Password -jar target/kafka-service-${VERSION}.jar`
### Deploying the application
JMS Service application can be deployed in several ways
* Build the application first.
  * `mvn clean install package`
* Simply run as a background service on a linux server
  * `java -jar target/kafka-service-${VERSION}.jar`
  * On windows, use utilities such as NSSM to create a service.
* Run as a docker container using `docker-compose.yml` provided in the repository. (Modify `docker-compose.yml` to reflect the dir path for your truststore files under volumes and update environment variables accordingly)
* To build docker image locally use the sample `Dockerfile` provided in the repository.
  * Build image with : `docker build -t kafka-service:${VERSION} .`
  * Run as a container using: `docker run -d -env spring.kafka.bootstrap-servers=127.0.0.1:9092 -env kafkaservice.truststore.location=/home/truststore.jks -env kafkaservice.truststore.password=Password@123 --name kafka-service -p 8080:8080 -v /dir/containing/truststore.jks/files:/app/certs kafka-service:${VERSION}`
* A docker image also is available at docker hub. `docker pull shubhendumadhukar/kafka-service`
* The image can also be deployed on cloud platforms or on prem Kubernetes clusters.
* To deploy on a Tomcat server, package the application as a war file.
  * Update the line `<packaging>jar</packaging>` in pom.xml as `<packaging>war</packaging>`
  * Build the application again: `mvn clean package`
  * Deploy the war file to a tomcat server by:
    * Placing the war file in tomcat/webapp directory; OR
    * Using Tomcat Manager GUI
### Configuring the application
Following configurable properties can be updated as per your requirements (`src/main/resources/application.properties`):
* spring.kafka.bootstrap-servers=**127.0.0.1:9092**
* kafkaservice.truststore.location=**~/truststore.jks**
* kafkaservice.truststore.password=**Password@123**
### Endpoints
* **/kafka/publish** - Posts a simple message to a Kafka topic with following details.
  * Query Parameters: topic, KEY(Optional), PARTITION_ID(Optional)
  * Body: 
    ```json
    {
       "message": "string"
    }
    ```
* **/kafka/publish/with-headers** - Posts a message along with additional headers
  * Query Parameters: topic, KEY(Optional), PARTITION_ID(Optional)
  * Body:
    ```json
    {
      "message": "string",
      "headers": {
        "additionalProp1": "string",
        "additionalProp2": "string",
        "additionalProp3": "string"
      }
    }
    ```
* **/kafka/publish/secure** - Posts a simple message to a Kafka topic with following details. Use if connecting to Kafka cluster requires SSL authentication. Needs properties `kafkaservice.truststore.location` and `kafkaservice.truststore.password` to be updated with relevant details before deployment.
  * Query Parameters: topic, KEY(Optional), PARTITION_ID(Optional)
  * Body: 
    ```json
    {
       "message": "string"
    }
    ```
* **/kafka/publish/secure/with-headers**: Same as `/kafka/publish/secure` but accepts additional headers
  * Query Parameters: topic, KEY(Optional), PARTITION_ID(Optional)
  * Body:
    ```json
    {
      "message": "string",
      "headers": {
        "additionalProp1": "string",
        "additionalProp2": "string",
        "additionalProp3": "string"
      }
    }
    ```
JMS Service uses Spring Kafka templates to send messages to any cluster. However the templates are not created at runtime on the invocation of APIs, instead they are created during application initialization. This helps with the performance, but compromises with modularity. Imagine a scenario where you want to post a message to a different cluster or update the truststore details, only solution would be to update the application.properties and redeploy the application.

If you don't want to redeploy the application every time you need to test a new cluster, following `"Dynamic"` APIs allow you to send a message to any cluster and any topic without updating the configs. They do so by creating a new producer every time the APIs are invoked and destroying the producer once message is sent. Please note that this might not be very scalable. But if you are testing with small TPS, go nuts.
* **/kafka/dynamic/publish**
  * Query Parameters: topic, KEY(Optional), PARTITION_ID(Optional)
  * Body: 
    ```json
    {
       "brokers": "string",
       "message": "string"
    }
    ```
* **/kafka/dynamic/publish/with-headers**
  * Query Parameters: topic, KEY(Optional), PARTITION_ID(Optional)
  * Body: 
    ```json
    {
       "brokers": "string",
       "message": "string",
       "headers": {
         "additionalProp1": "string",
         "additionalProp2": "string",
         "additionalProp3": "string"
       }
    }
    ```
* **/kafka/dynamic/publish/secure**
  * Query Parameters: topic, TRUSTSTORE_LOCATION, TRUSTSTORE_PASSWORD, KEY(Optional), PARTITION_ID(Optional)
  * Body: 
    ```json
    {
       "brokers": "string",
       "message": "string"
    }
    ```
* **/kafka/dynamic/publish/secure/with-headers**
  * Query Parameters: topic, TRUSTSTORE_LOCATION, TRUSTSTORE_PASSWORD, KEY(Optional), PARTITION_ID(Optional)
  * Body: 
    ```json
    {
       "brokers": "string",
       "message": "string",
       "headers": {
         "additionalProp1": "string",
         "additionalProp2": "string",
         "additionalProp3": "string"
       }
    }
    ```