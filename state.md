```javascript 
{
    entities: {
        users: {
            1: {
                id: 11,
		firstName: "Oussama",
		lastName: "Elarabi",
                email: "oussama@gamil.com",
                username: "OussamaElar",
                profileImg: "somepath/oussama.png"
            },
            // The current user might see another user's comment on a product 
            2: {
                id: 2,
                userName: "OussElar",
                firstName: "Ouss",
                profileImg: "somepath/ousselar.png"
            },

        products: {
            1: {
                id: 1,
                productName: "Samsung A72",
                ProductCategory: "Phones",
                overAllRating: 4.5, // all users will see the over all rating made by other users 
                price: 590, 
                addedAt: "2021-06-10T15:17:50.170Z"
            },
            2: {
                id: 2,
                productName: "Leather Wallet",
                ProductCategory: "Accessories",
                overAllRating: 4.5, 
                price: 590, 
                addedAt: "2021-06-10T15:17:50.170Z"
            },

        },
        comments: {
            1: {
                id: 1,
                commenterId: 1,
                body: "awesome product",
                productId: 1,
                createdAt: "2021-09-01T07:28:26.524Z"
            },
          2: {
                id: 2,
                commenterId: 1,
                body: "bad product",
                productId: 2,
                createdAt: "2021-08-01T07:28:26.524Z"
            },

        },
        ratings: {
            1: {
                id: 1,
		rating: 4,
                raterId: 1,
                productId: 2,
            },
            2: {
                id: 2,
		rating: 5,
                raterId: 2,
                productId: 1,
            },
    	  },
          Cart: {
            1: {
                id: 1,
		userId: 2,
                productId: 1,
                quantity: 2,
            },
            2: {
                id: 1,
		userId: 2,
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