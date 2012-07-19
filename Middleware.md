You can define middleware for **services** and **validators**. 
Middleware should be used to validate stuff an aggregate raw-data and/or instantiate models.
Services won't have access to session-related data, so all session-handling should be done in middleware. 

Middleware can also be used to instantiate a **Model** for the request to be passed on to the service. 
If a middleware defined a model, the automatic model-loading will be skipped and the model will be passed directly. 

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

## Middleware-Format
### Basic Routes 
You can define routes for any method and path. Subpaths will be extended with the middlewares of the parent path. 
**blogPost/comments** will have the ***create/update/delete*** methods of **BlogPost** and the ***read*** method of blogPost/comments. 
```javascript
       var mwDef =  {
            "read /blogPost/comments": blogPostCommentsG,
            "create update delete /blogPost": blogPostCPD,
            "delete /users" : usersD,
            "create /users" : usersC,
            "create update /users/friends": [usersCommentsCU1, usersCommentsCU2],
            "create /users/friends/comments" : usersFriendsCommentsC
        };
        module.exports = mwDef;

```
### Wildcard-Methods
You can define wildcard methods with __*__ which means the given functions apply for ***create/read/updated/delete***.  

```javascript
        var mwDef =  {
            "read /blogPost/comments": blogPostCommentsG,
            "create update delete /blogPost": blogPostCPD,
            "* /blogPost" : blogPostAll
        };
```

### Wildcards-paths 
You can defined methods for the wildcard path. This way you could apply the **readGlobal** function for all ***read-Requests*** on all paths. Wildcards for paths can be set with  __/*__ or simply __/__

```javascript
        var mwDef =  {
            "read /": readGlobal,
            "update /*" : updateGlobal,
            "* /" : makeAllStuffAwesome,
            "create update delete /blogPost": blogPostCPD
        };
```

### Middleware-Order
If there are many middlewares for the same method and path, the methods will be executed in **reverse-order*** of definition. In the example below **blogPostUpdateAndRead** will be executed before **blogPostRead**. 
```javascript
        var mwDef =  {
            "read /blogPost": blogPostRead,
            "read update /blogPost" : blogPostUpdateAndRead
        };
```