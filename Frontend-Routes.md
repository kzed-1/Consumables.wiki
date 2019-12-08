Our components are organized as follows:

* `Root`
    * `App`
      * `NavBar`
        * `login/signup`
        * `links to projects`
        * `Search bar`
      * (main component goes here)
      * `Footer`

the following routes, in App will render between the `NavBar` and the `Footer`.
* `/`
    * `FrontPage`

* `/login`
    * `SessionForm`

* `/signup`
    * `SessionForm`

* `/recipes`
    * `RecipesIndex`

* `/users/:userId`
    * `ProfileComponent`
    *  `recipeEditButton`
    * `createRecipeButton`

* `/recipes/new`
    * `RecipesForm (modal that asks for a title)`

* `/recipes/:recipesId/edit`
    * `AddRecipesForm`
    * `AddImages`
    * `AddStep`

* `/recipes/:recipeId`
    * `RecipesShow`
        * `StepsIndex`
             * `StepIndexItem`
        * `CommentsForm` 
             * `CommentsIndex`

* `/recipes/:recipeId/edit/steps/:stepId`
    * `AddImages`
    * `StepsForm (title, and body)`
                      


