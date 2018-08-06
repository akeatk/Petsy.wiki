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
        email: "e@mail.com",
        img_id: 2
      }
    },
    items: {
      1:{
        id: 1,
        name: "product one",
        price: 10000,
        img_ids: [3,4,5]
      }
    },
    shop: {
      name:"shop1",
      owner:'name',
      created_at: "~",
      
    },
    selected_item:{
      id:3,
      name: 'product 3',
      price: 1200,
      quantity: 120,
      description: 'super product',
      img_ids: [6,7,8]
    }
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