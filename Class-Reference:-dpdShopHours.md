A dpdShopHours object gathers all the information about a shops hours. 

It exists of:  
* **data**  
An array of stdObjects eacht with a start and end property

# Examples 
```php
$shopHours = new dpdShopHours();

$shopHours->addBlock(dpdShopHours::monday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::monday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::monday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::monday, "0700", "1200");
```
