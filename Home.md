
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
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


# decks
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| tag_id      | integer   | not null, indexed, foreign_key |
| title       | string    | not null, indexed              |
| objective   | string    |                       |
| author_id   | integer   | not null, indexed, foreign_key |
| icon_url    | string    |                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on author_id, unique: true
* tag_id references tags 
* author_id references users


# cards
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null              |
| body        | string    | not null                       |
| deck_id     | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* deck_id references decks 

# categories
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| description | string    | not null                       |
| parent_id   | integer   | not null, indexed, foreign_key |

* index on name
* parent_id references categories


# tags
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| is_category | boolean   | not null              |
| parent_id   | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on name
* category_id references categories