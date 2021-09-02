# Database Schema 

## Users

|     col name    | data type | details                   |
|:---------------:|:---------:|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* email indexed, unique: true  
* session_token indexed, unique: true.

## Products

|     col name       | data type | details                           |
|:------------------:|:---------:|-----------------------------------|
| id                 | integer   | not null, primary key             |
| product_name       | string    | not null, indexed                 |
| product_category   | string    | not null, indexed                 |
| product_desciption | text      | not null                          |
| product_price      | decimal   | not null                          |
| seller_id          | integer   | not null, indexed, foreign key    |
| created_at         | datetime  | not null                          |
| updated_at         | datetime  | not null                          |
* product_name, product_category, indexed 
* seller_id, indexed

// I may add a seller table later 
## Reviews 
|   col name   | data type | details                                |
|:------------:|:---------:|----------------------------------------|
| id           | integer   | not null, primary key                  |
| title        | string    | not null                               |
| body         | text      | not null                               |
| rating       | integer   | not null                               |
| reviewer_id  | integer   | not null, indexed, foreign key         |
| product_id   | integer   | not null, indexed, foreign key         |
| created_at   | datetime  | not null                               |
| updated_at   | datetime  | not null                               |
* reviewer_id indexed and belongs to a user   
* product_id belongs to a product
* reviews belong to a product
* reviews belong to a user  
 
 
## Cart Table 

|  col name  | data type | details                        |
|:----------:|:---------:|--------------------------------|
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, indexed, foreign key |
| product_id | integer   | not null, indexed, foreign key |
| quantity   | integer   | not null                       |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* user_id indexed and references users 
* cart has many products



