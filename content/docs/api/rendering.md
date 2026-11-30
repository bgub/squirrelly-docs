---
id: rendering
title: Rendering
---

Rendering a template compiles a template and then calls it with the data you pass to it.

## Syntax

```js
Sqrl.render(template, data, options?, callback?)
Sqrl.render(template, data, callback)
```

- `template`: a template string, or a function returned by `Sqrl.compile`
- `data`: values available to the template as `it`
- `options`: optional [configuration](./configuration)
- `callback`: optional `(err, output)` callback

## Example

```js
var myTemplate = "Hi, my name is {{it.name}}";
Sqrl.render(myTemplate, { name: "Johnny Appleseed" });

//Returns "Hi, my name is Johnny Appleseed"
```

## Return values and callbacks

| Call                           | Result                                        |
| ------------------------------ | --------------------------------------------- |
| `render` (default options)     | Returns a string; throws on error             |
| `render` with `async: true`    | Returns a Promise; rejects on error           |
| Any call with a callback       | Calls `callback(err, output)` exactly once    |

Callbacks work with both synchronous and asynchronous templates. Synchronous templates call back synchronously. A callback does not enable `async`. Use `async: true` if the template uses `await`.

```js
Sqrl.render("Hi {{it.name}}", { name: "Ben" }, (err, out) => {
  console.log(out) // "Hi Ben"
})

// asyncTemplate uses async helpers or filters
const out = await Sqrl.render(asyncTemplate, data, { async: true })
```

## Custom template functions

If you pass your own function as `template`, return the output (a string or a Promise). The rendering API delivers the callback for you.

```js
const template = (data, config) => "Hi " + data.name
Sqrl.render(template, { name: "Ben" }, callback)
```
