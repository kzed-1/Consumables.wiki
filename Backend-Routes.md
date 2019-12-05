# HTML 

*     GET /     StaticPagesController#root

# API Endpoints

## Users
*     GET /api/users/:id - returns user information
*     POST /api/users - sign-up

## Session
*     POST /api/session - log in
*     DELETE /api/session - log out

## Recipes
*     GET /api/recipes - return all the recipes
*     GET /api/recipes/:id - return the individual recipe page
*     POST /api/recipes/ - create a recipe
*     PATCH /api/recipes/:id - edit a recipe
*     DELETE /api/recipes/:id - delete a recipe 

## Steps 
*     GET /api/recipes/:recipe_id/steps - return all the steps for a recipe
*     GET /api/recipes/:recipe_id/steps/:id - return the an individual step of a recipe 
*     POST /api/recipes/:recipe_id/steps - create a step in a recipe 
*     PATCH /api/recipes/:recipe_id/steps/:id - edit a step in a recipe
*     DELETE /api/recipes/:recipe_id/steps/:id - delete a step in a recipe


## Comments
*     GET /api/recipes/:recipe_id/comments - return all the comments for a recipe
*     GET /api/recipes/:recipe_id/comments/:id - return the an individual comment of a recipe 
*     POST /api/recipes/:recipe_id/comments - make a comment 
*     PATCH /api/recipes/:recipe_id/comments/:id - edit a comment
*     DELETE /api/recipes/:recipe_id/comments/:id - delete a comment

## Images 
*     GET /api/recipes/:recipe_id/images - return all the images for a recipe
*     GET /api/recipes/:recipe_id/images/:id - return the an individual image of a recipe 
*     POST /api/recipes/:recipe_id/images - make an image 
*     DELETE /api/recipes/:recipe_id/images/:id - delete an image

## Videos 
*     GET /api/recipes/:recipe_id/videos - return all the videos for a recipe
*     GET /api/recipes/:recipe_id/videos/:id - return the an individual video of a recipe 
*     POST /api/recipes/:recipe_id/videos - post a video
*     DELETE /api/recipes/:recipe_id/videos/:id - delete a video

 