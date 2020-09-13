# Postgres Database Schema

## users 
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| location        | string    | not null                  |
| phone_num       | string    | not null, indexed         |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## restaurants 
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| name           | string    | not null, indexed     |
| description    | text      | not null              |
| hours          | string    | not null              |
| dining_style   | string    | not null              |
| payment        | string    | not null              |
| public_transit | string    | not null              |
| dress_code     | string    | not null              |
| address        | text      | not null              |
| phone_num      | string    | not null              |
| neighborhood   | string    | not null              |
| cuisine        | string    | not null              |
| price_range    | string    | not null              |
| capacity.      | integer   | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |