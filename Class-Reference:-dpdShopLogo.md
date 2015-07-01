A dpdShopLogo object provides al the logos needed for a map display. 

It exists of:  
* **active** (required)   
An url pointing to a logo that can be used on a map locator (**https**!! we are in peoples checkout!)
* **inactive**  
An url pointing to a logo that can be used on a map locator if the shop is not active or selectable (**https**!!)  
* **shadow**  
An url pointing to the logo's shadow that can be used on a map locator (**https**!!)

# Examples 
```php
$pickupLogo = new dpdShopLogo(array(
  "active" => "https://..."
  ,"inactive"  => "https://..."
  ,"shaddow" => "https://..."
));
```
