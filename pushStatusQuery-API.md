This API is used for sending push messages to devices.

=== REQUEST SAMPLE: 
* GET /sapi/push/status/{pushId}/{authToken}
* Content-Type: application/json

=== REQUEST PARAMETER DEFINITIONS:
* *pushId* : ID of sent push @Curio
* *authToken* : a token which is generated using HmacMD5 encryption on "pushId + currentTime(yyyyMMddHHmm) + apiKey of the application @Curio"

=== RESPONSE:
* *state* : The state of the push message which is being queried. 
* *messages* : List of sent messages with customId and token information.

=== ENVIRONMENTS:
* Test : http://curiotest.turkcell.com.tr
* Prod : http://curio.turkcell.com.tr

== States
* RUNNING 
* CANCELLED
* FINISHED
* ERROR
