# Data Service

This service is based on SOAP protocol. It basically implements SOAP web services using JAX-WS, adding JPA to access databases. This application stores data in SQLite and performs various operations like `create`, `read`, `update` and `delete`.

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

#### Supported Database Queries.

`Method #1: readUserList() => List` 

Obtains all the users and their details in the list.

`Method #2: readUser(int uId) => User`

Obtains a user and the details associated to that user from the list.

`Method #3: createUser(User user) => User`

Creates a new user.

`Method #4: updateUser(User user) => User`

Updates a user.

`Method #5: deleteUser(int uId) => Deleted Person Id`

Deletes a person from the list.

`Method #6: readUserHistory(int uId, String measureType) => List`

Obtains all health measure history details about a measure of a user in the list.

`Method #7: readUserMeasure(int uId, String measureType, int hmhId) => HealthMeasureHistory`

Obtains measure details about a particular health measure history of a user in the list.

`Method #8: saveUserMeasure(int uId, HealthMeasureHistory m) => HealthMeasureHistory`

Creates health measure history details about a measure of a user in the list.

`Method #9: updateUserMeasure(int uId, HealthMeasureHistory m) => HealthMeasureHistory`

Updates health measure history details about a measure of a person in the list.

`Method #10: deleteMeasure(int uId, hmhId) => Deleted Person Id`

Deletes a health measure history from the list.

`Method #11: readGoalList() => List` 

Obtains all the goals and their details in the list.

`Method #12: readGoal(int goalId) => Goal`

Obtains a goal with respect to its Id and the details associated to that goal from the list.

`Method #13: readGoalByName(String goalName) => Goal`

Obtains a goal with respect to its Name and the details associated to that goal from the list.

`Method #14: createGoal(Goal goal) => Goal`

Creates a new goal.

`Method #15: updateGoal(Goal goal) => Goal`

Updates a goal.

`Method #16: deleteGoal(int goalId) => Deleted Goal Id`

Deletes a goal from the list.

`Method #17: readActivityList() => List` 

Obtains all the activities and their details in the list.

`Method #18: readActivity(int activityId) => Activity`

Obtains an activity with respect to its Id and the details associated to that activity from the list.

`Method #19: readActivityByName(String activityName) => Activity`

Obtains an activity with respect to its Name and the details associated to that activity from the list.

`Method #20: createActivity(Activity activity) => Activity`

Creates a new activity.

`Method #21: updateActivity(Activity activity) => Activity`

Updates an activity.

`Method #22: deleteActivity(int activityId) => Deleted Activity Id`

Deletes an activity from the list.

#### Program Execution

To Execute Server:

1. Open the terminal.

2. Go to the root directory of the program.

3. Run `ant start`

To View API Documentation:

1. Go to the folder named Documentation.

2. Run `index.html`.
