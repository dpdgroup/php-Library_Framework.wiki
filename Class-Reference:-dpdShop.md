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

