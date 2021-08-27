# Backend Routes
# HTML 
* `GET / StaticPagesController#root`
# API Routes
## Users 
* `GET /api/user`: returns the user information
* `POST /api/users`: returns the sign up page 
## Session
* `POST /api/session`: returns the login page 
* `DELETE /api/session`: log out the user
## Products 
* `GET /api/products`: returns the whole products 
* `GET /api/product/:id` returns the product with the given id 
## Comments AKA Reviews 
* `POST /api/comments`: create a new comment 
* `PATCH /api/comments/:id` update existing comment 
* `DELETE /api/comments/:id` delete existing comment  
## Ratings 
* `POST /api/ratings`: rate a product  
* `PATCH /api/ratings/:id` update an existing rating 
## Cart
* `GET /api/carts/user_id`: returns a user's cart 
* `POST /api/carts/user_id`: update a user's cart
* `DELETE /api/carts/user_id`: delete a user's cart  

// Note: Comments and Ratings will not have a GET route we will get this routes using jbuilder on products show 