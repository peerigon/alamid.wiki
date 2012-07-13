alamid has build-in session support based on connect. The sessions are cross-transport and it doesn't matter if requests are triggered via HTTP or Websockets.

### Configuration

You can enable/disable sessions via the config **useSession** attribute, but they are enabled on default.
To configure your sessions, you have to create **session.js** located at **YOUR_APP_DIR/session.js**

**Example: session.js**
```javascript
"use strict";

var connect = require("connect"),
    MemoryStore = connect.middleware.session.MemoryStore;

var sessionStore = new MemoryStore(),
    sessionKey = "alamid.sid",
    sessionSecret = "weLovePandas";

exports.store = sessionStore;
exports.key = sessionKey;
exports.secret = sessionSecret;
```

### Usage
The session-data will be appended to every **alamid-Request-obj** and can be accessed via ```req.getSession();```. All your changes of the session-object will be saved automatically. 

**Example: Service using sessions**
 
```javascript
"use strict";

var sessionService = {
    readCollection : function(model, req, res, callback) {

        var sess = req.getSession();

        if(sess.counter === undefined) {
            sess.counter = 0;
        }

        sess.counter++;
        callback({ "status": "success", data : { "sessionCount" : sess.counter }});
    }
};

module.exports = sessionService;
```

## Notes
In order to establish a valid session, there has to be an initial HTTP-request. If you are serving your static-files via alamid this is always the case. But if you are hosting your client elsewhere and only rely on the alamid-backend, you have to trigger a request to the server, before establishing a websocket-connection. 

If you are using session, you ***won't be able*** to use the **flashsocket** fallback of socket.io, because it doesn't support cookies. 
