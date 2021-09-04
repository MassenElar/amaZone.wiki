# Database Schema 

## Users

|     col name    | data type | details                   |
|:---------------:|:---------:|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null, indexed                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `email, unique: true`  
* index on `session_token, unique: true`
* index on `username`

## Products

|     col name       | data type | details                           |
|:------------------:|:---------:|-----------------------------------|
| id                 | integer   | not null, primary key             |
| product_name       | string    | not null, indexed                 |
| category_id        | integer   | not null, indexed                 |
| product_desciption | text      | not null                          |
| product_inventory  | integer   | not null                          |
| product_price      | decimal   | not null                          |
| seller_id          | integer   | not null, indexed, foreign key    |
| created_at         | datetime  | not null                          |
| updated_at         | datetime  | not null                          |
* index on `category_id` 
* index on `product_name`
* index on `seller_id`


// I may add a seller table later

## Product Category 
|     col name    | data type | details                   |
|:---------------:|:---------:|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  | 
* Category has many products 

## Reviews 
|   col name   | data type | details                                |
|:------------:|:---------:|----------------------------------------|
| id           | integer   | not null, primary key                  |
| title        | string    |                                        |
| body         | text      |                                        |
| rating       | integer   | not null                               |
| reviewer_id  | integer   | not null, indexed, foreign key         |
| product_id   | integer   | not null, indexed, foreign key         |
| created_at   | datetime  | not null                               |
| updated_at   | datetime  | not null                               |
* index on `[reviwer_id, product_id], unique: true`   
* reviews belong to a product
* reviews belong to a user  
 

## Cart Items

|  col name    | data type | details                        |
|:------------:|:---------:|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| product_id   | integer   | not null, indexed, foreign key |
| quantity     | integer   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* index on `user_id`
* index on `product_id`





