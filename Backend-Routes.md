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
* `GET` `/api/recipes` - returns all the recipes
* `GET` `/api/recipes/:id` - returns an individual recipe
* `POST` `/api/recipes/` - create a recipe
* `PATCH` `/api/recipes/:id` - edit a recipe
* `DELETE` `/api/recipes/:id` - delete a recipe 

## Steps
* `GET` `/api/recipes/:id/steps/:id` - returns an individual step
* `POST` `/api/recipes/:id/steps/` - create a recipe
* `PATCH` `/api/recipes/:id/steps/:id` - edit a recipe
* `DELETE` `/api/recipes/:id/steps/:id` - delete a recipe

## Search
* `GET` `/api/search/:keyword` - return project that includes the keyword


 