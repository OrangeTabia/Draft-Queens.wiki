### Draft Queens Database Schema

![Draft Queens Database Schema](https://github.com/OrangeTabia/Draft-Queens/assets/131227932/7fd2dba2-2a39-4ee6-807e-72adc4bd7611)

## `Users`

| column name   | data type | details                          |
|---------------|-----------|----------------------------------|
| id            | integer   | not null, primary key            |
| username      | string    | string(50), not null             |
| email         | string    | string(100), not null, unique    |
| password      | string    | string(50), not null             |
| created_at    | datetime  | not null                         |
| updated_at    | datetime  | not null                         |


## `Teams`

| column name   | data type | details                          |
|---------------|-----------|----------------------------------|
| id            | integer   | not null, primary key            |
| user_id       | integer   | not null, foreign key            |
| name          | string    | string(100), not null            |
| sport_type    | string    | string(50), not null             |
| location      | string    | string(100), not null            |
| logo_image    | string    | string(1000), not null           |
| created_at    | datetime  | not null                         |
| updated_at    | datetime  | not null                         |


## `Games`

| column name   | data type | details                          |
|---------------|-----------|----------------------------------|
| id            | integer   | not null, primary key            |
| user_id       | integer   | not null, foreign key            |
| home_team_id  | integer   | not null, foreign key            |
| away_team_id  | integer   | not null, foreign key            |
| start_time    | datetime  | not null                         |
| created_at    | datetime  | not null                         |
| updated_at    | datetime  | not null                         |


## `Odds`

| column name   | data type | details                          |
|---------------|-----------|----------------------------------|
| id            | integer   | not null, primary key            |
| user_id       | integer   | not null, foreign key            |
| game_id       | integer   | not null, foreign key            |
| team_id       | integer   | not null, foreign key            |
| type          | string    | string(50), not null             |
| value         | integer   | not null                         |
| status        | string    | string(50), not null             |
| created_at    | datetime  | not null                         |
| updated_at    | datetime  | not null                         |


## `Game Results` 

| column name    | data type | details                          |
|----------------|-----------|----------------------------------|
| id             | integer   | not null, primary key            |
| user_id        | integer   | not null, foreign key            |
| game_id        | integer   | not null, foreign key            |
| home_team_score| integer   | not null                         |
| away_team_score| integer   | not null                         |
