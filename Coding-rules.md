## Read first
* [JavaScript Best Practices](http://dev.opera.com/articles/view/javascript-best-practices/)
* [Common JavaScript Pitfalls](http://bonsaiden.github.com/JavaScript-Garden/)

## General
All JavaScript-Code has to pass [JS Hint](http://jshint.com/) without warnings. There are plugins available for many common IDEs. If there is only a [JS Lint](http://jslint.com/) plugin, you can use this. If your code passes JS Lint, it will pass JS Hint as well.

This guide is adjusted to the [Google JavaScript Styleguide](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml) which suits well to the [Google Closure Compiler](https://developers.google.com/closure/compiler/). Use the style guide as reference if this document doesn't explain your question.

## Example

```javascript
"use strict";

/** @typedef {{preventDefault: Function}} */
var MyEvent;

/**
 * Description for ExampleClass
 *
 * @class ExampleClass
 * @extends SomeOtherClass
 */
var ExampleClass = new Class({

    /**
     * @event
     * @name ExampleClass#myEvent
     * @param {MyEvent} myEvent
     */

    /**
     * @param {!Array<String>} param1 description for param1
     * @param {!Object<String, Number>} param2 description for param2
     * @param {Number=3} param3 description for param3
     * @constructor
     */
    init: function (param1, param2, param3) {

    },

    /**
     * @private
     * @type {!Boolean}
     */
    __someVar: true,

    /**
     * Description for someFunction
     * 
     * @protected
     * @throws {TypeError} when someVar is true
     * @return {Array} an array with some values
     */
    _someFunction: function () {
         var i,
            someText = "hello",
            someArray = [],
            someObj = {
                keyA: "a",
                keyB: "b"
            },
            key;

        if (this.__someVar) {
            throw new TypeError("Eeeeh someVare ise true");
        }

        fs
            .readFile("bla.txt", function onFileRead(err) {
                if (err) {
                    throw err;
                }
                console.log("The file has been read");
            })
            .unlink("bla.txt");

        for (i = 0; i < someArray.length; i++) {
            // do something
        }
        
        for (key in someObj) {
            if (someObj.hasOwnProperty(key)) {
                // do something
            }
        }

        return someArray;
    }
});
```

## Strict mode
* We use [**Strict Mode**](https://developer.mozilla.org/en/JavaScript/Strict_mode). Just set `"use strict";` at the first line of your template for JavaScript-Files

## Modules
* We use a node.js-like module system (also in the browser)
* Modules should not be longer than 500 lines

## Naming
* Use proper and readable names
* All names are fully camel case, don't use underscores
* This also applies to **abbreviations** like url, id, e.g. `setUrl()`, `getId()`
* Properties, variables and module names start with a lowercase letter
* Class names with an uppercase letter
* This also applies to file names
* No abbreviations (except really common abbreviations like config, sys, func, err, cb, etc.)
* Try to be short **and** expressive. Names should not exceed 30 characters

## Comments
* We use annotations according to the [Google Closure Compiler](https://developers.google.com/closure/compiler/docs/js-for-compiler)
* At least we comment all parameters and returns with their types, so that we have good support by our IDEs
* Every public property has to be commented providing a name and type
* We also define the type of all member variables of a class
* If a class or a function has optional parameters, there must be a comment that explains how to use it

```javascript
    /**
     * Description for TestClass
     *
     * @class TestClass
     * @extends OtherClass
     */
     function TestClass() { ... }
```

```javascript
    /**
     * Description for someFunction
     *
     * @param {MyClass|String} param1 param1 can be typeof MyClass or string
     * @param {!Object<String, Number>} param2 param2 must be an object with numbers and cannot be null
     * @param {Number=2} param3 param3 will be 2 by default
     * @throws {Error} When something goes wrong
     * @return {Boolean}
     */
     function someFunction () { ... }
```

You can also declare more complex types like this:

```javascript
    /** @typedef {{myArray: Array, myFunction: Function, someNumber: Number}} */
     var mySpecialType; // should be an object with the keys myArray, myFunction, someNumber
```

Events that a class may fire are annotated like [this](http://code.google.com/p/jsdoc-toolkit/wiki/TagEvent):

```javascript
     function MyClass() {
          
        /**
         * @event
         * @name MyClass#myEvent
         * @param {Boolean} someBooleanVar
         * @param {Array} someArr
         */
         
         ...
     }
```

## Whitespaces
* We do not use tabs. Please configure your IDE to expand tabs to spaces
* Indention is 4 spaces
* We put a space between keywords and parenthesis, but no spaces between parenthesis and their contents
* We also put a space before and right after every operator and single equal sign
* There is always a space after the `function` keyword
* We omit a space before a comma, but put a space after a comma

```javascript
    // some examples
    if (someVar === test)
    for (i = 0; i < arr.length; i++)
    catch (err)
    var someVar = "bla";
    var array = [1, 2, 3];
    someFunction(someVar, array);
```

* No trailing white spaces or extra lines at the end of file
* Literal expressions of arrays and objects are structured with line breaks
* Simple arrays can be one-liners

```javascript
    // structuring objects
    var obj = {
        someValue: 1,
        someOtherValue: 2
    };
    
    // structuring complex arrays
    var arr = [
        "This is a longer string that doesn't fit well in one line",
        "This is also a very long string"
    ];
    
    // structuring simple arrays
    var arr = [1, 2, 3];
```

## Variables
* All declarations are preceded by one single `var` keyword, separated by commas

```javascript
var a,
    b,
    c,
    d;
```

* All variables are declared at the beginning of the scope
* After this block of declarations we put a new line
* Especially don't do [conditional declarations](http://kangax.github.com/nfe/#function-statements) (within an `if`-expression)

## Functions
* Functions are declared right **after** variables at the beginning of a file or function
* Inlining asynchronous functions is ok if your callbacks are not nested more than 2 times
* Function declarations (especially inlined functions) need a name (for a better stack trace)
* Function expressions don't need a name since in most environments the key is printed as function name
* We don't use function expressions in combination with the `var` keyword

```javascript
    function thisIsAFunctionDeclaration() { ... }

    var myObj = {
         thisIsAFunctionExpression: function () { ... }
    };

    var dontDoThis = function () { ... };
```

* If a function doesn't fit on your screen, divide it in smaller functions with nice and descriptive names
* After every function we place a new line
* Setters should always return the instance, so you can chain calls
* Call chains are separated by line breaks

```javascript
    someClass                   // line break
        .firstCall()            // line break
        .secondCall()           // line break
        .thirdCall();           // line break
```

## If-Else
* We don't write complicated conditional statements within the `if`-parenthesis
* In case we have to, we write an own function for it that describes the condition by its name

```javascript
    function isACar(car) {
        // do some complicated things to test for a car
    }

    if (isACar(car)) {
        // some stuff
    }
```

* We use the strict equality operators (`===` and `!==`) unless we know what we're doing
* Thus we always write `if`-expressions with an equality operator unless we know what we're doing
* Avoid unnecessary negations

```javascript
    // Baaaaaaaad
    if (something !== true) {
        // somethingOther
    } else {
        // something
    }

    // Gooooood
    if (something === true) {
        // something
    } else {
        // somethingOther
    }
```

* Avoid unnecessary if-else-nesting

```javascript
    // Baaaaaad
    if (param1 === undefined) {
        throw new TypeError("You have to pass param1");
    } else {
        // do something
    }

    // Gooooood
    if (param1 === undefined) {
        throw new TypeError("You have to pass param1");
    }
    // do something
```

* You may use the ternary operator in simple cases, written like this

```javascript
    var someVar = someBooleanValue === true ? 1 : 100;
```

## Loops
* According to the coding rules the `i`-variable has to be declared at the beginning of the current scope

```javascript
    var i;
    
    for (i = 0; i < array.length; i++) {
        // do something
    }
```

* For-in-loops are wrapped with the `hasOwnProperty`-condition unless you really want to iterate through the whole prototype chain

```javascript
    var key;
    
    for (key in obj) {
        if (obj.hasOwnProperty(key) {
            // do something
        }
    }
```

- Utilize [underscore](http://documentcloud.github.com/underscore/) for loops where applicable 

## Errors
- Throwing errors is reserved for situations where the execution can't be continued. Don't use errors for non-error situations that can easily be solved.

## Furthermore
* We **never** omit curly braces in block statements (function, if-else, loops)
* Every expression has to be finished by a semicolon. Although it is generally not necessary in JavaScript, this might be the source of some [horrible bugs](http://robertnyman.com/2008/10/16/beware-of-javascript-semicolon-insertion/). Don't listen to [Isaac](http://blog.izs.me/post/2353458699/an-open-letter-to-javascript-leaders-regarding).
* We don't create native objects (like `Boolean`, `String`, `Number`, `Array`, `Object`) via the new operator. It's always better to do this via literal expressions because it would break the `typeof` operator
* Objects are created without quotes. If the syntax is invalid, you may add double quotes.
* Strings are enclosed by double qoutes (""), except the string contains double quotes itself. Than you may use single quotes.

## Memory Leaking Caveats
* Every Class, that is intended to have several instances, should implement the `Disposable`-[Interface](http://msdn.microsoft.com/en-us/library/fs2xkftw.aspx)
* In this `dispose()`-Method, all properties are `null`ed **and** all possible added event listeners are removed **(this is important!)**
* Handle event listeners with great care, because they're the chief cause of memory leaks
* At the end of a `function`, you should reflect if you have to clean up
* Especially within functions that add event listeners, you should `null` all variables, that are not used anymore after execution. This minifies the memory impact of closures
* Couple JavaScript-Objects and DOM-Elements as loose as possible. This means, you should **never** store a reference to a JavaScript-Object in a DOM-Element. If you do, both objects will never be cleaned up in [some browsers](https://developer.mozilla.org/en/Using_XPCOM_in_JavaScript_without_leaking).
* Please also note that DOM-Elements in the upper scope of a callback [won't be cleaned up](http://www.ibm.com/developerworks/web/library/wa-memleak/) as well
* In many cases, you are forced to store a DOM-element within a JavaSript-Object because of performance reasons. Thus every JavaScript-Object, that stores a DOM-reference, is obligated to implement the `Disposable`-[Interface](http://msdn.microsoft.com/en-us/library/fs2xkftw.aspx)
* After all, don't forget to call the `dispose()`-Method, if you don't need an object anymore

## node.js-Environment
* `require` s are done at the beginning of a file (right there where you declare your variables)

## Browser-Environment
* Don't change style values in JavaScript. For every style there has to be an own CSS-class. This improves the separation between logic and design
* Keep DOM-manipulation to a minimum. Instead of adding a container element to the DOM first and then adding step by step further elements, create a container element without adding it to the DOM. After all the necessary manipulation has been done, add it to the DOM. Thus the browser's style evaluation process will be done only once.

## Performance
Here are some interesting articles about JavaScript-performance

* [TraceMonkey Overview](http://hacks.mozilla.org/2009/07/tracemonkey-overview/)
* [Performance myth: Caching length](http://jsperf.com/for-loop-with-cached-length)
* [Performance test: Caching scope vars](http://jsperf.com/caching-scope-vars/3)
* [IBM about avoiding memory leaks in the DOM](http://www.ibm.com/developerworks/web/library/wa-memleak/)
* [Microsoft about memory leaks (anti-)patterns](http://msdn.microsoft.com/en-us/library/bb250448%28v=vs.85%29.aspx)
* [Mozilla about problems with garbage cleaning in Firefox](https://developer.mozilla.org/en/Using_XPCOM_in_JavaScript_without_leaking)
* [Detecting memory leaks in node.js](https://github.com/felixge/node-memory-leak-tutorial)