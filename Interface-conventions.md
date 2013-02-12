Here are some conventions to unify the *public interfaces* of alamid. This way we want to make alamid's behavior predictable and more logical to the user. The term "public interface" includes everything that is useable and visible to the developer. 

**If you want to contribute to alamid please adhere these conventions as much as possible.**

Please note also the [[Coding Rules]].

## Property naming
- Full camelcase (no setURL)

## Public and Private Properties
- Private props with one underscore
- Setters and getters for private props
- Use external helper functions where possible to make classes smaller
- Don't make private methods part of the class to avoid function name collisions

## Callbacks
- The first argument of a callback is reserved for an error
- If there was no error, it should be `null` (not undefined)

## Events
### Names
- All event names are in present tense ( ~~appended~~ `append`, ~~destroyed~~ `destroy`)
- Event names in camel case
- Events are fired *after* a particular state has been reached
- If you want to inform the user *before* something has happened the event should be prefixed with "before" like `beforeAppend`
- In case you're emitting a before-event think about to make it abort-able by calling `preventDefault()` on the event object

### Annotations
- Every emitted event should be annotated with [@event](http://code.google.com/p/jsdoc-toolkit/wiki/TagEvent)
- If the event object has non-standard properties they should be annotated with [@typedef](https://developers.google.com/closure/compiler/docs/js-for-compiler). See the [App.class](https://github.com/peerigon/alamid/blob/master/lib/client/App.class.js) for an example. This gives useful hints for developers in some IDEs (it's getting better)

## Errors
- There are no special error types for alamid. We utilize the JavaScript's default [error constructors](https://developer.mozilla.org/en-US/docs/JavaScript/Reference)
- Every error message should look like this: `(alamid) Cannot TASK: CAUSE`. *TASK* stands for the requested action, *CAUSE* for an explanation why something cannot be done.