## Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not-null, primary key     |
| email           | string    | not-null, indexed, unique |
| password_digest | string    | not-null                  |
| session_token   | string    | not-null, indexed, unique |
| created_at      | datetime  | not-null                  |
| updated_at      | datetime  | not-null                  |

Associations:
* has many lists

## Movies
|   column name  | data type |          details          |
|:--------------:|:---------:|:-------------------------:|
| id             | integer   | not-null, primary key     |
| title          | string    | not-null                  |
| description    | text      | not-null                  |
| rating         | string    | not-null                  |
| image_url      | string    | not-null, indexed, unique |
| video_url      | string    | not-null                  |
| trailer_url    | string    | not-null, indexed, unique |
| content_length | string    | not-null                  |
| created_at     | datetime  | not-null                  |
| updated_at     | datetime  | not-null                  |

Associations:
* has many lists
* has many genres

## Genres
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not-null, primary key |
| name        | string    | not-null              |
| created_at  | datetime  | not-null              |
| updated_at  | datetime  | not-null              |

Associations:
* has many movies

## Movies_Genres
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not-null, primary key |
| movie_id    | integer   | not-null, foreign key |
| genre_id    | integer   | not-null, foreign key |
| created_at  | datetime  | not-null              |
| updated_at  | datetime  | not-null              |

Associations:
* belongs to movie
* belongs to genre

## Lists
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not-null, primary key |
| name        | string    | not-null              |
| user_id     | integer   | not-null, foreign key |
| created_at  | datetime  | not-null              |
| updated_at  | datetime  | not-null              |

Associations:
* belongs to user

## Movies_List
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not-null, primary key |
| movie_id    | integer   | not-null, foreign key |
| list_id     | integer   | not-null, foreign key |
| created_at  | datetime  | not-null              |
| updated_at  | datetime  | not-null              |

Associations:
* belongs to movie
* belongs to list