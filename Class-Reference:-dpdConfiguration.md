A dpdConfiguration object describes a field that has to be set by the front-end user. 

It exists of:
* A label  
Human readable label that is placed around the input field
* A name (required)  
Identification of the field (think html forms)
* A type  
The type of input filed (think html forms: text, password, option, select, ...)  
* A value  
For for example an option or checkbox (can be used as default value for other input fields)  
* Children (array)  
Nested dpdConfiguration fields to group for example radio buttons together  
* A validation (anonymous) function  
Used to check if the input is as expected.  

# Examples
## Text
```php
new dpdConfiguration( array(
  "label" => "DelisID"
  ,"name" => "delis_id" 
  ,"type" => "text"
  ,"validate" => function($var){return (is_string($var) && strlen($var) == 8);}
));
```

WORK IN PROGRESS ...