## Users
#### GET All Users:
- `/api/users`
  - Returns a list of all users.

#### GET Specific User:
- `/api/users/<int:userId>`
  - Returns information about a specific user.

#### GET User's Cardio Logs:
- `/api/users/cardio-logs/<string:date>`
  - Returns all cardio logs logged by the current user on given date.

#### GET User's Cardio Log by ID:
- `/api/users/cardio-logs/<int:cardioLogId>`
  - Returns a cardio log logged by the current user.

#### POST User's Cardio Log:
- `/api/users/cardio-logs`
  - Creates a cardio log for the current user.

#### PUT User's Cardio Log by ID:
- `/api/users/cardio-logs/<int:cardioLogId>`
  - Updates a cardio log logged by the current user.

#### DELETE User's Cardio Log by ID:
- `/api/users/cardio-logs`
  - Deletes a cardio log logged by the current user.

#### GET User's Weight Logs:
- /api/users/weight-logs/<string:date>
Returns all weight logs logged by the current user on a given date.

#### GET User's Weight Log by ID:
- /api/users/weight-logs/<int:weightLogId>
  - Returns a weight log logged by the current user.

#### POST User's Weight Log:
- /api/users/weight-logs
  - Creates a weight log for the current user.

#### PUT User's Weight Log by ID:
- /api/users/weight-logs/<int:weightLogId>
  - Updates a weight log logged by the current user.

#### DELETE User's Weight Log by ID:
- /api/users/weight-logs/<int:weightLogId>
  - Deletes a weight log logged by the current user.

#### GET User's Food Logs:
- /api/users/food-logs/<string:date>
  - Returns all food logs logged by the current user on a given date.

#### GET User's Food Log by ID:
- /api/users/food-logs/<int:foodLogId>
  - Returns a food log logged by the current user.

#### POST User's Food Log:
- /api/users/food-logs
  - Creates a food log for the current user.

#### PUT User's Food Log by ID:
- /api/users/food-logs/<int:foodLogId>
  - Updates a food log logged by the current user.

#### DELETE User's Food Log by ID:
- /api/users/food-logs/<int:foodLogId>
  - Deletes a food log logged by the current user.

#### GET User's Goals
- `/api/goal`
  - Returns the current users goal.

#### POST User's Goals
- `/api/goal`
  - Creates the current users a goal.

#### PUT User's Goals
- `/api/goal`
  - Updates the current users goal.


## Cardio Exercises
#### GET All Cardio Exercises:
- `/api/cardio-exercises`
  - Returns a list of all cardio exercises.

#### GET Specific Cardio Exercise:
- `/api/cardio-exercises/<int:cardioExerciseId>`
  - Returns information about a specific cardio exercise.

## Weight Exercises
#### GET All Weight Exercises:
- `/api/weight-exercises`
  - Returns a list of all weight exercises.

#### GET Specific Weight Exercise:
- `/api/weight-exercises/<int:weightExerciseId>`
  - Returns information about a specific weight exercise.


## Foods
#### GET All Foods:
- `/api/foods`
  - Returns a list of all foods.

#### GET Specific Food:
- `/api/foods/<int:foodId>`
  - Returns information about a specific food.

# Future Implementation 
#### GET Search Cardio Exercises:
 - `/api/cardio-exercises?search=<query>`
  - Searches for cardio exercises based on the provided query parameter.

#### PUT Update Cardio Exercise:
- `/api/cardio-exercises/<int:cardioExerciseId>`
  - Updates and returns the details of the given cardio exercise.

#### DELETE Cardio Exercise:
- `/api/cardio-exercises/<int:cardioExerciseId>`
  - Deletes the cardio exercise by the given cardioExerciseId.

#### POST Create New Cardio Exercise:
- `/api/cardio-exercises/new`
  - Creates and returns a new cardio exercise.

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