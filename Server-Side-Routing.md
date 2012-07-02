There are two ways to use alamid, depending on your needs.

If your app is fairly tiny and you are not expecting too much traffic, you could use alamid to serve client-files and dynamic-server-requests. This way alamid acts as a static file server and all file within **/bundle/** will be available at the root-level - **localhost:9000/** will be mapped to **/bundle**. 

The other option is to use alamid to generate the client which will be located in the **/bundle**-folder and upload this folder to a static-file-server to serve it to your clients. This way you could disable static-file-serving on alamid and only dynamic-requests to the backend will be handled by alamid. This one is more efficient because there are faster file-server than node.js out there. 

**Dynamic Routes:**
- /services/
- /validators/ 

## Client-Bundle-Ingredients 
to be deployed on the static-file-server you like most. 
- bootstrap.js
- index.html
- pages/
  -  index.js 
  -  page1.js
  - page2.js
- statics/
  - img/
  - css/


### Deployment configuration
## Alamid serving everything 
This is the default and also used in development mode. 

**Alamid standalone configuration**
*** alamid will serve **/bundle** as static-file-server on path "/"***
```
/* -> /index.html 

## static routes
/pages/* -> /bundle/pages/*
/statics/* -> bundle/statics/*

## dynamic routes 
/services/* -> alamid-backend!
/validators/* -> alamid-backend!
```

## Alamid with Static-File-Server (Apache/nginx)

If you deploy the alamid-client you have to setup the routing on you static-file-server accordingly. IMPORTANT: We need to serve the ***/index.html*** - the main app-file - for every route to **/** and handle the requested page internally after the index.html loaded. 

These routes should be registered on the static-file-server. 

```
## Static-File-Server configuration

/* -> /index.html (the main page)

## Static routes
/pages/* -> /pages/*
/statics/* -> /statics/*
```

In development-mode, we don't want to use a static-file server and node does it all for us. 
In order to return the init-page on every request to **/** there is a dynamic helper registered for all routes on the backend. 
This handler will throw notices in production mode, but this way it would also be possible to combine static and node for dynamic pages if the static-file server does not allow forwarding. 