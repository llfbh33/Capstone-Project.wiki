# Database Schema

![image]()

## `Users`

| column name   | data type     | details                          |
|---------------|---------------|----------------------------------|
| id            | integer       | not null, primary key            |
| name          | string(100)   | not null                         |
| user_name     | string(100)   | not null, unique                 |
| email         | string(50)    | not null, unique                 |
| password      | string(50)    | not null                         |
| profile_image | string        | not null                         |
| theme         | string(50)    | not null, default('default')      |
| created_at    | date          | not null, default(CURRENT_DATE)  |
| updated_at    | date          | not null, default(CURRENT_DATE)  |


## `Notebooks`

| column name | data type     | details                           |
|-------------|---------------|-----------------------------------|
| id          | integer       | not null, primary key             |
| user_id     | integer       | not null, foreign key             |
| name        | string(100)   | not null,                         |
| created_at  | datetime      | not null, default(CURRENT_DATE)   |
| updated_at  | datetime      | not null, default(CURRENT_DATE)   |


## `Entries`

| column name | data type   | details                  |
|-------------|-------------|--------------------------|
| id          | integer     | not null, primary key    |
| user_id     | integer     | not null, foreign key    |
| notebook_id | integer     | not null, foreign key    |
| name        | string(100) | not null                 |
| content     | blob        |                          |
| created_at  | datetime    | not null                 |
| updated_at  | datetime    | not null                 |


## `Posts`

| column name       | data type   | details               |
|-------------------|-------------|-----------------------|
| id                | integer     | not null, primary key |
| entry_Id          | integer     | not null, foreign key |
| message           | string(250) |                       |
| created_at        | date        | not null              |
| updated_at        | date        | not null              |


## `Comments`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| user_id           | integer   | not null, foreign key |
| friends_expense_id| integer   | foreign key           |
| group_expense_id  | integer   | foreign key           |
| comment           | string    | not null, string(200) |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |


## BONUS

![image](https://github.com/OrangeTabia/Python-Project/assets/131227932/9eb8aded-b63c-4bd6-87a8-6dd8427687b1)


## `Groups`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| creator_id  | integer   | not null, foreign key |
| name        | string    | string(100), not null |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `Group Memberships`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| group_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `Group Expenses`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| group_id    | integer   | not null, foreign key     |
| description | string    | string(200), not null     |
| amount      | integer   | not null                  |
| settled     | boolean   | not null, default = False |
| expense_date| date      | not null                  |
| notes       | string    | string(200)               |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


## `Group Expense Memberships`
| column name      | data type | details                 |
|------------------|-----------|-------------------------|
| id               | integer   | not null, primary key   |
| user_id          | integer   | not null, foreign key   |
| group_expense_id | integer   | not null, foreign key   |
| is_receiving     | boolean   | not null, default = True|
| amount           | integer   | not null                |
| created_at       | datetime  | not null                |
| updated_at       | datetime  | not null                |
