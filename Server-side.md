# Architecture
The back-end of the application is primarily is written in Java. The using utilizes a Model View Controller architectural design pattern. The request are sent form the client to the server and processed by the controller. Calls are made from the server to the database deployed on a AWS RDS instance utilizing Spring Data. The server in launched via the Spring Boot module. Spring was use to to handle dependency injection and leverage IoC throughout the back-end.

There were five main packages consisting of: model, controllers, repository, service, and app. The model packages contains the objects that are inserted in our the database through JPA annotations to map their attributes to the database columns. The controller packages allows access to the application through the implementation of Rest Controllers. The repository packages consists of the interfaces that extend the Java Persistence Application repository which are the where the queries for database manipulation/access. In the service class, methods are defined that interface between a controller class and performing a operation through the desired repository. Lastly, the app package contains the file to run the application. 

Maven was to used to maintain a stable build of the project and managed libraries.

Amazon Simple Storage Service was utilized to contain the images for the profile pictures and pictures of a Barbers artwork.

The back-end was deployed on a RDS instance provided through Amazon Web Services.

# Technologies
Java
Oracle SQL Database
AWS RDS
Apache Tomcat
Maven
Hibernate
Spring Data
Spring Boot
S3
