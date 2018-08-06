* Root
  * App
  * NavBar
  * (main component goes here)
  * Footer

------------------------

* /
  * ItemIndex
    * ItemIndexItem

----------------------

* /shop/:shop_id
  * ShopComponent
    * ItemIndex
      * ItemIndexItem
 * ReviewIndex
   *ReviewIndexItems

----------------------

* /shops
  * CreateShopComponent
    * CreateItemComponent

---------------------

* /items/:item_id
  * ItemShow
  * ShopComponent
    * ItemIndex
      * ItemIndexItem

----------------------

* /items
  * CreateItemComponent

----------------------
* /cart
  * CartShow
    * CartItem