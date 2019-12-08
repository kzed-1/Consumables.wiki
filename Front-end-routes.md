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
      * `StepsIndex`
          * `StepsIndexItem`
* `/users/:userId`
    * `ProfileComponent`
    *  `RecipeEditForm`
* `/recipes/new`
    * `RecipesForm`
* `/recipes/edit/step/:step_id`
    * `StepForm`
* `/recipes/recipeId`
    * `RecipesShow`
        * `StepsIndex`
             * `StepIndexItem`
        * `CommentsForm`
             * `addImage`


