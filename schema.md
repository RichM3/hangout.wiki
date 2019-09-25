# USERS

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


# Groups

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| groupname   | string    | not null, indexed, unique |
| location    | string    | not null                  |
| leader      | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


# Events

# RSVPs

# Users-Groups