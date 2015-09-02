This API is used for creating and ending event.

## EVENT CREATE

### REQUEST SAMPLE:
* POST /v2/event/create 
* Content-Type: application/x-www-form-urlencoded
* FormParameters: *sessionCode*=AAAA-BBBB-CCCC-DDDD&*trackingCode*=ASD1234&*visitorCode*=1111-2222-3333-4444&*hitCode*=5555-6666-7777-8888&*eventKey*=key&*eventValue*=value&*eventLabel*=label

### FORM PARAMETER DEFINITIONS:
* *trackingCode* :trackingCode of application defined @Curio
* *sessionCode* :the code taken from session create operation
* *visitorCode* :visitorCode of the user given by Curio-SDK
* *hitCode* :hit code received from hit create response
* *eventKey* :event key value. You can create event categories and sub-categories by using angle bracket (greater than symbol). 
e.g. Category1>Category2>...>CategoryN
* *eventValue* :event value
* *eventLabel* :optional parameter event label value
* *sessionTimeout* :optional parameter for session timeout

## EVENT END

### REQUEST SAMPLE:
* POST /v2/event/end
* Content-Type: application/x-www-form-urlencoded
* FormParameters: *sessionCode*=AAAA-BBBB-CCCC-DDDD&*trackingCode*=ASD1234&*visitorCode*=1111-2222-3333-4444&*eventCode*=5555-6666-7777-8888

### FORM PARAMETER DEFINITIONS:
* *trackingCode* :trackingCode of application defined @Curio
* *sessionCode* :the code taken from session create operation
* *visitorCode* :visitorCode of the user given by Curio-SDK
* *eventCode* :event code received from event create response
* *eventDuration* (optional): predefined event duration for offline events

### ENVIRONMENTS:
* Test : http://curiotest.turkcell.com.tr
* Prod : http://curio.turkcell.com.tr