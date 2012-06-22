You can define middleware for **services** and **validators**. 

## Middleware-Location
- where and how do they have to be defined? 
- filepath
- what should be exposed. 
- **TBD**

## Middleware-Format

### Basic Routes and middleware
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
```
### Wildcard-Methods
You can defined wildcard method with __*__ which means the given functions apply for ***create/read/updated/delete***.  

```javascript
        var mwDef =  {
            "read /blogPost/comments": blogPostCommentsG,
            "create update delete /blogPost": blogPostCPD,
            "* /blogPost" : blogPostAll
        };
```

### Wildcards-paths 
You can defined methods for the wildcard path. This way you could apply the **readGlobal** function for all ***read-Requests*** on all paths. Wildcards for paths can be set with __*__ __/*__ or simply __/__

```javascript
        var mwDef =  {
            "read /": readGlobal,
            "update /*" : updateGlobal,
            "* /" : makeAllStuffAwesome,
            "create update delete /blogPost": blogPostCPD
        };
```

### Middleware-order
If there are many middlewares for the same method and path, the methods will be executed in **reverse-order*** of definition. In the example below **blogPostUpdateAndRead** will be executed before **blogPostRead**. 
```javascript
        var mwDef =  {
            "read /blogPost": blogPostRead,
            "read update /blogPost" : blogPostUpdateAndRead
        };
```