# Database Schema

## __users__

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| name            | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## __companies__
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | intger    | not null, primary key     |
| company_name | string    | not null, indexed         |
| unit_price   | decimal   | not null                  |
| ticker       | string    | not null, indexed, unique |
| crated_at    | datetime  | not null                  |
| updated_at   | dataetime | not null                  |
| about        | text      |                           |
| image_url    | string    |                           |


* index on ticker, unique: true
* index on company_name

## __watchlist__

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| company_id  | integer   | not null              |
| watcher_id  | integer   |                       |

* index on company_id, unique: true
* index on watcher_id
* company_id references companies
* watcher_id references users


