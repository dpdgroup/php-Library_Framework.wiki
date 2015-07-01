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
 
* **[classic](#classic)**  
A basic delivery according to international lead times.
* **[parcelshop](#parcelshop)**  
A parcel shop delivery (a locator is not limited to this service only)
* **[retour](#retour)**  
A return solution
* **[Saturday](#saturday)**  
Saturday delivery
* **[sunday](#sunday)**  
Sunday delivery
* **[same_day](#same-day)**  
Same day delivery
* **[express](#express)**  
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
## Retour
```php
new dpdService( array(
  "parentId" => self::UID
  ,"label" => "Pickup Return"
  ,"description" => "Need to return a parcel? Drop it off at one of our Pickup points"
  ,"name" => "retour" 
  ,"type" => dpdService::retour
  ,"validate" => function($order){ return true; } 
));
```
## Same Day
```php
new dpdService( array(
  "parentId" => self::UID
  ,"label" => "Today"
  ,"description" => "Can't wait? Let us deliver your parcel today."
  ,"name" => "today" 
  ,"type" => dpdService::same_day
  ,"validate" => function($order){ return true; } 
));
```
## Saturday
```php
new dpdService( array(
  "parentId" => self::UID
  ,"label" => "Saturday Delivery"
  ,"description" => "Prefer to be bothered during the weekend? Let us come by on Saturday"
  ,"name" => "saturday" 
  ,"type" => dpdService::saturday
  // We could validate that the label is only generated on Friday ... return date("N") == 5;
  ,"validate" => function($order){ return true; } 
));
```
## Sunday
```php
new dpdService( array(
  "parentId" => self::UID
  ,"label" => "Sunday Delivery"
  ,"description" => "Prefer to be bothered during the weekend? Let us come by on Sunday"
  ,"name" => "sunday" 
  ,"type" => dpdService::sunday
  // We could validate that the label is only generated on Saturday... return date("N") == 6;
  ,"validate" => function($order){ return true; } 
));
```