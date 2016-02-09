# Data Service

This service is based on [SOAP Protocol](https://github.com/introsde-final-project/data-service/wiki/SOAP-Operations). It basically implements SOAP web services using JAX-WS, adding JPA to access databases. This application stores data in SQLite and performs various operations like `create`, `read`, `update` and `delete`.

#### Structure

**Source Folder (src)**

Possess source code files utilized in this application.

*DAO*

DAO stands for Data Access Objects and files in this folder are responsible to provide data. It provides Object Relational Mapping (ORM) to map the models into database. In this application we are using
`DataServiceDao.java`.

*ENDPOINT*

Responsible to establish server and to create an endpoint publisher. `DataPublisher.java` establish the server for this application.

*MODEL*

In this folder we have java classes which define the database as well as various operations that we can perform in our database. This project mainly consists of `User.java`, `HealthMeasureHistory.java`, `HealthProfile.java`, `Activity.java` and `Goal.java`.

*WEB SERVICES (WS)*

This folder consists of the java classes which are responsible to implement the body of the SOAP message. `Data.java` is responsible to perform various operations like `read`, `write`, `update` and `delete` as well as pass the parameters for querying and give the output in appropriate parameters. Similarly, `DataImplementation.java` is responsible to implement various opertaion indicated in `Data.java`

*DOCUMENTATION*

Consists API Documentation files.

*META-INF*

Consists of the files that are required for setup.

  1. `persistence.xml`

      Required to generate the database from the models.

  2. `MANIFEST.MF`

      Indicates the Manifest-Version.

*Procfile*

Required to run command in Heroku.

*build.xml*

It is a low-level mechanism to package. It compiles and archives source code into a single `jar` file.

*ivy.xml*

Contains description of the dependencies of a module, its published artifacts and its configurations.

*ehealth-data.sqlite*

Database for the project.

*WEBCONTENT*

Consists the files that are required for setup.

*web.xml*

Required to set up server.

#### Program Execution

To Execute Server:

1. Open the terminal.

2. Go to the root directory of the program.

3. Run `ant start`

To View API Documentation:

1. Go to the folder named Documentation.

2. Run `index.html`.
