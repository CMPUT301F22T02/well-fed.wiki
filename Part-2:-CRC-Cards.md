# Ingredient

### IngredientActivity

| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Displays the values stored in Ingredients gotten from IngredientController                        | IngredientStorageController |
| Allow editing or deletion of the values displayed                                                 |                             |
| Validate any edits made to an ingredient's values                                                 |                             |
| If the user confirms these changes, the changes should be sent to the IngredientStorageController |                             |

### IngredientStorageActivity

| Responsibilities                                                                                              | Collaborators               |
|---------------------------------------------------------------------------------------------------------------|-----------------------------|
| Display each ingredient's description, best before date, location, and ingredient category in IngredientList  | IngredientStorageController |
| Allow the user to sort the IngredientList by description, best before date, location, and ingredient category | IngredientActivity          |
| Allow the user to create an Ingredient                                                                        |                             |
| Validate created Ingredient                                                                                   |                             |
| Allow the user to select an Ingredeint and go to IngredientActivity                                           |                             |
| Get the sorted/unsorted IngredientList from IngredientListController                                          |                             |

### IngredientStorageController

| Responsibilities                                                                                 | Collaborators             |
|--------------------------------------------------------------------------------------------------|---------------------------|
| Store a IngredientList which contains all up to date Ingredients containined in the IngredientDB | IngredientStorageActivity |
| Tell IngredientDB to remove an ingredient                                                        | IngredientDB              |
| Sort the values in IngredientList                                                                |                           |
| Send the IngredientList (either sorted/unsorted) to IngredientListActivity to be displayed       |                           |
| Send an Ingredient in IngredientList to IngredientActivity to be displayed                       |                           |
| Tell the IngredientDB about changes made in IngredientActitivty                                  |                           |
| Tell the IngredientDB about changes made in IngredientListActitivty                              |                           |
| Tell IngredientDB to remove the ingredient                                                       |                           |
| Tell the Ingredient class to update its values                                                   |                           |

### IngredientDB

| Responsibilities                                                                                                                             | Collaborators               |
|----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| Connects with the firebase database                                                                                                          | Ingredient                  |
| Create a new ingredient with a brief description, best before date, location, amount, unit, and ingredient category in the firebase database | IngredientStorageController |
| Update the values of an ingredient in the firebase database                                                                                  |                             |
| Read the values of an ingredient in the firebase database                                                                                    |                             |
| Delete an ingredient in the firebase database                                                                                                |                             |

### Ingredient

| Responsibilities                                                              | Collaborators               |
|-------------------------------------------------------------------------------|-----------------------------|
| Gets a brief description of the Ingredient from IngredientDB                  | IngredientDB                |
| Gets a best before date of the Ingredient from IngredientDB                   | IngredientStorageController |
| Gets a location of the Ingredient from IngredientDB                           |                             |
| Gets the amount of the Ingredient from IngredientDB                           |                             |
| Gets the ingredient category of the Ingredient from IngredientDB              |                             |
| Keeps a brief description of the ingredient                                   |                             |
| Keeps a best before date of the ingredient                                    |                             |
| Keeps a location of the ingredient                                            |                             |
| Keeps the amount of the ingredient                                            |                             |
| Keeps the ingredient category of the ingredient                               |                             |
| Get and keeps the most current values of the Ingredient from the IngredientDB |                             |

# Recipe
### RecipeActivity                                     
| Responsibilities                                   | Collaborators    |
|----------------------------------------------------|------------------|
| Display recipe and its details                     | Recipe           |
| Display a fragment/view for editing recipe details | RecipeController |
### RecipeController
| Responsibilities                                                                                         | Collaborators  |
|----------------------------------------------------------------------------------------------------------|----------------|
| Adds a recipe to the list of the recipes and updates RecipeDB and RecipeActivity to reflect the changes. | Recipe         |
| Sort the list of recipes by title, preparation time, number of servings, or category.                    | RecipeDB       |
| Add/Delete an ingredient to a recipe and update RecipeDB and RecipeActivity to reflect the changes.      | RecipeActivity |
### RecipeDB
| Responsibilities                                   | Collaborators    |
|----------------------------------------------------|------------------|
| Connects to the firebase database                  | Recipe           |
| Adds a recipe to the firebase database.            | RecipeController |
| Edit/Delete the recipe in the firebase collection. |                  |
| Get recipe data from the firebase.                 |                  |
| Get the sorted data from the firebase.             |                  |

