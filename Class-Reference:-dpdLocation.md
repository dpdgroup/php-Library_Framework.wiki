A dpdLocation object describes a ... location, a place somewhere on this globe. (not any further at this time)

It exists of:  
* **formatted_address**   
Eg: "Leuvensesteenweg 350, 3190 Boortmeerbeek Belgium"  
* **street_number**   
Eg: 350  
* **route**  
street, eg: Leuvensesteenweg   
* **locality**   
city: eg: Boortmeerbeek  
* **postal_code**   
eg: 3190  
* **administrative_area_level_1**   
state/region/... eg: Vlaams Gewest  
* **administrative_area_level_2**  
county eg: Vlaams Brabant  
* **administrative_area_level_3**  
* **administrative_area_level_4**  
* **country**  
eg: Belgium  
* **country_A2**  
eg: BE  
* **country_A3**  
eg: BEL  
* **country_N**  
eg: 056  
* **google_place_id**  
* **GLN**  
global location number  
* **lng**  
longitude  
* **lat**  
latitude  

# Methods
## parseData($destructive)  
Takes the known information and tries to fill in the blanks.  
if $destructive = true the known data will be overwritten by the geocoder result.
## getFormattedAddress()
Returns the formatted address, if it wasn't set it is generated.

# Examples