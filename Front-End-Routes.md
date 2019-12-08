Our components are organized as follows:

* `Root`
    * `App`
      * `NavBar`
        * `login/signup`
        * `links to projects`
        * `Search bar`

      * (main component goes here)
      * `Footer`

the following routes, in App will render between      NavBar and      Footer.
* `/`
    * `Frontpage`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/recipes`
    * `RecipesIndex`
* `/users/:userId`
    * `ProfileComponent`
    *  `RecipeEditbutton`
    * `createrecipebutton`
* `/recipes/new`
    * `RecipesForm (modal that asks for a title)`
* `/recipes/:recipesId/edit`
    * `addRecipesForm`
    * `addimagescomponent`
* `/recipes/:recipeId`
    * `RecipesShow`
        * `StepsIndex`
             * `StepIndexItem`
        * `CommentsForm`
* `/recipes/:recipeId/edit/steps/:stepId`
    * `addimagescomponent`
        * `StepsForm (title, and body)`
                      


