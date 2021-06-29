# Codingame Atos contest 

1. [**Development**](#Development)
    - [Tools and environment](#tools-and-environment)
    - [Architecture](#architecture)
    - [UML diagramsl](#uml-diagrams)
    - [Test](#test)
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
* entities : contain entities
* controllers : contains controllers
* services : contain business class
* repositories : contain Data access class
* test : contains all test class

2. AOP programming

![Aop](https://github.com/kAgotsi/codingame/blob/main/images/exception-handling.png) 
I use AOP paradigm to intercept exception and log input, output.


### UML diagrams

![user diagram class](https://github.com/kAgotsi/codingame/blob/main/images/class%20diagrams.png)
User diagram class

Pour génerer une version de mise en production, executer `npm run build`
> Cette commande va génerer les sources minifiées et _uglyfiées_ de l'application dans le dossier **dist**, ce qui permet d'obtenir les meilleures performances et les plus petites tailles de bundle. L'application est alors prête à être déployée.

### Ajouter une page


### Ajouter un·e composant/fonction

Pour tout·e composant/fonction réutilisable, le créer dans _src/shared/components/_ ou _src/shared/functions_, réaliser l'export, puis l'importer dans le fichier où l'on veut l'utiliser. Une fois importé, il peut être librement utilisé dans le fichier.

## Demo

Please find demo 

## Run

You must open project with IntelloJ Idea and run [main application](https://github.com/kAgotsi/codingame/blob/main/src/main/java/com/atos/airfrance/codingame/CodingameApplication.java)