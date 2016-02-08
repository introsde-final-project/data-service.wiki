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