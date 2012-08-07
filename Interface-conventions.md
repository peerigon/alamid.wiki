Here are some conventions to unify the *public interfaces* of alamid. This way we want to make alamid's behavior predictable and more logical to the user. The term "public interface" includes everything that is useable and visible to the user. 

**If you want to contribute to alamid please adhere these conventions as much as possible.**

Please note also the [[Coding Rules]].

## Events
### Names
- All event names are in present tense (~~appended~~ `append`, ~~destroyed~~ `destroy`)
- Event names in fully camel case
- Events are fired *after* a particular state has been reached
- If you want to inform the user *before* something has happened the event should be prefixed with "before" like `beforeAppend`

### Parameters
- If you want to provide some information about the event, you should pass an event-object. This event-object should be annotated with the `@typedef` [keyword](https://developers.google.com/closure/compiler/docs/js-for-compiler)
- All listeners should share the same instance of the event object
- If the user should have the ability to abort the operation, the event-object should provide a method called `preventDefault()`. If the method is called, the current operation is aborted (but all remaining listeners are still called). In this case the event name should begin with `before` since it's *before* something happens.

A possible implementation:

```javascript
var cancelled = false,
    /** @typedef {{preventDefault: Function}} */
    MyEvent = {
        preventDefault: function () {
            cancelled = true;
        }
    };

this.Super.emit("myEvent", MyEvent);
if (cancelled) {
    return;
}
```

## Errors
- There are no special error types for alamid. We utilize the JavaScript's default [error constructors](https://developer.mozilla.org/en-US/docs/JavaScript/Reference)
- Every error message should look like this: `(alamid) Cannot task: Cause`. *Task* stands for the requested action, *Cause* for an explanation why something cannot be done.