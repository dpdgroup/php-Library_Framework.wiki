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
   |   |   |  
---|---|---|    
[[checkbox|### checkbox]] | [[image|### image]] | [[tel|### tel]]  
[[color|### color]] | [[month|### month]] | [[text|### text]]   
[[date|### date]] | [[number|### number]] | [[time|### time]]  
[[datetime|### datetime]] | [[password|### password]] | [[url|### url]]   
[[datetime-local|### datetime-local]] | [[radio|### radio]] | [[week|### week]]    
[[email|### email]] | [[range|### range]] |  
[[file|### file]] | [[search|### search]] |  
[[hidden|### hidden]] | [[select|## select]] |   


## input
### checkbox
### color
### date 
### datetime 
### datetime-local 
### email 
### file
### hidden
### image
### month 
### number
### password
```php
new dpdConfiguration( array(
  "label" => "Password"
  ,"name" => "acme_password" 
  ,"type" => "password"
  ,"validate" => function($var){return (strlen($var) == 12);}
));
```
is meant to create something like  
```html
<label for="acme_username">Username</label>
<input type="password" name="ACME[acme_password]" id="acme_password">
```
  
### radio
```php
$result[] = new dpdConfiguration( array(
  "label" => "Live Server"
  ,"type" => "label"
  ,"children" => array(
    new dpdConfiguration( array(
      "label" => "Yes"
      ,"name" => "live_server" 
      ,"type" => "radio"
      ,"value" => "1"
    ))
    ,new dpdConfiguration( array(
      "label" => "No"
      ,"name" => "live_server" 
      ,"type" => "radio"
      ,"value" => "0"
    ))
  )
));
```
is meant to create something like  
```html
<label for="live_server">Live Server</label>
<input type="radio" name="ACME[live_server]" value="1">On<br>
<input type="radio" name="ACME[live_server]" value="0">Off<br>
```  
### range

### search

### tel

### text
```php
new dpdConfiguration( array(
  "label" => "Username"
  ,"name" => "acme_username" 
  ,"type" => "text"
  ,"validate" => function($var){return (is_string($var) && strlen($var) == 8);}
));
```
is meant to create something like  
```html
<label for="acme_username">Username</label>
<input type="text" name="ACME[acme_username]" id="acme_username">
```  
Upon submitting the value the validate function checks if the value is correct, otherwise throws an error.  

### time 
### url
### week 

## Select
```php
$result[] = new dpdConfiguration( array(
  "label" => "Country"
  ,"name" => "acme_country"
  ,"type" => "select"
  ,"children" => array(
    new dpdConfiguration( array(
      "label" => "Belgium"
      ,"type" => "option"
      ,"value" => "BE"
    ))
    ,new dpdConfiguration( array(
      "label" => "Luxemburg"
      ,"type" => "option"
      ,"value" => "LU"
    ))
    ,new dpdConfiguration( array(
      "label" => "Netherlands"
      ,"type" => "option"
      ,"value" => "NL"
    ))
  )
));
```  
is meant to create something like  
```html
<label for="acme_country">Country</label>
<select name="ACME[acme_country]" id="acme_country">
   <option value="BE">Belgium</option>
   <option value="LU">Luxemburg</option>
   <option value="NL">Netherlands</option>
</select> 
```

WORK IN PROGRESS ...