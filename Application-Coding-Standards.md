# Application Coding Standards

1. Call all actions that do `GET` to use `fetch` + name to make it more aligned to ES6
2. Event handling function names should be prefixed with `handle` and the invoking event names should be prefixed with `on`. For example,

```
// Parent ..
<Child onMasterClick={handleMasterClick} />

// child
<a onClick={onMasterClick} />
```