This API is used for sending location information to Curio.

# REQUEST SAMPLE:
* POST /api/v2/location/set HTTP/1.1 
* **Host:** curiotest.turkcell.com.tr 
* **Cache-Control:** no-cache 
* **Content-Type:** application/x-www-form-urlencoded 

**trackingCode**=508RW8WA&**visitorCode**=835a159a-1f0a-400d-b2a2-c7a81f3821de&**sessionCode**=2b7a1120-a534-11e4-8586-63ca635716aa&**lat**=41.005269999999996&**long**=28.97696

# FORM PARAMETER DEFINITIONS:
* **trackingCode** :trackingCode of application defined @Curio
* **visitorCode** :visitorCode of the user given by Curio-SDK
* **sessionCode** :the code taken from session create operation
* **lat** :latitude
* **long** :longitude

## ENVIRONMENTS:
* Test : http://curiotest.turkcell.com.tr
* Prod : http://curio.turkcell.com.tr