# Ingredient

### IngredientActivity

| Responsibilites                                                                                   | Collaborators               |
|---------------------------------------------------------------------------------------------------|-----------------------------|
| Displays the values stored in Ingredients gotten from IngredientController                        | IngredientStorageController |
| Allow editing or deletion of the values displayed                                                 |                             |
| Validate any edits made to an ingredient's values                                                 |                             |
| If the user confirms these changes, the changes should be sent to the IngredientStorageController |                             |

### IngredientStorageActivity

| Responsibilites                                                                                               | Collaborators               |
|---------------------------------------------------------------------------------------------------------------|-----------------------------|
| Display each ingredient's description, best before date, location, and ingredient category in IngredientList  | IngredientStorageController |
| Allow the user to sort the IngredientList by description, best before date, location, and ingredient category | IngredientActivity          |
| Allow the user to create an Ingredient                                                                        |                             |
| Validate created Ingredient                                                                                   |                             |
| Allow the user to select an Ingredeint and go to IngredientActivity                                           |                             |
| Get the sorted/unsorted IngredientList from IngredientListController                                          |                             |

### IngredientStorageController

| Responsibilites                                                                                  | Collaborators             |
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

| Responsibilites                                                                                                                              | Collaborators               |
|----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| Connects with the firebase database                                                                                                          | Ingredient                  |
| Create a new ingredient with a brief description, best before date, location, amount, unit, and ingredient category in the firebase database | IngredientStorageController |
| Update the values of an ingredient in the firebase database                                                                                  |                             |
| Read the values of an ingredient in the firebase database                                                                                    |                             |
| Delete an ingredient in the firebase database                                                                                                |                             |

### Ingredient

| Responsibilites                                                               | Collaborators               |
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
| Responsibilites                                    | Collaborators    |
|----------------------------------------------------|------------------|
| Display recipe and its details                     | Recipe           |
| Display a fragment/view for editing recipe details | RecipeController |
### RecipeController
| Responsibilites                                                                                          | Collaborators  |
|----------------------------------------------------------------------------------------------------------|----------------|
| Adds a recipe to the list of the recipes and updates RecipeDB and RecipeActivity to reflect the changes. | Recipe         |
| Sort the list of recipes by title, preparation time, number of servings, or category.                    | RecipeDB       |
| Add/Delete an ingredient to a recipe and update RecipeDB and RecipeActivity to reflect the changes.      | RecipeActivity |
### RecipeDB
| Responsibilites                                    | Collaborators    |
|----------------------------------------------------|------------------|
| Connects to the firebase database                  | Recipe           |
| Adds a recipe to the firebase database.            | RecipeController |
| Edit/Delete the recipe in the firebase collection. |                  |
| Get recipe data from the firebase.                 |                  |
| Get the sorted data from the firebase.             |                  |

# Meal Plan
# ShoppingCart