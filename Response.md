The alamid-Response Object is used for service and validator-requests. The response will be converted back to the a valid transport-object i.e. http or websockets. 

## Response-Format 
We use the [jSend-Specification](http://labs.omniti.com/labs/jsend) for our JSON-response. You can set your response with the following methods: 

- setStatus
- setData
- setErrorMessage

To leverage HTTP-status-codes as well, we derive the status-code automatically from the **status** of your response:

* error -> 500
* fail -> 500
* success -> 200

But you can always set custom HTTP-status-codes for your response if you want to overwrite the automatically derived status-codes with ```response.setStatusCode(418);```  

### Examples
** Error with request **
```
var request = new Request();
    request.setStatus("error");
    request.setErrorMessage("A title is required");

//returns this json-response
{
    "status" : "error",
    "message" : "A title is required"
}
//derived Status-Code: 500 Internal Server Error
```

** Failed request **
```
var request = new Request();
    request.setStatus("fail");

//returns this json-response
{
    "status" : "fail"
}
//derived Status-Code: 500 Internal Server Error
```

** Successful request **
```
var request = new Request();
    request.setStatus("success");
    request.setData({ "da" : "ta"});

//returns this json-response
{
    "status" : "success",
    "data" : '{ "da" : "data" }' 
}
//derived Status-Code: 200 OK
```

## Attributes
 ```
    "__statusCode" : null,
    "__headers" : {},
    "__data" : "",
    "__status" : "",
    "__errorMessage" : ""
```

## Methods
- setHeader
- setStatusCode 
- setStatus (error/fail/success)
- setData 
- setErrorMessage 




