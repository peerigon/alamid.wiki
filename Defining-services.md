## Service format
All services have to be classe compiled with nodeclass.
The class has to be exposed with ```module.exports = myServiceClass;```

### Naming ###
- Server: myService.server.class.js
- Client: myService.client.class.js

### Function-call signature 
#### create, update, delete, read
> ```update(modelInstance, req, res, callback)```

#### readCollection

```readCollection(modelClass, req, res, callback)```

### Callback signature 

```callback({ "status" : "success", "errorMessage" : "myError"), "data" : { "name" : "pumuckl" }})```

- **status** : success/fail/error (optional)
- **errorMessage** : String (optional)
- **data** : Object (optional)


### ServiceA.server.class.js
```javascript
"use strict"; // run code in ES5 strict mode

var Class = require("nodeclass").Class;

var ServiceA = new Class({

    "init" : function () {
    },
    "create" : function(model, req, res, callback) {
        callback();
    },
    "read" : function(model, req, res, callback) {
        //example: read your data from database
        db.getDataByID("ServiceA", model.get("id"), function(dataFromDb) {
            callback({ "status" : "success", "data" : dataFromDb });
        });
    },
    "readCollection" : function(model, req, res, callback) {
        //example: read a full collection based on query-data
        db.getDataByQuery("ServiceA", model.get(), function(status, dataFromDb) {
            callback({ "status" : status, "data" : dataFromDb });
        });
    },
    "update" : function(model, req, res, callback) {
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