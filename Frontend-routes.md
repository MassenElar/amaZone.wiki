# Organization for Frontend Component 
* Root
   *  App 
      * `NavBar`
        * `NavLinks`
        * `SearchBar`
        * `CurrentUserName` if not logged in `Singing In`
        * `ShoppingCart`
      * [Component]
***
The following App routes will render components as [Component]
# if logged in 
* `/users/:userId` - user profile 
  * `userInfo`
  * `Cart`
* `/users/:userId/edit` - update user info 'name...'
  * `userInfoUpdate`
     * `updateForm`
* `/product/:productId` - product show 
  * `ProductDetails`
  * `Rating` - rating that belongs to the current product 
  * `CommentsIndex` - reviews that belong the current product 
     * `CommentIndexItem`
* `/cart/:cartId/edit` - update cart 
  * `ProductIndex` - products related to the current user 

***

# Either

* `/`
  * `Products` - all products 
* `/search` 
  * `SearchResult` - Search by product name 
     * `ProductsIndex`

***
The NavBar will be not be rendered for the the following routes 
# if not logged in 
* `/login`
* `/signup`
     



