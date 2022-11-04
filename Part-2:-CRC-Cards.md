# Ingredient

### IngredientActivity

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Displays the values stored in Ingredients gotten from IngredientList (from IngredientStorageController) | IngredientStorageController |
| Display a button that lets the user edit this ingredient in  IngredientEditActivity               | IngredientEditActivity |
| Display a button that lets the user edit this ingredient in  IngredientEditActivity               | Ingredient             |

### IngredientEditActivity

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Displays the values stored in Ingredients gotten from IngredientList (from IngredientStorageController) | IngredientStorageController |
| Allow editing or deletion of the values displayed                                                 |   Ingredient               |
| Validate any edits made to an ingredient's values                                                 |                             |
| If the user confirms these changes, the changes should be sent to the IngredientStorageController |                             |

### IngredientStorageActivity

| Responsibilities                                                                                              | Collaborators               |
| ------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Display each ingredient's description, best before date, location, and ingredient category in IngredientList (from IngredientStorageController) | IngredientStorageController |
| Allow the user to sort the IngredientList (from IngredientStorageController) by description, best before date, location, and ingredient category | IngredientActivity          |
| Allow the user to create an Ingredient                                                                        |                                Ingredient          |
| Allow the user to select an Ingredient and go to IngredientActivity                                           |                             |
| Get the sorted/unsorted IngredientList (from IngredientStorageController)                                         |                             |

### IngredientStorageController

| Responsibilities                                                                               | Collaborators             |
| ---------------------------------------------------------------------------------------------- | ------------------------- |
| Store a IngredientList which is composed of all Ingredients contained in the IngredientDB      | IngredientStorageActivity |
| Get and keeps the most current values of every Ingredient in IngredientList                    | IngredientDB              |
| Get the most current brief description for every the Ingredient in IngredientList from IngredientDB                                   | Ingredient                          |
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
| Tell the Ingredient class to update its values                                                 |                           |

### IngredientDB

| Responsibilities                                                                                                                                       | Collaborators               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------- |
| Connects with the Firebase Firestore database                                                                                                          | Ingredient |
| Create a new ingredient with a brief description, best before date, location, amount, unit, and ingredient category in the Firebase Firestore database | IngredientDBConnector |
| Update the values of an ingredient in the Firebase Firestore database                                                                                  |                             |
| Read the values of an ingredient in the Firebase Firestore database                                                                                    |                             |
| Delete an ingredient in the Firebase Firestore database                                                                                                |                             |

### IngredientDBConnector

| Responsibilities                                           | Collaborators    |
| ---------------------------------------------------------- | ---------------- |
| Connects to the Firebase Firestore database                | IngredientDB        |


### Ingredient

| Responsibilities                                                              | Collaborators               |
| ----------------------------------------------------------------------------- | --------------------------- |
| Keeps a brief description of the ingredient                                   | |
| Keeps a best before date of the ingredient                                    |                             |
| Keeps a location of the ingredient                                            |                             |
| Keeps the amount of the ingredient                                            |                             |
| Keeps the ingredient category of the ingredient                               |                             |


# Recipe
### RecipeBookActivity
| Responsibilites                                                                   | Collaborators    |
|-----------------------------------------------------------------------------------|------------------|
| Displays the list of Recipes.                                                     | RecipeController |
| Receives user input for searching a recipe.                                       | RecipeActivity   |
| Receives user input for sorting recipes by category.                              | Recipe           |
| Displays a fragment/layout that handles input for adding new recipes to the list. |                  |
| Receives user input for deleting a recipe.                                        |                  |
| Receives user input for starting a RecipeActivity                                 |                  |

### RecipeActivity
| Responsibilites                                | Collaborators    |
|------------------------------------------------|------------------|
| Display recipe and it's details.               | Recipe           |
| Start an Activity for editing recipe details. | RecipeController |
| Receives user input for editing recipe.        | RecipeEditActivity|

### RecipeEditActivity
| Responsibilites                                             | Collaborators    |
|-------------------------------------------------------------|------------------|
| Displays details of recipe in it's current state            | RecipeDB         |
| Receives input for editing or deletion of details of recipe | RecipeController |
| Validates any edits made to recipe details                  | Recipe           |
| Receives user input for confirming the edits                |     IngredientStorageActivity                |
| Receives user input for adding ingredients to recipe        |                  |
| Starts IngredientStorageActivity to add ingredients         |                  |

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
| Edit/Delete the recipe in the Firebase Firestore database. | RecipeDBConnector        |
| Get recipe data from the Firebase Firestore database.      |                  |
| Get the sorted data from the Firebase Firestore database.  |                  |

### RecipeDBConnector

| Responsibilities                                           | Collaborators    |
| ---------------------------------------------------------- | ---------------- |
| Connects to the Firebase Firestore database                | RecipeDB         |

### Recipe

| Responsibilites                          | Collaborators    |
| ---------------------------------------- | ---------------- |
| Keeps Title of the recipe.               |     Ingredient   |
| Keeps Preparation time of the recipe.    |                  |
| Keeps number of servings.                |                  |
| Keeps Category of the recipe.            |                  |
| Keeps Photograph of the recipe.          |                  |
| Keeps list of ingredients in the recipe. |                  |

