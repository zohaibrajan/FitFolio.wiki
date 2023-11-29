## Users
#### GET All Users:
- `/api/users`
  - Returns a list of all users.

#### GET Specific User:
- `/api/users/<int:userId>`
  - Returns information about a specific user.

#### GET User's Cardio Exercises:
- `/api/users/<int:userId>/cardio-exercises`
  - Returns all cardio exercises logged by a given user.

#### GET User's Weight Exercises:
- `/api/users/<int:userId>/weight-exercises`
  - Returns all weight exercises logged by a given user.

#### GET User's Foods:
- `/api/users/<int:userId>/foods`
  - Returns all foods logged by a given user.

#### GET User's Goals:
- `/api/users/<int:userId>/goals`
  - Returns current goal by a given user.

## Goals
#### GET All Goals
- `/api/goals`
  - Returns a list of all goals.

#### GET Specific Goal:
- `/api/goals/<int:goalId>`
  - Returns information about a specific user.

#### PUT Update Goals:
- `/api/goals/<int:goalId>`
  - Updates and returns the details of the given goal.

#### DELETE Delete Goals:
- `/api/goals/<int:goalId>`
  - Deletes the goal by the given goalId.


## Daily Summary 
#### GET All Daily Summaries
- `/api/daily-summaries`
  - Returns a list of all daily summaries.

#### GET Specific Daily Summary:
- `/api/daily-summaries/<int:dailySummaryId>`
  - Returns information about a specific user.

#### PUT Update Daily Summary:
- `/api/daily-summaries/<int:dailySummaryId>`
  - Updates and returns the details of the given daily summary.

#### DELETE Delete Daily Summary:
- `/api/daily-summaries/<int:dailySummaryId>`
  - Deletes the daily summary by the given dailySummaryId.


# Future Implementation 
## Cardio Exercises
#### GET All Cardio Exercises:
- `/api/cardio-exercises`
  - Returns a list of all cardio exercises.

#### GET Specific Cardio Exercise:
- `/api/cardio-exercises/<int:cardioExerciseId>`
  - Returns information about a specific cardio exercise.

#### PUT Update Cardio Exercise:
- `/api/cardio-exercises/<int:cardioExerciseId>`
  - Updates and returns the details of the given cardio exercise.

#### DELETE Cardio Exercise:
- `/api/cardio-exercises/<int:cardioExerciseId>`
  - Deletes the cardio exercise by the given cardioExerciseId.

#### POST Create New Cardio Exercise:
- `/api/cardio-exercises/new`
  - Creates and returns a new cardio exercise.

#### GET Search Cardio Exercises:
 - `/api/cardio-exercises?search=<query>`
  - Searches for cardio exercises based on the provided query parameter.

## Weight Exercises
#### GET All Weight Exercises:
- `/api/weight-exercises`
  - Returns a list of all weight exercises.

#### GET Specific Weight Exercise:
- `/api/weight-exercises/<int:weightExerciseId>`
  - Returns information about a specific weight exercise.

#### PUT Update Weight Exercise:
- `/api/weight-exercises/<int:weightExerciseId>`
  - Updates and returns the details of the given weight exercise.

#### DELETE Weight Exercise:
- `/api/weight-exercises/<int:weightExerciseId>`
  - Deletes the weight exercise by the given weightExerciseId.

#### POST Create New Weight Exercise:
- `/api/weight-exercises/new`
  - Creates and returns a new weight exercise.

#### GET Search Weight Exercises:
 - `/api/weight-exercises?search=<query>`
  - Searches for weight exercises based on the provided query parameter.

## Foods

#### GET All Foods:
- `/api/foods`
  - Returns a list of all foods.

#### GET Specific Food:
- `/api/foods/<int:foodId>`
  - Returns information about a specific food.

#### PUT Update Food:
- `/api/foods/<int:foodId>`
  - Updates and returns the details of the given food.

#### DELETE Food:
- `/api/foods/<int:foodId>`
  - Deletes the food by the given foodId.

#### POST Create New Food:
- `/api/foods/new`
  - Creates and returns a new food.

#### GET Search Foods:
 - `/api/foods?search=<query>`
  - Searches for foods based on the provided query parameter.
