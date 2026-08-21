# Spring Boot Demo Application

A simple Java web application built with **Spring Boot** and **Maven**.

## Prerequisites

- Java 17 or later
- Apache Maven 3.6+

## Project Structure

```
AI-sprint-demo-project/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/example/demo/
    │   │   ├── DemoApplication.java          # Application entry point
    │   │   └── controller/
    │   │       └── HelloController.java      # REST endpoints
    │   └── resources/
    │       └── application.properties        # App configuration
    └── test/
        └── java/com/example/demo/
            └── DemoApplicationTests.java     # Basic context test
```

## Build

From the project root:

```bash
mvn clean package
```

## Run

```bash
mvn spring-boot:run
```

Or run the packaged JAR:

```bash
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

The application starts on **http://localhost:8080**.

## API Endpoints

| Method | Path    | Description              |
|--------|---------|--------------------------|
| GET    | `/`     | Welcome message          |
| GET    | `/hello`| Greeting (optional `name` query param) |

### Examples

```bash
curl http://localhost:8080/
curl http://localhost:8080/hello
curl "http://localhost:8080/hello?name=Spring"
```

## Run Tests

```bash
mvn test
```
