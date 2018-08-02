```js
  {
  entities: {
    users: {
      1: {
        id:1,
        username: "name",
        email: "e@mail.com",
        image_url: "image.com/image/1"
      },
      2: {
        id: 1,
        username: "name",
        email: "e@mail.com",
        image_url: "image.com/image/1"
      }
    },
    products: {
      1: {
        id: 1,
        name: "product one",
        price: "10000",
        available: 20,
        description: "the first of many",
        
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```