A dpdShopHours object gathers all the information about a shops hours. 

It exists of:  
* **data**  
An array of stdObjects eacht with a start and end property

# Examples 
```php
$shopHours = new dpdShopHours();

$shopHours->addBlock(dpdShopHours::monday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::monday, "1300", "1800");
$shopHours->addBlock(dpdShopHours::tuesday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::tuesday, "1300", "1800");
$shopHours->addBlock(dpdShopHours::wednesday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::wednesday, "1300", "1800");
$shopHours->addBlock(dpdShopHours::thursday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::thursday, "1300", "1800");
$shopHours->addBlock(dpdShopHours::friday, "0700", "1200");
$shopHours->addBlock(dpdShopHours::friday, "1300", "1800");
$shopHours->addBlock(dpdShopHours::saturday, "0700", "1500");
```
