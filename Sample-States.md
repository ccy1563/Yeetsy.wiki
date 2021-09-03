```js
{
   entities: {
      users: {
         1: {
            id: 1,
            firstName: "Anomander",
            lastName: "Rake",
            username: "Son of Darkness",
            email: "SOD@gmail.com"
         },
         2: {
            id: 2,
            firstName: "Kaladin",
            lastName: "Stormblessed",
            username: "Windrunner",
            email: "Kal@gmail.com",
         },
         3: {
            id: 3,
            firstName: "Kvothe",
            lastName: "Kingkiller",
            username: "Kote",
            email: "quote@gmail.com"
         },
         4: {
            id: 4,
            firstName: "Thorin",
            lastName: "Oakenshield",
            username: "greedydwarf",
            email: "ilikemoney@gmail.com"
         },
      },
      products: {
         1: {
            id: 1,
            name: "magical lute",
            price: 500,
            description: "still need skill to play",
            sellerId: 3
         },
         2: {
            id: 2,
            name: "Dragnipur",
            price: 50000000,
            description: "big black legendary soul stealing sword",
            sellerId: 1
         },
         3: {
            id: 3,
            name: "shardblade",
            price: 1000000,
            description: "dead faerie",
            sellerId: 2
         },
         4: {
            id: 4,
            name: "gold",
            price: 10000,
            description: "sell money for more money",
            sellerId: 4
         },
      },
      reviews: {
         1: {
            id: 1,
            title: "how is it magical?",
            description: "false advertisement, i can make a better lute",
            rating: 0.5,
            buyerId: 4
         },
         2: {
            id: 2,
            title: "Good sword",
            description: "cuts through everything like butter",
            rating: 5,
            buyerId: 1
         },
         3: {
            id: 3,
            title: "cursed",
            description: "sword is cursed, makes weird noises, horrifying",
            rating: 1,
            buyerId: 2
         },
      },
      cart_products: {
         1: {
            id: 1,
            quantity: 3,
            buyerId: 4,
            productId: 1,
         },
         2: {
            id: 2,
            quantity: 1,
            buyerId: 1,
            productId: 3,
         },
         3: {
            id: 2,
            quantity: 1,
            buyerId: 2,
            productId: 2,
         }
      },
      session: {
	   currentUser: 1
      },
      ui: {
	   modalOpen: true
      },
	errors: {
	   login: [Invalid credentials],
           reviewSubmit: [Invalid review]
      }
   }
}
```