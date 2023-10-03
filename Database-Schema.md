# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null,                 |
| email       | string    | not null, unique          |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
 
## `venues`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| location    | string    |                       |
| rating      | decimal   | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `userId` references `users` table

## `beers`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| ABV           | decimal   | not null              |
| IBU           | integer   | not null              |
| rating        | decimal   |                       |
| userId        | integer   | not null, foreign key |
| venueId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `userId` references `users` table
* `venueId` references `venues` table