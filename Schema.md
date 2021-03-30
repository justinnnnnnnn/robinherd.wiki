
### `users`

| **column name** | **data type** | **details**               |
|-----------------|:-------------:|--------------------------:|
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |

### `account`

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|-------------------------------:|
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, indexed, foreign key |
| stonk_id        | integer       | not null, indexed, foreign key |
| shares          | float         | not null                       |
| cash            | float         | not null                       |

### `stonks`

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|-------------------------------:|
| id              | integer       | not null, primary key          |
| ticker          | string        | not null, indexed, unique      |
| price           | float         | not null, indexed, unique      |