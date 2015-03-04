This API is used for un-registering push token of device from Curio

##REQUEST SAMPLE:
* POST /api/v2/visitor/unregister (/api/visitor/unregister)
* Content-Type: application/x-www-form-urlencoded
* FormParameters: *sessionCode*=GFGF-GFDG-RRER-FDFS&*trackingCode*=5L54XP88&*visitorCode*=DSDS-ERER-EREF-DGD&*pushToken*=6a46c93468fc7510f85173f307aaa81e720789c2db6593c6e9448b5191cec263&*customId*=555555

##FORM PARAMETER DEFINITIONS:
* *sessionCode* : the code taken from session create operation
* *trackingCode* : trackingCode of application defined @Curio
* *visitorCode* : visitorCode of the user given by Curio-SDK
* *pushToken* : optional push token taken from GCM & APNS
* *customId* : optional parameter for setting a "CustomId" for the client
* **Note:** At least pushToken or customId must be given in order to register token successfully.

##ENVIRONMENTS:
* Test : http://curiotest.turkcell.com.tr
* Prod : http://curio.turkcell.com.tr