* Project 1 Sprint
* * Web app in java to access another project that interacts with database.

* * FIRST STEPS:
* * create two repositories within the organization
* * one for your custom ORM (naming convention: initials-orm, with your initials in place of "initials")
* * another for your web application (naming convention: init-webapp)


* * GOALS: Web app in java to access another project that interacts with database

* * create a custom object relational mapping (ORM) framework
* * be creative in your implementation of this framework.
* * minimum requirement for the custom ORM is to abstract JDBC boilerplate logic from the application which uses it.
* * build a simple CRUD web application.  
* * leverage the Java EE Servlet API to expose endpoints that allow for interaction with the application.

* * REQ's
* *  CRUD operations supported for one or more domain objects via the web application's exposed endpoints
* *  JDBC logic is abstracted away by the custom ORM
* *  Programmatic persistence of entities (basic CRUD support) using custom ORM
* *  File-based or programmatic configuration of entities

* *  70% line coverage of all service layer classes
* *  Usage of the java.util.Stream API within your project
* *  Custom ORM source code should be included within the web application as a Maven dependency
* *  Continuous integration pipelines that builds some main branch each project (the ORM and the web app, separately)