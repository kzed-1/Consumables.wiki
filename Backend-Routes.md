# HTML 

* `GET` `/` `StaticPagesController#root`

# API Endpoints

## Users
* `GET` `/api/users/:id` - returns user information
* `POST` `/api/users` - sign-up

## Session
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

## Recipes
* `GET` `/api/recipes` - return all the recipes
* `GET` `/api/recipes/:id` - return the individual recipe page
* `POST` `/api/recipes/` - create a recipe
* `PATCH` `/api/recipes/:id` - edit a recipe
* `DELETE` `/api/recipes/:id` - delete a recipe 

## Comments
* `GET` `/api/recipes/:recipe_id/comments/:id` - return the an individual comment of a recipe 
* `POST` `/api/recipes/:recipe_id/comments` - make a comment 
* `PATCH` `/api/recipes/:recipe_id/comments/:id` - edit a comment
* `DELETE` `/api/recipes/:recipe_id/comments/:id` - delete a comment

## Search
* `GET` `/api/search/:keyword` - return project that includes keyword


 