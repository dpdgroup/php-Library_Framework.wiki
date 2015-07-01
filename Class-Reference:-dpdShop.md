A dpdShop object describes a shop that will be shown in a locator. 

It exists of:  
* An **id** (required)  
This id will be fed back in the order for label generation.  
* An **active** value (required)    
Defines if a shop can be selected or not. (eg: on holiday).  
* A **name** (required)  
The shop name  
* A **location** (required)   
A dpdLocation object with address and/or geodata filled in.  
* Extra **info**   
Eg: 'opposite the bus station "Centrym"'  
* **business_hours**  
An array containing dpdShopHours object defining when the shop is open.  
* A **logo** (required)  
A dpdShopLogo object that will be used to display the shop on a map or ...
* **image_url**  
An url pointing to an image of the shop (preferable **https**)
* **services**
An array containing the possible services listed below.

# Possible Services  
* **pickup**  
Collection is possible  
* **retour**  
Drop off of a return parcel is possible  
* **cod**  
Collection with cash on delivery is possible  
* **ident**  
Collection with id confirmation  
* **swap**  
In store swap is possible  
* **offline**  
The store sells offline labels  
* **online**   
The store accepts prepaid labels  

# Examples
```php
// Needed to define a new shop
$shopHours = new dpdShopHours();
$shopHours->addBlock(dpdShopHours::monday, "0700","1200");
$shopHours->addBlock(dpdShopHours::monday, "1300","1800");
$shopHours->addBlock(dpdShopHours::tuesday, "0700","1200");
$shopHours->addBlock(dpdShopHours::tuesday, "1300","1800");

$pickupLogo = new dpdShopLogo(array(
  "active" => "https://..."
  ,"inactive"  => "https://..."
  ,"shaddow" => "https://..."
));

// Real example
$myShop = new dpdShop(array(
  "id" => "001"
  ,"active" => true
  ,"name" => "My Test Shop"
  ,"location" => new dpdLocation(array(
    "route" => "churchstreet"
    ,"street_number" => "5A"
    ,"locality" => "Brussels"
    ,"postal_code" => "3190"
    ,"country" => "BE"
    ,"lng" => "4.3753899"
    ,"lat" => "50.854975"
  ))
  ,"business_hours" => $shopHours 
  ,"logo" => $pickupLogo
  ,"services" => array(
    dpdShop::offline  
  )
));

// Add a single service to the shop
$myShop->addService(dpdShop::pickup);

// Add multiple services to the shop  
$myShop->addServices(array(
  dpdShop::retour
  ,dpdShop::online
));   
```

