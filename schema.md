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

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# Groups

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| groupname   | string    | not null, indexed, unique |
| description | text      | not null                  |
| location    | string    | not null                  |
| leader_id   | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on groupname, unique: true

# Events

| column name | data type| details                   |
|-------------|----------|---------------------------|
| id          | integer  | not null, primary key     |
| eventname   | string   | not null, indexed, unique |
| description | text     | not null                  |
| location    | string   | not null                  |
| starttime   | datetime | not null                  |
| endtime     | datetime | not null                  |
| group_id    | integer  | not null                  |
| created_at  | datetime | not null                  |
| updated_at  | datetime | not null                  |

* index on eventname, unique: true

# RSVPs
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| event_id    | integer   | not null, foreign key     |
| attending   | boolean   | not null, foreign key     |


# Users-Groups
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| group_id    | integer   | not null, foreign key     |

