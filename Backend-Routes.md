# HTML
***
  * GET / StaticPagesController#root => **views/root/root.erb.html**

# API Endpoints
***
## Users
  * `/api/users`
    * `POST` / Api::UsersController#create => **show/users/show.json.builder**

## Session
  * `/api/session`
    * `POST` / Api::SessionsController#create => **show/users/show.json.builder**
  * `/api/session`
    * `POST` / Api::SessionsController#delete => **show/users/show.json.builder**

## Lists
  * `/api/lists`
    * `GET` / Api::ListsController#index => **lists/index.json.builder**
  * `/api/lists/:id`
    * `GET` / Api::ListsController#show => **lists/show.json.builder**
  * `/api/lists/:id`
    * `PATCH` / Api::ListsController#update => **lists/show.json.builder**

## Movies
  * `/api/movies`
    * `GET` / Api::MoviesController#index => **movies/index.json.builder**
  * `/api/movies/:id`
    * `GET` / Api::MoviesController#show => **movies/show.json.builder**
  * `/api/movies/:id`
    * `DELETE` / Api::MoviesController#destroy => **movies/show.json.builder**

## Genres
  * `/api/genres`
    * `GET` / Api::GenresController#index => **genres/index.json.builder**
  * `/api/genres/:id`
    * `GET` / Api::GenresController#show => **genres/show.json.builder**
  