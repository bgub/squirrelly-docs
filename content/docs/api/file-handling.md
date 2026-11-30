---
id: file-handling
title: File Handling
---

`renderFile` reads a template from disk, compiles it, and renders it with your data.

## Syntax

```js
Sqrl.renderFile(filename, data, options?, callback?)
Sqrl.renderFile(filename, data, callback)
```

| Argument   | Description                                                                 |
| ---------- | --------------------------------------------------------------------------- |
| `filename` | Absolute path to the template file                                          |
| `data`     | Values available to the template as `it`. Never used as configuration       |
| `options`  | Optional engine [configuration](./configuration), like `cache` or `views`   |
| `callback` | Optional `(err, output)` callback. Without one, `renderFile` returns a Promise |

```js
const Sqrl = require('squirrelly')

// Promise
const html = await Sqrl.renderFile('/app/views/home.sqrl', { name: 'Ben' }, { cache: true })

// Callback
Sqrl.renderFile('/app/views/home.sqrl', { name: 'Ben' }, (err, html) => {
  // ...
})
```

:::caution

Options belong in the `options` argument, not in `data`. Before v10, fields like `autoEscape` or `cache` inside `data` configured the engine. They are now ordinary template values. See [Migrating to v10](../get-started/migrating-to-v10).

:::

## Includes and layouts

Templates rendered with `renderFile` can use `@includeFile` and `@extendsFile`. Paths are resolved relative to the current file first, then in each directory in the `views` option.

```js
Sqrl.renderFile(filename, data, { views: ['/app/views', '/app/partials'] })
```

Included files inherit the engine options of the parent render. Data passed to an include never configures the engine.

## Express

Squirrelly works with Express out of the box:

```js
app.engine('sqrl', require('squirrelly').renderFile)
app.set('view engine', 'sqrl')
```

Express render locals (including `cache` and `settings`) are treated as template data only. To enable Squirrelly's template cache or set `views` for includes, register a small wrapper with trusted application settings:

```js
const Sqrl = require('squirrelly')

app.engine('sqrl', (filename, data, callback) => {
  Sqrl.renderFile(filename, data, {
    cache: app.enabled('view cache'),
    views: [].concat(app.get('views'))
  }, callback)
})
```

Don't spread request bodies or query parameters into the options object.

## Caching

With `cache: true`, compiled templates are stored in `Sqrl.templates` keyed by filename. Use the same options for a given file each time, and clear the cache with `Sqrl.templates.reset()` if you change compilation options at runtime.
