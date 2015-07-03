A dpdContact object describes a person or company complete with contact details and location. 

It exists of:
* **first_name**  
The contacts first name  
* **last_name**  
The contacts last name  
* **company**  
The company name  
* **phone**  
The landline number (format 003221232233)  
* **mobile**  
The mobile number (format 0032123456123)  
* **email**  
The contacts email  
* **location**  
A dpdLocation object with address or other details
* **language**  
Locale code (eg: nl_BE)  

# Examples  
```php
new dpdContact( array(
  "first_name" => "Michiel"
  ,"last_name" => "Van Gucht"
  ,"location" => new dpdLocation( array(
    "route" => "Leuvensesteenweg"
    ,"street_number" => "350"
    ,"locality" => "Boortmeerbeek"
    ,"postal_code" => "3190"
    ,"country_A2" => "BE"
  ))
  ,"email" => "test@dpd.be"
  ,"language" => "nl_BE"
));
```