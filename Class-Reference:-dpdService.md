A dpdService object describes a service that your library can provide.

It exists of:  
* A **parentId**  
The UID of your library
* A **label**  
Human readable label  
* A **description**  
Human readable description
* A **name** (required)    
Identification of the field (think html forms)  
* A **type**  
The type of the service (see [services](#possible-services) below)  
* A validation (anonymous) function  (**validate**)  
Used to check if the input is as expected.  

# Possible services:
 
* **classic**  
A basic delivery according to international lead times.
* **parcelshop**  
A parcel shop delivery (a locator is not limited to this service only)
* **retour**  
A parcel shop return solution (no CR)
* **saturday**  
Saturday delivery
* **sunday**  
Sunday delivery
* **same_day**  
Same day delivery
* **express**  
Express delivery

Your library doesn't need to provide all of them.  

# Examples
## Classic
```php
new dpdService( array(
  "parentId" => self::UID
  ,"label" => "Home Delivery"
  ,"description" => "Get your parcel delivered at your place."
  ,"name" => "home_predict" 
  ,"type" => dpdService::classic
  // We want to make sure that the email address is set for this delivery option, before generating a label.
  ,"validate" => function($order){return !empty($order->receiver->email);} 
));
```
## Express
```php
new dpdService( array(
  "parentId" => self::UID
  ,"label" => "Express"
  ,"description" => "Get your parcel delivered at your place. Garanteed before 12 o'clock"
  ,"name" => "express" 
  ,"type" => dpdService::express
  ,"validate" => function($order){
    return delicomWebServiceLibrary::isExpressPossible($order->sender->location, $order->receiver->location);
  } 
));
```
## Parcelshop
```php
new dpdService( array(
  "parentId" => self::UID
  ,"label" => "Pickup"
  ,"description" => "Can't be home? Pick up your parcel in a Pickup store near you."
  ,"name" => "pickup" 
  ,"type" => dpdService::pickup
  ,"validate" => function($order){ return true; } 
));
```