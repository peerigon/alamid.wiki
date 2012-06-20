## Service format
All services have to be classed compiled with nodeclass.
The class has to be exposed with ```module.exports = myServiceClass;```

**Naming**
- Server: myService.server.class.js
- Client: myService.client.class.js

### ServiceA.server.class.js
```javascript
"use strict"; // run code in ES5 strict mode

var Class = require("nodeclass").Class;

var ServiceA = new Class({

    "init" : function () {
        //nothing to do here
    },
    "create" : function(model, callback) {
        callback();
    },
    "read" : function(model, callback) {
        callback(200, model.getData());
    },
    "update" : function(model, callback) {
        callback();
    },
    "delete" : function(model, callback) {
        callback();
    }
});

module.exports = ServiceA;
```

## Folder Structure
All services have their own folder and are located under **/services/**

i.e. the server-service *ServiceA* has to be located at **/services/ServiceA/ServiceA.server.class.js** 