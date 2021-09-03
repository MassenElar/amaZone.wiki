```javascript 
{
    entities: {
        users: {
            1: {
                id: 11,
                email: "oussama@gamil.com",
                username: "OussamaElar",
                profileImg: "somepath/oussama.png"
            },
            // The current user might see another user's comment on a product 
            2: {
                id: 2,
                username: "Ouss",
                profileImg: "somepath/ousselar.png"
            },

        products: {
            1: {
                id: 1,
                productName: "Samsung A72",
                ProductCategoryId: 1,
                overAllRating: 4.5, // all users will see the over all rating made by other users 
                price: 590.00,
                productImg: "somepath/item1.png" 
            },
            2: {
                id: 2,
                productName: "Leather Wallet",
                ProductCategoryId: 2,
                overAllRating: 4.5, 
                price: 590.00,
                productImg: "somepath/item2.png"
            },

        },
        category: {
            1: {
                id: 1,
		name: "Phones",
            },
            2: {
                id: 2,
		name: "Accessories",
            },
    	  },
        reviews: {
            1: {
                id: 1,
                reviewerId: 1,
                title: "Useful product",
                body: "awesome product",
                rating: 4,
                productId: 1,
                createdAt: "2021-09-01T07:28:26.524Z"
            },
          2: {
                id: 2,
                reviewerId: 1,
                title: "Not good",
                body: "bad product",
                rating: 2,
                productId: 2,
                createdAt: "2021-08-01T07:28:26.524Z"
            },

        },
        
          cart: {
            1: {
                id: 1,
                productId: 1,
                quantity: 2,
            },
            2: {
                id: 1,
                productId: 2,
                quantity: 1,
            },
    	  },
    },

    ui: {
        loading: false/true 
    },
    session: {
        currentUserId: 1
    },
    errors: {
        login: ["Wrong email or password!!"],
        commentSubmit: ["review cannot be blank."]
    }
}

```