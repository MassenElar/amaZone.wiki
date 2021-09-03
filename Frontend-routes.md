# Frontend Components 
* Root
   *  App 
      * `NavBar`
        * `NavLinks`
        * `SearchBar`
        * `CurrentUserName` if not logged in `Singing In`
      * [Component]
***
The following App routes will render components as [Component]
# if logged in 
* `/product/:productId` - product show 
  * `ProductDetails`
  * `ProductIndex`
     * `productIndexIitem`
  * `ReviewsIndex` - reviews that belong the current product 
     * `ReviewsIndexItem`
* `/reviews/new` - add a new a review 
  * `ReviewsForm`
* `/cart/edit` - update cart 
  * `ProductIndex` - products related to the current user 
* `/cart/show` - route for the cart 
***

# Either

* `/`
  * `Products` - all products 
* `/search` 
  * `SearchResult` - Search by product name 
     * `ProductsIndex`

***
# if Logged Out  
* `/login`
   * `sessionForm`
* `/signup`
   * `sessionForm`
***

The NavBar will be not be rendered for the the following routes 
# if not logged in 
* `/login`
* `/signup`



     



