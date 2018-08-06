```js
  {
  entities: {
    users: {
      1: {
        username: "name",
        email: "e@mail.com",
        img_id: 1
      },
      2: {
        username: "name1",
        email: "e2@mail.com",
        img_id: 2
      }
    },
    items: {
      1:{
        shop_id: 1,
        name: "product one",
        price: 10000,
        img_ids: [3,4,5]
      }
    },
    shop: {
      1:{
        name:"shop1",
        owner_id:2,
        created_at: "~"
      },
    },
    reviews:{
      1:{
        user_id: 1,
        body: 'text text text',
        score:4
      },
      2:{
        user_id:2,
        body: 'less text',
        score:5
      }
    },
    shopping_cart:{
      13: {
        user_id:1,
        item_id: 2,
        quantity:12
      },
      20:{
        user_id:1,
        item_id: 13,
        quantity:1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    item: ["the quantity selected is no longer available."]
  },
  session: { currentUserId: 1 }
}
```