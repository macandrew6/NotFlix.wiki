# HTML
***
  * GET / StaticPagesController#root => **views/root/root.erb.html**

# API Endpoints
***
## `Users`
  * POST / Api::UsersController#create => **show/users/show.json.builder**

## `Session`
  * POST / Api::SessionsController#create => **show/users/show.json.builder**
  * POST / Api::SessionsController#delete => **show/users/show.json.builder**

## `Lists`
  * GET / Api::ListsController#index => **lists/index.json.builder**
  * GET / Api::ListsController#show => **lists/show.json.builder**
  * PATCH / Api::ListsController#update => **lists/show.json.builder**

## `Movies`
  * GET / Api::MoviesController#index => **movies/index.json.builder**
  * GET / Api::MoviesController#show => **movies/show.json.builder**

## `Genres`
  * GET / Api::GenresController#index => **genres/index.json.builder**
  * GET / Api::GenresController#show => **genres/show.json.builder**
  