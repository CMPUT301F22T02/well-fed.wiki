# Ingredient

### IngredientActivity

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Displays the values stored in Ingredients gotten from IngredientList (from IngredientStorageController) | IngredientStorageController |
| Allow editing or deletion of the values displayed                                                 |                             |
| Validate any edits made to an ingredient's values                                                 |                             |
| If the user confirms these changes, the changes should be sent to the IngredientStorageController |                             |

### IngredientStorageActivity

| Responsibilities                                                                                              | Collaborators               |
| ------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Display each ingredient's description, best before date, location, and ingredient category in IngredientList (from IngredientStorageController) | IngredientStorageController |
| Allow the user to sort the IngredientList (from IngredientStorageController) by description, best before date, location, and ingredient category | IngredientActivity          |
| Allow the user to create an Ingredient                                                                        |                             |
| Validate created Ingredient                                                                                   |                             |
| Allow the user to select an Ingredient and go to IngredientActivity                                           |                             |
| Get the sorted/unsorted IngredientList (from IngredientStorageController)                                         |                             |

### IngredientStorageController

| Responsibilities                                                                               | Collaborators             |
| ---------------------------------------------------------------------------------------------- | ------------------------- |
| Store a IngredientList which is composed of all Ingredients contained in the IngredientDB      | IngredientStorageActivity |
| Get and keeps the most current values of every Ingredient in IngredientList                    | IngredientDB              |
| Get the most current brief description for every the Ingredient in IngredientList from IngredientDB                                   |                           |
| Gets the most current best before date for every the Ingredient in IngredientList from IngredientDB                                    |                           |
| Gets the most current location for every the Ingredient in IngredientList from IngredientDB                                           |                           |
| Gets the most current amount for every the Ingredient in IngredientList from IngredientDB                                           |                           |
| Gets the most current ingredient category for every the Ingredient in IngredientList from IngredientDB                              |                           |
| Tell IngredientDB to remove an ingredient                                                      |                           |
| Sort the values in IngredientList                                                              |                           |
| Send the IngredientList (either sorted/unsorted) to IngredientListActivity to be displayed     |                           |
| Send an Ingredient in IngredientList to IngredientActivity to be displayed                     |                           |
| Tell the IngredientDB about changes made in IngredientActitivty                                |                           |
| Tell the IngredientDB about changes made in IngredientListActitivty                            |                           |
| Tell IngredientDB to remove the ingredient                                                     |                           |
| Tell the Ingredient class to update its values                                                 |                           |

### IngredientDB

| Responsibilities                                                                                                                                       | Collaborators               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------- |
| Connects with the Firebase Firestore database                                                                                                          | Ingredient                  |
| Create a new ingredient with a brief description, best before date, location, amount, unit, and ingredient category in the Firebase Firestore database | IngredientStorageController |
| Update the values of an ingredient in the Firebase Firestore database                                                                                  |                             |
| Read the values of an ingredient in the Firebase Firestore database                                                                                    |                             |
| Delete an ingredient in the Firebase Firestore database                                                                                                |                             |

### Ingredient

| Responsibilities                                                              | Collaborators               |
| ----------------------------------------------------------------------------- | --------------------------- |
| Keeps a brief description of the ingredient                                   | IngredientStorageController |
| Keeps a best before date of the ingredient                                    |                             |
| Keeps a location of the ingredient                                            |                             |
| Keeps the amount of the ingredient                                            |                             |
| Keeps the ingredient category of the ingredient                               |                             |


# Recipe

### RecipeActivity

| Responsibilities                                   | Collaborators    |
| -------------------------------------------------- | ---------------- |
| Display recipe and its details                     | Recipe           |
| Display a fragment/view for editing recipe details | RecipeController |

### RecipeController

| Responsibilities                                                                                         | Collaborators  |
| -------------------------------------------------------------------------------------------------------- | -------------- |
| Adds a recipe to the list of the recipes and updates RecipeDB and RecipeActivity to reflect the changes. | Recipe         |
| Sort the list of recipes by title, preparation time, number of servings, or category.                    | RecipeDB       |
| Add/Delete an ingredient to a recipe and update RecipeDB and RecipeActivity to reflect the changes.      | RecipeActivity |

### RecipeDB

| Responsibilities                                           | Collaborators    |
| ---------------------------------------------------------- | ---------------- |
| Connects to the Firebase Firestore database                | Recipe           |
| Adds a recipe to the Firebase Firestore database.          | RecipeController |
| Edit/Delete the recipe in the Firebase Firestore database. |                  |
| Get recipe data from the Firebase Firestore database.      |                  |
| Get the sorted data from the Firebase Firestore database.  |                  |

### Recipe

