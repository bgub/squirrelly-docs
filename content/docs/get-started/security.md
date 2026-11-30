---
id: security
title: Security
---

## Escaping

See the page on [HTML-Escaping](../syntax/auto-escaping) to learn how to guard against XSS attacks.

## Template data vs. options

Template data (the `data` argument) can safely contain untrusted values. Interpolations are HTML-escaped by default, and nothing in `data` configures the engine, so a request body can't turn off escaping or change caching.

Options are different. `autoEscape`, `plugins`, `tags`, `storage`, and the rest change how templates compile and run, so they must come from your application, never from user input. Don't spread request bodies or query parameters into the options argument.

HTML escaping protects HTML text and quoted attribute values. It doesn't make values safe inside `<script>`, `<style>`, unquoted attributes, or URLs like `href="javascript:..."`.

## Code Injection

:::caution

Since Squirrelly compiles to pure JavaScript, you should **never** run *untrusted* templates on your server, unless you use a good sandboxed environment. Plans are in the works to create safe user-defined templates, but for now, they are unsafe.

:::