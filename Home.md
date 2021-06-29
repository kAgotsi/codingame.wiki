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

![project structure](https://github.com/kAgotsi/codingame/blob/main/images/project-structure.png)

In this image we can find severals folder
* logs : contain logs
* aspects: contains AOP programming paradigm class use to logs and handle exceptions
* entities : contain entities
* controllers : contains controllers
* services : contain business class
* repositories : contain Data access class
* test : contains all test class


### Lancement en local

Pour lancer une version de développement du site en local, exécuter `npm start` ou `npm run start`. 
L'application se lancera à l'adresse [http://localhost:3000](http://localhost:3000) dans le navigateur. La page se rechargera s'il y a des modifications.
> Cette commande lance `react-scripts start` défini d'après le **package.json**, qui nous permet de servir notre application à des fins de développement.


Pour génerer une version de mise en production, executer `npm run build`
> Cette commande va génerer les sources minifiées et _uglyfiées_ de l'application dans le dossier **dist**, ce qui permet d'obtenir les meilleures performances et les plus petites tailles de bundle. L'application est alors prête à être déployée.

### Ajouter une page


### Ajouter un·e composant/fonction

Pour tout·e composant/fonction réutilisable, le créer dans _src/shared/components/_ ou _src/shared/functions_, réaliser l'export, puis l'importer dans le fichier où l'on veut l'utiliser. Une fois importé, il peut être librement utilisé dans le fichier.

## Test

Pour tester l'application, lancez `npm test`.
> Launches the test runner in the interactive watch mode.<br /> See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

## Déploiement

[En apprendre plus sur le déploiement](https://facebook.github.io/create-react-app/docs/deployment)

## Ressources et tutos

- React, _pour en apprendre plus sur le fonctionnement et la façon de coder en react_
    - [React documentation](https://fr.reactjs.org/)
    - [React App](https://create-react-app.dev/)
    - [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started)
    - [Code Splitting](https://facebook.github.io/create-react-app/docs/code-splitting)
    - [Making a Progressive Web App](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)
    - [Analysing the Bundle Size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)
    - [Advanced configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)
- Material, _pour les composants et la mise en page_
    - [Material UI](https://material-ui.com/)
- Tutorial, _pour apprendre à coder un frontend React et le déployer_
    - [Udemy React-Django Full Stack](https://www.udemy.com/course/react-django-full-stack/)
- Troubleshooting
    - [`npm run build` fails to minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
