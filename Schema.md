## Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not-null, primary key     |
| email           | string    | not-null, indexed, unique |
| password_digest | string    | not-null                  |
| session_token   | string    | not-null, indexed, unique |
| created_at      | datetime  | not-null                  |
| updated_at      | datetime  | not-null                  |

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

## Genres
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not-null, primary key |
| name        | string    | not-null              |
| created_at  | datetime  | not-null              |
| updated_at  | datetime  | not-null              |