# Backend Routes
# HTML 
* `GET / StaticPagesController#root`
# API Routes
## Users 
* `GET /api/users/:id`: returns the user information(username, email, cart)
* `POST /api/users`: signup a new user  
## Session
* `POST /api/session`: log in an existing user   
* `DELETE /api/session`: log out the current user
## Products 
* `GET /api/products`: this route will be used to populate the landing page with products  
* `GET /api/products/:id` returns the product with the given id and will include all details about the product(name, price, description, inventory, picture, reviews) 
* `GET /api/products/search` searches content of products and returns matching products  
## Reviews 
* `GET /api/products/product_id/reviews`: returns all product reviews   
* `POST /api/products/product_id/reviews`: create a new review 
* `PATCH /api/products/product_id/reviews/:id` update existing review 
* `DELETE /api/products/product_id/reviews/:id` delete existing review   
## Cart items
* `GET /api/cart_items`: returns a current user cart items
* `POST /api/cart_items/:id`: update a current user cart item(update quantity)
* `DELETE /api/cart_items/:id`: delete a current user cart item  

// Note: review will not have a GET route we will get this routes using jbuilder on products show 