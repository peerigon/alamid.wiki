You can define middleware for **services** and **validators**. 
Middleware should be used to validate stuff an aggregate raw-data and/or instantiate models.
Services won't have access to session-related data, so all session-handling should be done in middleware. 
 
If a middleware defined a **Model**, the automatic model-loading will be skipped and the model will be passed directly. 

Possible use-cases: 
- end request if data is not valid
- check permissions
- add session-related data to the model 
- redirect requests

## Middleware-Definition
**alamid** will look at the following paths for middleware-definitions:

- **Service-Middleware:** appDir/services/servicesMiddleware.js
- **Validator-Middleware:** appDir/validators/validatorsMiddleware.js 

The modules have to export an object containing the middleware definition.

## Middleware-Signature

```javascript
function myFancyMiddleware(aReq, aRes, next) {
   aRes.setStatusCode(418);
   aRes.setData({ "teapot" : true });
   next();
}
```

The middleware receives the following attributes:

- aRequest (alamidRequest-Object)
- aResponse (alamidResponse-Object)
- next (Callback-function)

If session-support is enabled you can access the session via **alamidRequest**:

```javascript
function sillyPermissionCheck(aReq, aRes, next) {
   var sess = aReq.getSession();
   
   if(!sess.isValidUser) {
      aRes.setStatus("error");
      aRes.setErrorMessage("Unauthenticated");
      //next ends the request
      next(new Error("Unauthenticated"));
      return;
   }
   next();
}
```

Creating a **Model** for use in the called service. 

```javascript
function loadCustomModel(aReq, aRes, next) {
    var sess = aReq.getSession();
    var user = new User(sess.userID); 
    //this model will be passed to the service! 
    //automatic model loading will be skipped
    aReq.setModel(user);
    next();
}
```

## Middleware-Format

