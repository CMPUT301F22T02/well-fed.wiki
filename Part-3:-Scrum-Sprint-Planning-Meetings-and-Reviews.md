# Sprint 1: October 15-22

## Planning Meeting
### User Stories Planned and Assigned (with estimated time cost)
- User stories were broken down into smaller pieces, based on risk level. 
- Weiguo: Design UI for ShoppingCart, to view the list of items in the ShoppingCart ([US 04.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/17)) (estimated time: 3 hours)
- Akshat: Design UI for  Ingredients, to view the list of items in Ingredients ([US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)) (estimated time: 3 hours)
- Manpreet: Design UI for Recipes, to view the list of Recipes ([US 02.07.01](https://github.com/CMPUT301F22T02/well-fed/issues/13)) (estimated time: 3 hours)
- Steven: Create UI for MealPlan, to view the list of items in the MealPlan ([US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)) (estimated time: 3 hours)
- Madison: Design schema for DB ([US 01.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/1), [US 02.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/7), [US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15), [US 04.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/17)) (estimated time: 2 hours)
- Tommy: Prototype design in UML for all user stories (all US, especially entity ones in Madison's part above) (estimated time: 3 hours)

## Sprint Retrospective
### What went well?
- We were able to design UI to an excellent degree, and create a slick bottom app bar that allows us to switch between showing different parts of the app easily.
### What could be improved?
- Assignment of user stories can be improved. Our sprint meetings can also involve a more clear definition of which user stories are to be worked on.

## Sprint Review
### Work completed
- We were able to finish the bottom app bar, and swipe between different areas of the app.
- The DB schema was set up.
- Draft UML was created, to be continuously developed.
- We set up continuous integration for building our app, and checking whether the build fails.
### Work not completed
- Some of the UI designs were not completed at this point, due to busy members after midterms.
### Current system state
Our system has a bottom app bar, which allows us to navigate between different states of the app.

# Sprint 2: October 24-28

## Planning Meeting
### User Stories Planned and Assigned (with estimated time cost)
- Weiguo: Complete UI for ShoppingCart, to view the list of items in the ShoppingCart ([US 04.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/17)) (estimated time: 3 hours)
- Akshat: Implement UI for  Ingredients, to view the list of items in Ingredients ([US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)) (estimated time: 3 hours)
- Manpreet: Complete UI for Recipes, to view the list of Recipes ([US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)) (estimated time: 3 hours)
- Steven: Complete UI for MealPlan, to view the list of items in the MealPlan. ([US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)) 
- Madison: Implement entity classes for all user stories. ([US 01.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/1), [US 02.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/7), [US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15), [US 04.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/17), [US 02.03.01](https://github.com/CMPUT301F22T02/well-fed/issues/9))(estimated time: 3 hours)
- Tommy: Implement database classes for Recipes, along with test cases ([US 02.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/7), [US 02.05.01](https://github.com/CMPUT301F22T02/well-fed/issues/11), [US 02.06.01](https://github.com/CMPUT301F22T02/well-fed/issues/12))(estimated time: 7 hours)

## Sprint Retrospective
### What went well?
- We were able to closely align our UI at this point with the storyboard, so our implemented UI design looked great. Also, entity and database classes were thoroughly tested before PRs were made.
### What could be improved?
- We could assign multiple individuals to work on one user story, so we do not have one person working on a user story over many weeks due to high risk.

## Sprint Review
### Work completed
- Some of the UIs to display the lists were completed
- Entity classes with tests and documentation were added
### Work not completed
- Some of the views of the lists were not fully complete.

### Current system state
Our app has tested/usable entity classes, and we can see Meal Plan list UI and Recipe UI.
# Sprint 3: October 31-November 4

## Planning Meeting
### User Stories Planned and Assigned (with estimated time cost)
- Weiguo: Work on adding swipe delete, swipe editing, displaying ingredient details. ([US 04.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/17)) (estimated time: 10 hours)
- Akshat: Work on adding, deleting, editing, viewing Ingredients ([US 01.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/1), [US 01.02.01](https://github.com/CMPUT301F22T02/well-fed/issues/2), [US 01.03.01](https://github.com/CMPUT301F22T02/well-fed/issues/3), [US 01.04.01](https://github.com/CMPUT301F22T02/well-fed/issues/4)), [US 01.05.01](https://github.com/CMPUT301F22T02/well-fed/issues/5), ) (estimated time: 10 hours)
- Manpreet: Work on viewing individual Recipes and adding/editing them ([US 02.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/7), [US 02.02.01](https://github.com/CMPUT301F22T02/well-fed/issues/8), [US 02.04.01](https://github.com/CMPUT301F22T02/well-fed/issues/10), [US 02.06.01](https://github.com/CMPUT301F22T02/well-fed/issues/12)) (estimated time: 11 hours)
- Steven: Work on displaying MealPlans, adding, editing, and deleting them ([US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)) and integrating Recipes with DB ([US 02.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/7), [US 02.02.01](https://github.com/CMPUT301F22T02/well-fed/issues/8), [US 02.04.01](https://github.com/CMPUT301F22T02/well-fed/issues/10), [US 02.06.01](https://github.com/CMPUT301F22T02/well-fed/issues/12)) (estimated time: 14 hours)
- Madison: Implement database classes for Ingredients and MealPlan, along with test cases ([US 01.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/1), [US 01.03.01](https://github.com/CMPUT301F22T02/well-fed/issues/3), [US 01.04.01](https://github.com/CMPUT301F22T02/well-fed/issues/4), [US 03.01.01](https://github.com/CMPUT301F22T02/well-fed/issues/15)) (estimated time: 10 hours)
- Tommy: Finalize UML for all (all userstories) (estimated time: 10 hours)

## Sprint Retrospective
### What went well?
- We were able to focus our efforts on completing many user stories in this sprint. Our work was very directed towards completion, and many team members worked together to finish.
### What could be improved?
- Database classes block main thread, so there is an issue with integrating database with the UI, even though it passes test cases.
- Since many classes were in development, UML creation had to wait until our design was finalized.
- Many members were under pressure in this very last sprint.

## Sprint Review
### Work completed
- See all issues with the half-way-checkpoint-completed tag for details on all completed user stories by this point. 
### Work not completed
- There were some tests/Javadocs left out.
- Database connection class was not fully completed.
- Swipe to edit/delete for Shopping Cart page was not able to be completed at this point.
### Current system state
- See all issues with the half-way-checkpoint-completed tag for details on all completed user stories. Our app also has database connection in some key areas.
- Our system has complete Javadocs for all entity classes.

# Sprint 4: November 6-November 12
## Planning Meeting 
### User stories planned and assigned (with estimated cost)
- Weiguo: Worked on Shopping Cart UI and Shopping Cart UI pruning (5 hours)
- Akshat: Worked on StorageIngredientDB and StorageIngredient (10 hours)
- Manpreet: Worked on Recipe and RecipeDB (15 hours)
- Steven : Worked on StorageIngredientDB and StorageIngredient (10 hours)
- Madison: Worked on instrumental tests and database tests (15 hours)
- Tommy: Worked on unit tests and database tests (10 hours)

## Sprint Retrospective 
### What went well?
- We were able to focus our attention to the database and successfully link StorageIngredientUI to the database using controllers 
### What could be improved?
- Race conditions and optimizing the database 
- Members did less work as it was the reading week (They deserved it)

## Sprint Review
### Work completed
- StorageIngredient linked to DB
- ShoppingCart UI complete
- Recipe linked to the database

### Work not completed
- Javadocs left out of many newly created classes and functions 
- Database connection buggy and slow 
- Swipe to edit/delete to be replaced for shopping cart 

### Current system state
- Basic idea of the DB connection noted
- StorageIngredient linked to add/delete/viewing functions

# Sprint 5: November 13-November 19
## Planning Meeting
### User stories planned and assigned (with estimated cost)
- Weiguo: Worked on creating the MealPlanDB (20 hours)
- Akshat: Worked on MealPlanDB tests, ShoppingCartDB and Javadocs (15 hours)
- Steven: Worked on integrating MealPlanDB to the UI (20 hours)
- Manpreet: Worked on RecipeUI and RecipeDB and integrating it's features (25 hours)
- Madison: Worked on intrumental tests, Javadocs and database tests. (20 hours)
- Tommy: Worked on unit tests and database tests (15 hours)

## Sprint Retrospective 
### What went well?
- We were able to focus our attention to linking the database to the application since the UI was nearly ready
### What could be improved? 
- Time management of the tasks
- Distributing tasks more efficiently 

## Sprint Review 
### Work completed
- MealPlanDB ready
- MealPlanDB linked to UI
- ShoppingCart tests and DB ready

### Work not completed
- Javadocs left out of MealPlanDB and ShoppingCartDB classes
- Database connection not optimized (some tasks took very long)

### Current system state
- Working MealPlan connected to the database 
- ShoppingCartDB working (with respect to the tests)

# Sprint 6: November 20-November 26
## Planning Meeting 
### User stories planned and assigned (with estimated costs)
- Weiguo: Worked on adding more features to the MealPlanDB (10 hours)
- Akshat: Worked on filling up missing Javadocs, testing and fixing bugs in the code (10 hours)
- Steven: Worked on fixing implementing unit conversion system for Ingredients (15 hours)
- Manpreet: Worked on implementing the unit conversion system in Recipes and MealPlan and optimizing the code (20 hours)
- Madison: Worked on instrumental tests, Javadocs and database tests (10 hours) 
- Tommy: Worked on UML, instrumental tests and database tests

## Sprint Retrospective
### What went well?
- Working app with all implemented features passing all the tests with optimized times and functions 

### What could be improved? 
- If there were to be more time, we would introduce an offline system 

## Sprint Review
### Work completed
- All features and user stories implemented and complete
- Optimized database functions 
- All tests passing 

### Work not completed
- UML completion according to the new classes
- Fixing up the storyboard with reference to our latest build
- Javadocs missing/incomplete in the new classes

### Current system state
- Complete app with working DB and beautiful frontend

