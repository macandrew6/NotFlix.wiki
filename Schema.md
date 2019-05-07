## Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not-null, primary key     |
| email           | string    | not-null, indexed, unique |
| password_digest | string    | not-null                  |
| session_token   | string    | not-null, indexed, unique |
| created_at      | datetime  | not-null                  |
| updated_at      | datetime  | not-null                  |
* index `email, unique: true`
* index `session_token, unique: true`
### Associations:
* has one list

## Movies
|   column name  | data type |          details          |
|:--------------:|:---------:|:-------------------------:|
| id             | integer   | not-null, primary key     |
| title          | string    | not-null, indexed, unique |
| description    | text      | not-null                  |
| rating         | string    | not-null                  |
| content_length | string    | not-null                  |
| created_at     | datetime  | not-null                  |
| updated_at     | datetime  | not-null                  |
* index `title unique: true`
### Associations:
* has many list
* has many genres

## Genres
| column name | data type |        details            |
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not-null, primary key     |
| name        | string    | not-null, indexed, unique |
| created_at  | datetime  | not-null                  |
| updated_at  | datetime  | not-null                  |
* index `name unique: true`
### Associations:
* has many movies

## Movies_Genres
| column name | data type |            details             |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not-null, primary key          |
| movie_id    | integer   | not-null, indexed, foreign key |
| genre_id    | integer   | not-null, indexed, foreign key |
| created_at  | datetime  | not-null                       |
| updated_at  | datetime  | not-null                       |
`movie_id` references `movies`
`genre_id` references `genres`
* index `movie_id foreign_key`
* index `genre_id foreign_key`
### Associations:
* belongs to movies
* belongs to genres

## User_Movies
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| user_id     | integer   | not-null, indexed, foreign key |
| movie_id    | integer   | not-null, indexed, foreign key |
| created_at  | datetime  | not-null                       |
| updated_at  | datetime  | not-null                       |
`user_id` references `users`
`movie_id` references `movies`
* index `user_id foreign_key`
* index `movie_id foreign_key`
### Associations:
* belongs to movies
* belongs to user