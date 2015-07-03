A dpdEvent object describes a Track and Trace event.

It exists of:
* **time**  
DateTime object
* **status**  
See [statusses](#statusses) below
* **description**  
A human readable description  

# Statusses
* **error**  
Something went wrong with the parcel  
* **sent**  
The parcel has left the shipper  
* **transit**  
The parcel is travelling  
* **delivery**  
The parcel is out for delivery  
* **delivered**  
The parcel is delivered  


# Examples  
```php
new dpdEvent( array(
  "time" => DateTime::createFromFormat ( "d/m/Y H:i:s" , "02/07/2015 15:30:25" )
  ,"status" => dpdStatus::error
  ,"description" => "The driver reported that the address doesn't exist or is incomplete."
));

new dpdEvent( array(
  "time" => DateTime::createFromFormat ( "d/m/Y H:i:s" , "03/07/2015 13:57:12" )
  ,"status" => dpdStatus::delivered
  ,"description" => "Your parcel was delivered."
));
```