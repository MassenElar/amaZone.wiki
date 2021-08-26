# Database Schema 

## Users

|     col name    | data type | details                   |
|:---------------:|:---------:|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| username        | string    | not null, indexed, unique |
| password-digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* email indexed, unique: true 
* username indexed, unique: true 
* session_token indexed, unique: true.

//some column may be changed, added or removed.
## Products

|     col name     | data type | details               |
|:----------------:|:---------:|-----------------------|
| id               | integer   | not null, primary key |
| product_name     | string    | not null              |
| product_category | string    | not null              |
| product_price    | Decimal   | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

## Comments 
|   col name   | data type | details                        |
|:------------:|:---------:|--------------------------------|
| id           | integer   | not null, primary key          |
| body         | text      | not null                       |
| commenter_id | integer   | not null, indexed, foreign key |
| product_id   | integer   | not null, foreign key          |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* commenter_id indexed and belongs to a user
* product_id belongs to a product 

// some column may be added later

## Ratings 
|  col name  | data type | details                        |
|:----------:|:---------:|--------------------------------|
| id         | integer   | not null, primary key          |
| rating     | integer   | not null                       |
| rater_id   | integer   | not null, indexed, foreign key |
| product_id | integer   | not null, foreign key          |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* rater_id indexed and references users
* product_id references products 

// some column may be changed later

## Cart Table 

|  col name  | data type | details                        |
|:----------:|:---------:|--------------------------------|
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, foreign key, indexed |
| product_id | integer   | not null, foreign key          |
| quantity   | integer   | not null                       |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* user_id indexed and references users 
* cart has many products

// the cart table will be modified according to the other tables relationships  