# Meal Plan

### MealPlanActivity
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Displays one Meal's information obtained from MealPlanController                                  | MealPlanController          |
| Takes input from a user that indicates deleting MealPlan                                          | MealPlanActivity            |
| Takes input from a user that indicates editing MealPlan                                           | MealPlan                    |                             
| Upon user confirmation, sends new MealPlan information to MealPlanController                      |                             |
| Allows user to navigate back to the MealBookActivity when done                                    |                             |

### MealBookActivity
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Displays information about multiple MealPlans at once                                             | MealPlanController          |
| Allows the user to go to the MealPlanAddActivity                                                  | MealPlanActivity            |                            
| Allows the user to select an existing MealPlan and then go to the detailed MealPlanActivity       | MealPlan                    |

### MealPlanAddActivity
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Takes input from a user that indicates a new MealPlan, with selected recipes and ingredients      | MealPlanController          |
| Takes input from a user that indicates serving size of the new MealPlan                           | MealPlan                    |                             | Validates user input                                                                              |                             |
| Upon user confirmation, sends new Meal information to MealPlanController                          |                             |  

### MealPlanController
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Gets any user-made confirmed changes from MealPlanActivity                                        | MealPlanDB                  |
| Gets any user-made new Meals from MealPlanAddActivity                                             | MealPlanActivity            |                             | Updates MealPlanDB by adding a MealPlan                                                           | MealBookActivity            |
| Updates MealPlanDB by removing a MealPlan                                                         | MealPlanAddActivity         |
| Updates MealPlanDB by editing a MealPlan                                                          | MealPlan                    |
| Provides MealBookActivity with a List of all MealPlans (MealList), queried from MealPlanDB        |                             |
| Provides MealPlanActivity with one MealPlan object to display, queried from MealPlanDB            |                             |

### MealPlanDB
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Connects with the Firebase Firestore database                                                     | MealPlan                    |
| Stores a new MealPlan in the Firebase Firestore database                                          | MealPlanDBConnector         |                             | Executes queries on Firebase database and returns result                                          |                             |
| Updates MealPlans stored in Firebase Firestore database                                           |                             |
| Deletes a MealPlan from the Firebase Firestore database                                           |                             |

### MealPlanDBConnector

| Responsibilities                                           | Collaborators    |
| ---------------------------------------------------------- | ---------------- |
| Connects to the Firebase Firestore database                | MealPlanDB         |

### MealPlan
| Responsibilities                                                                                  | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Keeps a recipe list                                                                               | Recipe                      |
| Keeps an ingredient list                                                                          | Ingredient                  |                             | Keeps the date that a meal is planned to be prepared on                                           |                             |
| Keeps the date that a meal is planned to be eaten on                                              |                             |
| Keeps the MealPlan category (breakfast/lunch/dinner)                                              |                             |
# ShoppingCart

### ShoppingCartActivity

| Responsibilities                                            | Collaborators          |
| ----------------------------------------------------------- | ---------------------- |
| Displays information about all of the Ingredients that need to be purchased   | ShoppingCart           |
| Displays the list of ingredients after sorting              | ShoppingCartController |
| Displays pick-up status                                     | Ingredient             |
| Reminds user to add picked-up ingredients to ShoppingCartDB |                        |
| Displays ingredients after filtering                        |                        |

### ShoppingCartController

| Responsibilities                                                          | Collaborators  |
| ------------------------------------------------------------------------- | -------------- |
| Validates user input                                                      | ShoppingCart   |
| Tells ShoppingCartDB to add an Ingredient Object based on ShoppingCart    | ShoppingCartDB |
| Tells ShoppingCartDB to update an Ingredient Object based on ShoppingCart | IngredientDB   |
| Tells ShoppingCartDB to delete an Ingredient Object based on ShoppingCart |     MealPlanDB           |
| Tells ShoppingCartDB to add, update, delete Ingredient Object based on MealPlan | |
| Removes a picked-up ingredient from both ShoppingCartDB and ShoppingCart  |                |

### ShoppingCartDB

| Responsibilities                                          | Collaborators |
| --------------------------------------------------------- | ------------- |
| Connects with the Firebase Firestore database             |  Ingredient   |
| Stores Ingredient objects in Firebase Firestore database  |  ShoppingCartDBConnector   |
| Updates Ingredient objects in Firebase Firestore database |               |
| Deletes Ingredient objects in Firebase Firestore database |               |

### ShoppingCartDBConnector

| Responsibilities                                           | Collaborators    |
| ---------------------------------------------------------- | ---------------- |
| Connects to the Firebase Firestore database                | ShoppingCartDB         |

### ShoppingCart

| Responsibilities                                                                                   | Collaborators             |
| -------------------------------------------------------------------------------------------------- | ------------------------- |
| Keeps a list of ingredients user wants to buy                                                      | Ingredient                |
| Keeps a list of ingredients user has to buy based on ingredient storage and meal plan (automated)  | MealPlan                  |
| Sorts ingredient in list by description or category                                                |                           |
| Notes whether an ingredient in the list has been picked up                                         |                           |
| Updates, adds or deletes ingredients                                                               |                           |
| Filters list based on category                                                                     |                           |