| Responsibilites                          | Collaborators    |
| ---------------------------------------- | ---------------- |
| Keeps Title of the recipe.               | RecipeController |
| Keeps Preparation time of the recipe.    |                  |
| Keeps number of servings.                |                  |
| Keeps Category of the recipe.            |                  |
| Keeps Photograph of the recipe.          |                  |
| Keeps list of ingredients in the recipe. |                  |

# Meal Plan

### MealActivity
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Takes input from a user that indicates a new Meal, with selected recipes and ingredients          | MealController              |
| Takes input from a user that indicates serving size of the new Meal                               |                             |                             | Validates user input                                                                              |                             |
| Upon user confirmation, sends new Meal information to MealController                              |                             |

### MealPlanActivity
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Displays information about multiple Meals at once                                                 | MealController              |
| Allows the user to go to the MealAddActivity                                                      | MealActivity                |                             | Takes input from user that indicates removing a Meal from the meal plan                           |                             |
| Allows the user to select an already-existing Meal and then go to the detailed MealActivity       |                             |

### MealAddActivity
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Takes input from a user that indicates a new Meal, with selected recipes and ingredients          | MealController              |
| Takes input from a user that indicates serving size of the new Meal                               |                             |                             | Validates user input                                                                              |                             |
| Upon user confirmation, sends new Meal information to MealController                              |                             |                    |                |

### MealController
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Gets any user-made confirmed changes from MealActivity                                            | MealDB                      |
| Gets any user-made new Meals from MealAddActivity                                                 | MealActivity                |                             | Updates MealDB by adding a Meal                                                                   | MealPlanActivity            |
| Updates MealDB by removing a Meal                                                                 | MealAddActivity             |
| Updates MealDB by editing a Meal                                                                  |                             |
| Provides MealPlanActivity with a List of all Meals (MealList), queried from MealDB                |                             |
| Provides MealActivity with one Meal object to display, queried from MealDB                        |                             |

### MealDB
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Connects with the Firebase Firestore database                                                               |                             |
| Stores a new Meal in the Firebase Firestore database                                                        |                             |                             | Executes queries on Firebase database and returns result                                          |                             |
| Updates Meals stored in Firebase Firestore database                                                         |                             |
| Deletes a Meal from the Firebase Firestore database                                                         |                             |

### Meal
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Keeps a recipe list for the meal                                                                  |                             |
| Keeps an ingredient list for the meal                                                             |                             |                             | Keeps the date that a meal is planned to be prepared on                                           |                             |
| Keeps the date that a meal is planned to be eaten on                                              |                             |
| Keeps the meal category (breakfast/lunch/dinner) that a meal is for                               |                             |
# ShoppingCart

### ShoppingCartActivity

| Responsibilities                                            | Collaborators          |
| ----------------------------------------------------------- | ---------------------- |
| Displays a list of ingredients that needs to be purchased   | ShoppingCart           |
| Displays the list of ingredients after sorting              | ShoppingCartController |
| Displays pick-up status                                     |                        |
| Reminds user to add picked-up ingredients to ShoppingCartDB |                        |
| Displays ingredients after filtering                        |                        |

### ShoppingCartController

| Responsibilities                                                          | Collaborators  |
| ------------------------------------------------------------------------- | -------------- |
| Validates user input                                                      | ShoppingCart   |
| Tells ShoppingCartDB to add an Ingredient Object based on ShoppingCart    | ShoppingCartDB |
| Tells ShoppingCartDB to update an Ingredient Object based on ShoppingCart |                |
| Tells ShoppingCartDB to delete an Ingredient Object based on ShoppingCart |                |
| Removes a picked-up ingredient from both ShoppingCartDB and ShoppingCart  |                |

### ShoppingCartDB

| Responsibilities                                          | Collaborators |
| --------------------------------------------------------- | ------------- |
| Connects with the Firebase Firestore database             |               |
| Stores Ingredient objects in Firebase Firestore database  |               |
| Updates Ingredient objects in Firebase Firestore database |               |
| Deletes Ingredient objects in Firebase Firestore database |               |

### ShoppingCart

| Responsibilities                                                                                   | Collaborators             |
| -------------------------------------------------------------------------------------------------- | ------------------------- |
| Keeps a list of ingredients user wants to buy                                                      | Ingredient                |
| Keeps a list of ingredients user has to buy based on ingredient storage and meal plan (automated)  | IngredientStorageActivity |
| Sorts ingredient in list by description or category                                                | ShoppingCartController    |
| Notes whether an ingredient in the list has been picked up                                         | MealPlan                  |
| Updates, adds or deletes ingredients                                                               |                           |
| Filters list based on category                                                                     |                           |
