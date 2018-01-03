# Architecture
The back-end of the application is primarily is written in Java. The using utilizes a Model View Controller architectural design pattern. The request are sent form the client to the server and processed by the controller. Calls are made from the server to the database deployed on a AWS RDS instance utilizing Spring Data. The server in launched via the Spring Boot module. Spring was use to to handle dependency injection and leverage IoC throughout the back-end.

Maven was to used to maintain a stable build of the project and managed libraries.

Amazon Simple Storage Service was utilized to contain the images for the profile pictures and pictures of a Barbers artwork.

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
