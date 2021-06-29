# Codingame Atos contest 

1. [**Development**](#Development)
    - [Tools and development  environment](#tools-and-environment)
    - [Architecture](#architecture)
    - [UML diagramsl](#uml-diagrams)
    - [Demo](#demo)
    - [Run](#run)


# Development

## Tools and development environment 

This application requires the installation of several tools to run locally  :
* **Git** (version >= 2.32.0)
* **Maven** 
* **IntelliJ IDEA** 
* **Spring boot** (version >= 2.5.2) and his dependencies
 - spring-boot-starter-data-rest :enables rest services
 - spring-boot-starter-data-mongodb :enables connection to mongoldb
 - spring-boot-starter-validation :enables model(entity fields) validation
 - spring-boot-starter-test:enables test features
* **aspectjweaver** (version >= 2.5.2) enables AOP programming
* **mockito-core** (version >= 2.5.2) enables mock
* **junit-jupiter-engine** (version >= 2.5.2) enables Junit because spring 2.32 doesn't provide some Junit 5 features
* **lombok** (version >= 2.5.2) to reduces code boiler
* **postman** (version >= 2.5.2) for test
* **MongoDb Atlas** (version >= 2.5.2) database engine


### Architecture

1. Project
![project structure](https://github.com/kAgotsi/codingame/blob/main/images/project-structure.png)

In this image we can find severals folders
* logs : contain logs
* aspects: contains AOP programming paradigm class used to logs and handle exceptions
* entities : contains entities
* controllers : contains controllers
* services : contains business class
* repositories : contains Data access class
* test : contains all test class

2. AOP programming

![Aop](https://github.com/kAgotsi/codingame/blob/main/images/exception-handling.png) 
I use AOP paradigm to intercept exception and log input, output.

### UML diagrams

![user diagram class](https://github.com/kAgotsi/codingame/blob/main/images/class%20diagrams.png)
User diagram class

## Demo

Please find demo here
* for rest api : https://youtu.be/MGtwMQQ4txY
* for logs : https://youtu.be/xOPd_HqjwXw
* Curl request for all test have done in video
- curl --location --request GET 'http://localhost:8080/api/users/1' (get details for existing user with id=1)
- curl --location --request GET 'http://localhost:8080/api/users/1222' (get details for non existing user with id=122)
- curl --location --request POST 'http://localhost:8080/api/users/?lastName=AGOTSI&firstName=Komi&email=ssss@ss.com&password=ssss&age=19&gender&country=france' (create a new user)
- curl --location --request POST 'http://localhost:8080/api/users/?lastName=DURAND&firstName=Komi&email=ssss@ss.com&password=&age=20&gender=&country=France' (create a new user with blank field)
- curl --location --request POST 'http://localhost:8080/api/users/?lastName=AGOTSI&firstName=Komi&email=ssss@ss.com&password=ssss&age=12&gender&country=Germany' (create a new user with validation)

## Run

You must open project with IntelliJ Idea and run [main application](https://github.com/kAgotsi/codingame/blob/main/src/main/java/com/atos/airfrance/codingame/CodingameApplication.java)