Here are some conventions to unify the *public interfaces* of alamid. This way we want to make alamid's behavior predictable and more logical to the user. The term "public interface" includes everything that is useable and visible to the user. 

**If you want to contribute to alamid please adhere these conventions as much as possible.**

Please note also the [[Coding Rules]].

## Events
### Names
- All event names are in present tense (~~appended~~ `append`, ~~destroyed~~ `destroy`)
- Event names in camel case
- Events are fired *after* a particular state has been reached
- If you want to inform the user *before* something has happened the event should be prefixed with "before" like `beforeAppend`
- In case you're emitting a before-event think about to make it abort-able by calling `preventDefault()` on the event object

### Parameters
- Every event listener should be called with an event object
- The event object has *at least* the `target`-property and a `preventDefault()`-method. The `target` provides a reference to the emitting class. The `preventDefault()`-method cancels the current operation (if it's an `before`-event) and prevents calling of the remaining listeners.
- The event object should be annotated with the `@event` and `@typedef` [keyword](https://developers.google.com/closure/compiler/docs/js-for-compiler). See the [App.class](https://github.com/peerigon/alamid/blob/master/lib/client/App.class.js) for an example. This gives useful hints for developers in some IDEs (it's getting better)
- All listeners should share the same instance of the event object

## Errors
- There are no special error types for alamid. We utilize the JavaScript's default [error constructors](https://developer.mozilla.org/en-US/docs/JavaScript/Reference)
- Every error message should look like this: `(alamid) Cannot TASK: CAUSE`. *TASK* stands for the requested action, *CAUSE* for an explanation why something cannot be done.