This API is used for getting Visitor information by Custom ID.

# REQUEST SAMPLE:
* **POST** /sapi/visitor/byCustomId/**PROFILE_ID**/**PLATFORM_TYPE**/**CUSTOM_ID**/**AUTH_TOKEN**?customId=**CUSTOM_ID** HTTP/1.1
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
* **profileID** :profile id of application defined @Curio
* **platformType** :visitors platform type (IOS, ANDROID, WEB, ...)
* **customID** :visitors custom id
* **authToken** :authorization token

## ENVIRONMENTS:
* Test : http://curiotest.turkcell.com.tr
* Prod : http://curio.turkcell.com.tr