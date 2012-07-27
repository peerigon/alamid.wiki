Validators are part of the schema and you can defined different schemas for shared/client/server. 

```javascript
"use strict";
//shared schema 
var OctocatSchema = {
    name: {
        type: String,
        required: true,
        validate: function (name, callback) {
            if(name === null) {
                callback(false);
                return;
            }
            callback(true);
        }
    },
    age : {
        "type" : Number,
        "required" : false,
        "default" : 5,
        "validate" : function(age) {
            if(age >= 100) {
                return false;
            }
            return true;
        }
    },
    location : String
};

module.exports = OctocatSchema;
```

## Validator-Features
### Sync & Async 

```javascript
//sync 
validate: function(name) {
    if(name === null) {
        return false;
    }
    return true;
}

//async
validate: function (name, callback) {
    if(name === null) {
        callback(false);
        return;
     }
     callback(true);
}
```

Validators can be sync and async. If you pass true, the validator passes. 

### Custom error-codes
```javascript
//would be handled as false and "nameMissing" would be passed. 
validate: function (name, callback) {
    if(name === null) {
        callback("nameMissing");
        return;
     }
     callback(true);
}
```

In order to create your own error messages you can return whatever you want to be handled as validation-fail and it will be passed to the validation callback to handle it. 

### Default validators 
```javascript
var PandaSchema = {
    name: {
        type: String,
        required: true
    },
    mood : { type : String, enum: ["happy", "hungry", "crazy"] },
    pooCount : { type : Number, min: 10, max : 100 }
};

//gets merged with PandaSchema
var PandaClientSchema = {
    pooCount : { type : Number, min: 50, max : 100 }
};

//gets merged with PandaSchema
var PandaServerSchema = {
    //who wants a hungry panda on the server?! 
    mood : { type : String, enum : ["happy","crazy"] } 
};
```

alamid supports the following default-validators (like mongoose) 

- required : check if field is not empty
- enum : check if value is part of given array
- min : check if NUMBER is greater than MIN
- max : check if NUMBER is lower than MAX 

### Validator-Handling/Usage 

```javascript
var panda = new Panda(3); 
panda.set("name", "peeri");
panda.set("mood", "happy");
panda.set("pooCount", 12);

panda.validate(function(result) {
    
    if(result.result === true) {
        console.log("easy panda");
    }
    else {
        alert("What's wrong?");
        console.log(result); 

        //result has a section for each schema that has be validated
        console.log("shared result", result.shared.result, result.shared.fields); 
        console.log("local result", result.local.result, result.local.fields);
        
        //client only! 
        console.log("remote result", result.remote.shared.result, result.remote.shared.fields);
    }
});

```
### Validation Flow

Anytime a validation fails, the validation callback will be called and all further validators won't be run. 

#### Server
1. Validate with Shared-Schema 
2. Validate with Server-Schema 

#### Client
1. Validate with Shared-Schema 
2. Validate with Client-Schema 
3. Validate Remotely 
   3.1 Validate with Shared-Schema on Server
   3.2 Validate with Server-Schema on Server 

The last remote validation (server-schema on server) will only validate the fields that are part of the shared schema AND the server-schema, because it would fail otherwise if server-only fields are missing.  

If you call ```model.validate(false, callback)``` in order to disable the remote-validation and only validate locally. 

 




