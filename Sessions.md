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
The session-data will be appended to every **alamid-Request-Object** and can be accessed via ```req.getSession();```. All your changes of the session-object will be saved automatically. 

Session are only available in middleware, because services have to be autonomically and can't rely on request specific data. If you want your services to handle things differently depending on session data, simply prepare your data via a middleware and your modified data will be available to the service. 

**Example: Middleware using sessions**
 
```javascript

function sessionDemoMiddleware(req, res, next) {

        var sess = req.getSession();

        if(sess.counter === undefined) {
            sess.counter = 0;
        }

        sess.counter++;
        res.end({ "status": "success", data : { "sessionCount" : sess.counter }});
    }
};

```

## Notes
In order to establish a valid session, there has to be an initial HTTP-request. If you are serving your static-files via alamid this is always the case. But if you are hosting your client elsewhere and only rely on the alamid-backend, you have to trigger a request to the server, before establishing a websocket-connection. 

If you are using session, you ***won't be able*** to use the **flashsocket** fallback of socket.io, because it doesn't support cookies. 
