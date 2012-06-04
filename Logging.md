We integrated [Winston](https://github.com/flatiron/winston) on the server-side. 

```javascript
var logger = require("./logger"),
      log = logger.get("core"); //get core channel

log.info("My info message");
log.err("My error message");

var serverLog = logger.get("server");
    
serverLog.info("Yeeha");

```

You could require logger via **core/logger.js**.
There are four different channels to separate the logs:

- core
- build
- server

Simply tell the logger, which channel you want to use.

You can use the following log-levels:

```javascript
npmConfig.levels = {
  silly: 0,
  verbose: 1,
  info: 2,
  warn: 3,
  debug: 4,
  error: 5
};
```
