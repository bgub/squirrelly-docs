---
id: migrating-to-v10
title: Migrating to v10
description: Breaking changes in Squirrelly v10 and how to update
---

Squirrelly v10 separates template data from engine configuration and aligns callback conventions between `render` and `renderFile`.

## Move `renderFile` options out of data

Before, `renderFile` read configuration from the data object. Now options are a separate argument.

```js
// Before
Sqrl.renderFile(file, { name: 'Ben', cache: true, autoEscape: false }, callback)

// After
Sqrl.renderFile(file, { name: 'Ben' }, { cache: true, autoEscape: false }, callback)
```

This applies to every option, including `autoEscape`, `async`, `cache`, `views`, `root`, `tags`, `plugins`, `storage`, and `useWith`. Fields left in `data` are still available to templates as ordinary values, but they no longer configure the engine. Nested `data.options` and `data.settings` don't either.

## Express

`app.engine('sqrl', Sqrl.renderFile)` still works. Express locals such as `cache` and `settings` no longer configure Squirrelly. To keep template caching or include lookup in `views`, use a wrapper:

```js
app.engine('sqrl', (filename, data, callback) => {
  Sqrl.renderFile(filename, data, {
    cache: app.enabled('view cache'),
    views: [].concat(app.get('views'))
  }, callback)
})
```

## Callbacks

`render` and `renderFile` accept the same forms:

```js
Sqrl.render(template, data, options, callback)
Sqrl.render(template, data, callback)
Sqrl.renderFile(file, data, options, callback)
Sqrl.renderFile(file, data, callback)
```

- Callbacks now work with synchronous templates; `async: true` is no longer required to use one.
- Callbacks are called exactly once. If your callback throws, the error propagates instead of the callback being called again.
- A callback doesn't enable `async`. Templates that use `await` still need `async: true`.

## Custom template functions

If you pass your own function to `render`, return the output instead of calling the callback yourself:

```js
// Before
const template = (data, config, cb) => {
  const out = 'Hi ' + data.name
  cb(null, out)
  return out
}

// After
const template = (data, config) => 'Hi ' + data.name
```

## TypeScript

`TemplateFunction` now returns `string | Promise<string>`. If you call compiled templates directly in TypeScript, narrow or `await` the result.

## `useWith`

A data field named `cb` no longer breaks rendering with `useWith: true`. Other internal names (like `tR` and `c`) can still collide with data, so prefer `it.field` over `useWith` for arbitrary data objects.
