**1. Copy the interfaces/dpdLibraryInterface.php file to the libraries folder**  
This Interface is a way of ensuring that you have everything the main library structure expects. (everything except for the UID, but more about that later)  

![wiki/createLibrary/001](https://raw.githubusercontent.com/dpdgroup/php-Library_Framework/master/wiki/createLibrary/createLibrary001.png)  

**2. Rename the newly created file, be as descriptive as possible**  
Say that I want to create a shipping library for my company ACME, internally we refer to our web services as 'the connector' so I'll call my library ACMEConnectorLibrary.php

![wiki/createLibrary/002](https://raw.githubusercontent.com/dpdgroup/php-Library_Framework/master/wiki/createLibrary/createLibrary002.png)

**3. Open your library and make the following adjustments**  
**3.1 Make it a class:**
```php
interface dpdLibraryInterface {
```
becomes
```php
class ACMEConnectorLibrary implements dpdLibraryInterface {
```  
This tells your server that you want to create a new class while following the rules that are defined by the dpdLibraryInterface.  

**3.2 Define the constructor**
```php
  public function __construct($config, dpdCache $cache);
```
becomes
```php
  public function __construct($config, dpdCache $cache){
    $this->config = $config;
    $this->chache = $cache;
  }
```
This construct method is called when a new instance of your library is required. The main library will hand the current configuration and cache object down to your library. You could do al kinds of stuff in the construct method, but for now this is a minimal example.  
>Note:  
>By copying the interface file you now have all the information about what is passed to your class just above each method.  
> Eg:
> ```php
>  /**
>   * @param stdObject $config The actual configuration.
>   * @param dpdCache $cache A simple cache object to save and retrieve data.
>   * @return dpdLibraryInterface
>   */
>```
>Tells us that the construct method will be handed a stdClass object with the configuration fields and a dpdCache object that you can use to save an retrieve data.  

**3.3 Define getConfiguration method**  
```php
  static function getConfiguration();
```
becomes
```php
  static function getConfiguration(){
    $result = array();
    $result[] = new dpdConfiguration( array(
      "label" => "Username"
      ,"name" => "acme_username" 
      ,"type" => "text"
      ,"validate" => function($var){return (is_string($var) && strlen($var) == 12);}
    ));
    $result[] = new dpdConfiguration( array(
      "label" => "Password"
      ,"name" => "acme_password" 
      ,"type" => "password"
      ,"validate" => function($var){return is_string($var);}
    ));
    return $result;
  }
```
This method will return an array containing two configuration fields that will be shown in the front-ends configuration.
  1. The acme connector username
  2. The acme connector password  

For more information about the dpdConfiguration class please visit its own wiki page.

WORK IN PROGRESS ...
