This API is used for getting Visitor information by Push Token.

# REQUEST SAMPLE:
* **GET** /sapi/visitor/byPushToken/**TRACKING_CODE**/**PLATFORM_TYPE**/**PUSH_TOKEN**/**AUTH_TOKEN** HTTP/1.1
* **Host:** curiotest.turkcell.com.tr
* **Cache-Control:** no-cache
* **Content-Type:** application/x-www-form-urlencoded

# RESPONSE SAMPLE:

`{`
    `"trackingCode": "508RW8WA",`
    `"visitorCode": "f0cdc133-791a-4dde-8445-3478249b4939",`
    `"lastTime": 1422430549118,`
    `"ip": "127.0.0.1",`
    `"os": "Windows 7",`
    `"screen": "1920x1080",`
    `"visitCount": 396,`
    `"pushToken": "f0cdc133-791a-4dde-8445-3478249b4939",`
    `"customId": "CUSTOM_ID"`
`}`

# PATH VARIABLE DEFINITIONS:
* **trackingCode** :trackingCode of application defined @Curio
* **platformType** :visitors platform type (IOS, ANDROID, WEB, ...)
* **pushToken** :visitors push token
* **authToken** :authorization token

## ENVIRONMENTS:
* Test : http://curiotest.turkcell.com.tr
* Prod : http://curio.turkcell.com.tr