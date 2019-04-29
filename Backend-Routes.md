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
    * `DELETE` / Api::SessionsController#delete => **show/users/show.json.builder**

## MyLists
  * `/api/lists`
    * `GET` / Api::MyListsController#index => **mylists/index.json.builder**
  * `/api/lists/:id`
    * `GET` / Api::MyListsController#show => **mylists/show.json.builder**
  * `/api/lists/:id`
    * `PATCH` / Api::MyListsController#update => **mylists/show.json.builder** maybe
  * DESTROY
 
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
  