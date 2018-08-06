
**HTML**|-|-
---|---|---
get|/|StaticPagesController#root

**users**|-|-
---|---|---
post|/api/users|create an account
get|/api/users|gets owner of shop, logged in user, and review writers
get|/api/users/:user_id|gets info on specific user

**session**|-|-
---|---|---
post|/api/session|log in
delete|/api/session|log out

**items**|-|-
---|---|---
post|api/items|create item to be sold
get|api/items|gets shop's items
get|api/items/:item_id|gets specific item

**shop**|-|-
---|---|---
post|api/shops|create a new shop
get|api/shops|gets shops based on items or shops owned by user
get|api/shops/:shop_id|get info from specific shop
patch|api/shops/:shop_id|edit shop's fields

**reviews**|-|-
---|---|---
post|api/items/:item_id/reviews|post a review for an item
get|api/items/:item_id/reviews|gets reviews for all items of a shop
patch|api/items/:item_id/reviews/:review_id|edit review for an item

**images**|-|-
---|---|---
post|api/images|upload an image
get|api/images|gets all images on the page
get|api/images/:image_id|get specific image

**cart_items**|-|-
---|---|---
post|api/cart_items|creates a new item or updates cart_item with same user/item id that is not bought
get|api/cart_items|gets all cart_items of current user
delete|api/cart_items/:cart_item_id|deletes cart_item (remove item from shopping cart)

