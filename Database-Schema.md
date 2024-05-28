# Database Schema

![image](https://github.com/llfbh33/Capstone-Project/blob/main/DB-schema/PenCrafted-DatabaseShema.png)

## `Users`

| column name   | data type     | details                          |
|---------------|---------------|----------------------------------|
| id            | integer       | not null, primary key            |
| name          | string(60)    | not null                         |
| user_name     | string(60)    | not null, unique                 |
| password      | string(50)    | not null                         |
| profile_image | string(255)   | not null                         |
| theme         | string(50)    | not null, default('default')     |
| created_at    | date          | not null, default(CURRENT_DATE)  |
| updated_at    | date          | not null, default(CURRENT_DATE)  |


## `Notebooks`

| column name | data type     | details                           |
|-------------|---------------|-----------------------------------|
| id          | integer       | not null, primary key             |
| user_id     | integer       | not null, foreign key             |
| name        | string(100)   | not null,                         |
| about       | string(400)   |                                   |
| created_at  | date          | not null, default(CURRENT_DATE)   |
| updated_at  | date          | not null, default(CURRENT_DATE)   |

* A notebook should be deleted if a user deletes their account.


## `Entries`

| column name | data type   | details                           |
|-------------|-------------|-----------------------------------|
| id          | integer     | not null, primary key             |
| user_id     | integer     | not null, foreign key             |
| notebook_id | integer     | not null, foreign key             |
| name        | string(100) | not null                          |
| content     | blob        | not null                          |
| created_at  | date        | not null, default(CURRENT_DATE)   |
| updated_at  | date        | not null, default(CURRENT_DATE)   |

* An entry should be deleted if a notebook is deleted.


## `Posts`

| column name       | data type   | details                         |
|-------------------|-------------|---------------------------------|
| id                | integer     | not null, primary key           |
| entry_Id          | integer     | not null, foreign key           |
| message           | string(250) |                                 |
| created_at        | date        | not null, default(CURRENT_DATE) |
| updated_at        | date        | not null, default(CURRENT_DATE) |

* A post should be deleted if an entry is deleted or turned to private.


## `Comments`

| column name       | data type   | details                         |
|-------------------|-------------|---------------------------------|
| id                | integer     | not null, primary key           |
| user_id           | integer     | not null, foreign key           |
| enrty_id          | integer     | not null, foreign key           |
| comment           | string(600) | not null,                       |
| created_at        | date        | not null, default(CURRENT_DATE) |
| updated_at        | date        | not null, default(CURRENT_DATE) |

* A comment should NOT be deleted if an entry is turned to private - a user should be able to see all comments on the.
     entry/:entryId page so they can use the provided information while improving their writing.
* A comment should be deleted if an entry is deleted.

## BONUS

![image](https://github.com/llfbh33/Capstone-Project/blob/main/DB-schema/PenCrafted-DatabaseSchemaBonus.png)


## `Followers` - join table

| column name   | data type | details                         |
|---------------|-----------|---------------------------------|
| follower_id   | integer   | not null, foreign key           |
| following_id  | integer   | not null, foreign key           |
| created_at    | date      | not null, default(CURRENT_DATE) |
| updated_at    | date      | not null, default(CURRENT_DATE) |

* A followers connection should be deleted if a user deletes their account.

## `Likes`

| column name   | data type     | details                         |
|---------------|---------------|---------------------------------|
| id            | integer       | not null, primary key           |
| post_id       | integer       | not null, foreign key           |
| is_liked      | boolean       | not null                        |
| created_at    | date          | not null, default(CURRENT_DATE) |
| updated_at    | date          | not null, default(CURRENT_DATE) |

* All likes associated with a post will be deleted if the post is removed.

## `Tags`

| column name   | data type     | details                         |
|---------------|---------------|---------------------------------|
| id            | integer       | not null, primary key           |
| entry_id      | integer       | not null, foreign key           |
| note          | string(255)   | not null                        |
| tag_section   | string(500)   |                                 |
| created_at    | date          | not null, default(CURRENT_DATE) |
| updated_at    | date          | not null, default(CURRENT_DATE) |

* A tag should be deleted if an entry is deleted.
