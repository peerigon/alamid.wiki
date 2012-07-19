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
#### create, update, delete, read
``` 
create(modelInstance, callback)
update(modelInstance, callback)
delete(modelInstance, callback)
read(modelInstance, callback)
```

#### readCollection
```
readCollection(modelClass, callback)
```

### Callback signature 
```
callback({ "status" : "success", "errorMessage" : "myError"), "data" : { "name" : "pumuckl" }})
```

- **status** : success/fail/error (optional)
- **errorMessage** : String (optional)
- **data** : Object (optional)

```javascript
function read(model, callback) {
   readModelFromDb(model.get("id"), function(status, dbModelData) {
       callback({ status : status, data : dbModelData });
   });
}
```

### ServiceA.server.class.js
```javascript
"use strict"; // run code in ES5 strict mode

var Class = require("nodeclass").Class;

var ServiceA = new Class({

    "init" : function () {
    },
    "create" : function(model, callback) {
        callback();
    },
    "read" : function(model, callback) {
        //example: read your data from database
        db.getDataByID("ServiceA", model.get("id"), function(dataFromDb) {
            callback({ "status" : "success", "data" : dataFromDb });
        });
    },
    "readCollection" : function(model, callback) {
        //example: read a full collection based on query-data
        db.getDataByQuery("ServiceA", model.get(), function(status, dataFromDb) {
            callback({ "status" : status, "data" : dataFromDb });
        });
    },
    "update" : function(model, callback) {
        //example: update your data from database
        db.updateData("ServiceA", model.get(), function(status) {
            callback({ "status" : status);
        });
    },
    "delete" : function(model, req, res, callback) {
        //example: delete your data from database
        db.deleteData("ServiceA", model.get("id"), function(status) {
            callback({ "status" : status);
        });
    }
});

module.exports = ServiceA;
```

## Folder Structure
All services have their own folder and are located under **/services/**
i.e. the server-service *ServiceA* has to be located at **/services/ServiceA/ServiceA.server.class.js** 