
***
## Welcome to the Brainscape-Full-Stack wiki!

# users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
***
index on username, unique: true
index on email, unique: true
index on session_token, unique: true


# decks
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| tag_id      | integer   | not null, indexed, foreign_key |
| title       | string    | not null, indexed              |
| objective   | string    | optional                       |
| author_id   | integer   | not null, indexed, foreign_key |
| icon        | img_url   | optional                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
index on author_id, unique: true
author_id references users
tag_id references categories 


# cards
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed              |
| body        | string    | not null                       |
| deck_id     | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# categories
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| description | string    | not null                       |
| parent_id   | integer   | not null, indexed, foreign_key |

# tags
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| category_id | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |