* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

------------------------

* `/`
  * `ItemIndex`
    * `ItemIndexItem`

----------------------

* `/user/:user_id`
  * `UserShow`

-------------------

* `/shop/:shop_id`
  * `ShopShow`
  * `ItemIndex`
    * `ItemIndexItem`
 * `ReviewIndex`
   * `ReviewIndexItems`

----------------------

* `/create_shop`
  * `CreateShopComponent`
    * `CreateItemComponent`

---------------------

* `/item/:item_id`
  * `ItemShow`
  * `ShopComponent`
    * `ItemIndex`
      * `ItemIndexItem`
  * `ReviewIndex`
    * `ReviewIndexItem`

----------------------

* `/create_item`
  * `CreateItemComponent`

----------------------
* `/cart`
  * `CartShow`
    * `CartItem`