**HTML**|-|-
---|---|---
`get`|`/`|StaticPagesController#root

**users**|-|-
---|---|---
`post`|`/api/users`|create an account
`get`|`/api/users`|gets owner of shop, logged in user, and review writers
`get`|`/api/users/:id`|gets info on specific user
`patch`|/`api/users/:id`|edits user

**session**|-|-
---|---|---
`post`|`/api/session`|log in
`delete`|`/api/session`|log out

**shop**|-|-
---|---|---
`post`|`/api/shops`|create a new shop
`get`|`/api/shops`|gets shops based on items or shops owned by user
`get`|`/api/shops/:id`|get info from specific shop
`patch`|`/api/shops/:id`|edit shop's fields

**items**|-|-
---|---|---
`post`|`/api/items`|create item
`get`|`/api/items`|gets shop's items
`get`|`/api/items/:iid`|gets specific item
`patch`|`/api/items/:id`|edits item's fields

**reviews**|-|-
---|---|---
`post`|`/api/items/:item_id/reviews`|post a review for an item
`get`|`/api/items/:item_id/reviews`|gets all reviews for an item and then reviews for shop
`get`|`/api/shop/:shop_id/reviews`|gets all reviews for a shop
`patch`|`/api/items/:item_id/reviews/:id`|edit review for an item

**cart_items**|-|-
---|---|---
`post`|`/api/cart_items`|creates a new item or updates cart_item with same user/item id that is not bought
`get`|`/api/user/:user_id/cart_items`|gets all cart_items of user
`delete`|`/api/cart_items/:id`|deletes cart_item (remove item from shopping cart)