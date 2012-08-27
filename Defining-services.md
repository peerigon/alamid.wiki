## Service format
Services have to be modules, exposing a single object with methods for each service-type you want to support.
We encourage you to use nodeclass-classes, but you could also expose simple objects.  

- create
- read
- readCollection
- update
- delete

Services have no access to the originated request. If you want to use sessions, manipulate rawData or pass your own model/modelInstance to the service you should make use of [[Middleware]]. 

The module has to be exposed with ```module.exports = myServiceClass;```

### Naming ###
- Server: myService.server.class.js
- Client: myService.client.class.js

### Function-call signature 
#### Server
``` 
    create : function(ids, model, callback) {

    },
    read: function(ids, callback) {

    },
    readCollection : function(ids, params, callback) {

    },
    update : function(ids, model, callback) {

    },
    delete : function(ids, callback) {

    }
```

#### Client
``` 
    create : function(remoteService, ids, model, callback) {

    },
    read: function(remoteService, ids, callback) {

    },
    readCollection : function(remoteService, ids, params, callback) {

    },
    update : function(remoteService, ids, model, callback) {

    },
    delete : function(remoteService, ids, callback) {

    }
```

The remoteService can be called to contact the server-service. 

```
 read : function(remoteService, ids, callback){
        
        if(remoteService !== false) {
            //forward to server-service!
            remoteService(ids, callback);
        }
        else{
            //do client only handling
            callback({ status : "false", message : "No client handler defined and remote was disabled"});
        }
    }
```
### Callback signature 
```
callback({ 
     "status" : "success", 
     "data" : { 
        "id" : 1, 
        "ids" : { 
            "parentObject" : 2 
        }, 
        name" : "pumuckl" 
     }
});

//or with error 
callback(new Error("Something's wrong?!");

//or this way
callback({
   status : "error",
   message : "crazy errorz"
});
```

- **status** : success/fail/error (optional)
- **message** : String (optional)
- **data** : Object (optional)

```javascript

//blogPostService.server.class.js

read : function(ids, callback) {
   readModelFromDb(ids.blogPost, function(status, dbModelData) {
       callback({ status : status, data : dbModelData });
   });
}
```

### BlogPostService.server.class.js
```javascript
"use strict";

var memStorage = require("./memStorage.js");

var Service = require("alamid").Service;

var BlogPostService = Service.define({

    init : function () {
        //nothing to do here
    },
    create : function(ids, model, callback) {

        //validate first
        model.validate(function(result) {

            if(result === false) {
                callback({
                    status : "fail",
                    message : "validation failed"
                });

                return;
            }

            //create new entry
            var newModel = memStorage.addModel("blogpost", model.toObject());

            callback({
                status : "success",
                data : newModel
            });
        });
    },
    read: function(ids, callback) {

        var model = memStorage.getModel(ids.blogpost, "blogpost");

        if(model === null) {
            callback({
                status : "error",
                message : "Model not found"
            });
            return;
        }

        callback({
            status : "success",
            data : model
        });
    },
    readCollection : function(ids, params, callback) {
        callback({ status : "error", message : "Not implemented" });
    },
    update : function(ids, model, callback) {
        callback({
            status : "success",
            data : memStorage.updateModel(ids.blogpost,"blogpost", model.toObject())
        });
    },
    delete : function(ids, callback) {
        callback({ status : "error", message : "Not implemented" });
    }
});

module.exports = BlogPostService;
```

## Folder Structure
All services have their own folder and are located under **/services/**
i.e. the server-service *ServiceA* has to be located at **/services/ServiceA/ServiceA.server.class.js** 