### Recipe
| Responsibilites                          | Collaborators    |
|------------------------------------------|------------------|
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
| Displays one Meal's information obtained from MealController                                      | MealController              |
| Takes input from user that indicates editing/deletion of Meal values displayed                    | MealPlanActivity            |                             | Takes input from user that indicates adding recipes/ingredients to a Meal                         |                             |
| Takes input from user that indicates editing/adding Meal type (breakfast/lunch/dinner)            |                             |
| Takes input from user that indicates editing/adding planned dates and times for a displayed Meal  |                             |
| Takes input from user that indicates editing serving size for the displayed Meal                  |                             |
| Validates any input made by a user (eg. correct dates, correct names, etc.)                       |                             |
| Allows user to navigate to MealPlanActivity when done viewing one Meal                            |                             |
| Sends input for the user-adjusted fields to the MealController upon user confirmation             |                             |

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
| Upon user confirmation, sends new Meal information to MealController                              |                             |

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
| Connects with the Firebase database                                                               |                             |        
| Stores a new Meal in the Firebase database                                                        |                             |                             | Executes queries on Firebase database and returns result                                          |                             |
| Updates Meals stored in Firebase database                                                         |                             |
| Deletes a Meal from the Firebase database                                                         |                             |

### Meal
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Keeps a recipe list for the meal                                                                  |                             |        
| Keeps an ingredient list for the meal                                                             |                             |                             | Keeps the date that a meal is planned to be prepared on                                           |                             |
| Keeps the date that a meal is planned to be eaten on                                              |                             |
| Keeps the meal category (breakfast/lunch/dinner) that a meal is for                               |                             |

# ShoppingCart
### ShoppingCart

| Responsibilities                                                                                        | Collaborators             |
|---------------------------------------------------------------------------------------------------------|---------------------------|
| Stores a list of ingredients user wants to buy                                                          | Ingredient                |
| Stores a list of ingredients user has to buy based on ingredient storage and meal plan (automated)      | IngredientStorageActivity |
| Sorts the values in IngredientList                                                                      |                           |
| Sorts ingredient in list by description or category                                                     |                           |
| Notes whether an ingredient in the list has been picked up                                              |                           |
| Updates, adds or deletes ingredients                                                                    |                           |
| Filters list based on category                                                                          |                           |

### ShoppingCartActivity

| Responsibilities                                                                                        | Collaborators             |
|---------------------------------------------------------------------------------------------------------|---------------------------|
| Displays a list of ingredients that needs to be purchased                                               | ShoppingCart              |
| Displays the list of ingredients after sorting                                                          | ShoppingCartController    |
| Displays pick-up status                                                                                 |                           |
| Reminds user to add picked-up ingredients to ShoppingCartDB                                             |                           |
| Displays ingredients after filtering                                                                    |                           |

### ShoppingCartController

| Responsibilities                                                                                        | Collaborators             |
|---------------------------------------------------------------------------------------------------------|---------------------------|
| Stores a list of ingredients user wants to buy                                                          | Ingredient                |
| Stores a list of ingredients user has to buy based on ingredient storage and meal plan (automated)      | IngredientStorageActivity |
| Sorts the values in IngredientList                                                                      |                           |
| Sorts ingredient in list by description or category                                                     |                           |
| Notes whether an ingredient in the list has been picked up                                              |                           |
| Updates, adds or deletes ingredients                                                                    |                           |
| Filters list based on category                                                                          |                           |

### ShoppingCartDB

| Responsibilities                                                                                        | Collaborators             |
|---------------------------------------------------------------------------------------------------------|---------------------------|
| Connects with the Firebase database                                                                     |                           |
| Stores Ingredient objects in Firebase database                                                          |                           |
| Updates Ingredient objects in Firebase database                                                         |                           |
| Deletes Ingredient objects in Firebase database                                                         |                           |


