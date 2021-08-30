```js
{
   entities: {
      users: {
         1: {
            id: 1,
            firstname: "Anomander",
            lastname: "Rake",
            username: "Son of Darkness",
            email: "SOD@gmail.com"
         },
         2: {
            id: 2,
            firstname: "Kaladin",
            lastname: "Stormblessed",
            username: "Windrunner",
            email: "Kal@gmail.com",
         },
         3: {
            id: 3,
            firstname: "Kvothe",
            lastname: "Kingkiller",
            username: "Kote",
            email: "quote@gmail.com"
         },
         4: {
            id: 4,
            firstname: "Thorin",
            lastname: "Oakenshield",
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
            seller_id: 3
         },
         2: {
            id: 2,
            name: "Dragnipur",
            price: 50000000,
            description: "big black legendary soul stealing sword",
            seller_id: 1
         },
         3: {
            id: 3,
            name: "shardblade",
            price: 1000000,
            description: "dead faerie",
            seller_id: 2
         },
         4: {
            id: 4,
            name: "gold",
            price: 10000,
            description: "sell money for more money",
            seller_id: 4
         },
      },
      reviews: {
         1: {
            id: 1,
            title: "how is it magical?",
            description: "false advertisement, i can make a better lute",
            rating: 0.5,
            buyer_id: 4
         },
         2: {
            id: 2,
            title: "Good sword",
            description: "cuts through everything like butter",
            rating: 5,
            buyer_id: 1
         },
         3: {
            id: 3,
            title: "cursed",
            description: "sword is cursed, makes weird noises, horrifying",
            rating: 1,
            buyer_id: 2
         },
      },
      cart_products: {
         1: {
            id: 1,
            quantity: 3,
            buyer_id: 4,
            product_id: 1,
         },
         2: {
            id: 2,
            quantity: 1,
            buyer_id: 1,
            product_id: 3,
         },
         3: {
            id: 2,
            quantity: 1,
            buyer_id: 2,
            product_id: 2,
         }
      }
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