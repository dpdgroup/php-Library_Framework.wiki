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

