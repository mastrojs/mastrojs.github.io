---
title: "Components and HTML"
---

- [HTML](#html)
- [Components](#components)
- [HTML Streaming](#html-streaming)
- [Reading files](#reading-files)

## HTML

To construct HTML, Mastro exports the [`html`](https://npmx.dev/package-docs/@mastrojs/mastro#variable-html) tagged [template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals), which makes sure things are properly escaped (unless [`unsafeInnerHtml`](https://npmx.dev/package-docs/@mastrojs/mastro#variable-unsafeInnerHtml) is used).

For syntax-highlighting, be sure to configure your editor accordingly. For example for VS Code, we recommend the [FAST Tagged Template Literals extension](https://marketplace.visualstudio.com/items?itemName=ms-fast.fast-tagged-templates). In Zed, this works out of the box.

Using template literals means that you have complete control over your HTML. You're free to [write HTML instead of XHTML](https://jakearchibald.com/2023/against-self-closing-tags-in-html/). And while it says `html` on the tin, you can also use this to construct `SVG` or `XML` strings. Either way, just make sure you run it through a [validator](https://validator.w3.org/).

```ts
import { html, renderToString } from "@mastrojs/mastro";

const myName = "World";
const btnClass = "btn";

const str = await renderToString(
  html`
    <h1>Hello ${myName}</h1>
    <a href="/" class=${btnClass}>Home</a>
  `
);
```

Unlike JSX or Astro templates, you don't need to set up a build step. You can easily use the plain HTML string wherever you want (e.g. in a one-off script, or for sending HTML emails via an API).

However, usually you will directly construct a [standard Response object](https://developer.mozilla.org/en-US/docs/Web/API/Response) using `htmlToResponse`:

```ts title=routes/index.server.ts
import { html, htmlToResponse } from "@mastrojs/mastro";
import { Layout } from "../components/Layout.ts";

export const GET = (req: Request) =>
  htmlToResponse(
    Layout({
      title: "Hello world",
      children: html`<p>Welcome!</p>`,
    })
  );
```

`Layout` is a component, which may be implemented as follows.


## Components

A Mastro server-side component is just a normal JavaScript function. By convention, the function name is usually capitalized, takes a `props` object, and returns something of type [`Html`](https://npmx.dev/package-docs/@mastrojs/mastro#typeAlias-Html). There's really no magic going on here.

For various ways to structure your CSS, see [component-scoped CSS with Mastro](/blog/2026-05-26-component-scoped-css-without-build-step/).

Let's look at how the `Layout` component from above might be defined. Notice that it is in turn calling a component called `Header`.

```ts title=components/Layout.ts
import { html, type Html } from "@mastrojs/mastro";
import { Header } from "./Header.ts";

interface Props {
  title: string;
  children: Html;
}

export const Layout = (props: Props) =>
  html`
    <!DOCTYPE html>
    <html lang="en">
      <head>
        <title>${props.title}</title>
      </head>
      <body>
        ${Header()}
        <h1>${props.title}</h1>
        ${props.children}
      </body>
    </html>
  `;
```


## HTML Streaming

[Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) and [AsyncIterables](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_async_iterator_and_async_iterable_protocols) can be passed directly into HTML templates without needing to be awaited.

For static site generation, this doesn't matter (in fact, awaiting will likely result in a slightly faster generation step).
But when running a server, you should pass in async values without awaiting them. [`htmlToResponse`](https://npmx.dev/package-docs/@mastrojs/mastro#variable-htmlToResponse) will then create a `Response` that sends the chunks over the wire as soon as they're available.

This can dramatically speed up [time to first byte](https://developer.mozilla.org/en-US/docs/Glossary/Time_to_first_byte): a user can start reading the top of your page, while the last row hasn't even left the database yet. In HTTP/1.1, this was known as [chunked transfer encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Transfer-Encoding), but in HTTP/2 and HTTP/3 it's built in at the lower levels of the protocol.

To not break streaming, make sure you:

- place `Promise`s directly in the template instead of awaiting them, and
- use `AsyncIterable`s instead of arrays.

```ts title=routes/index.server.ts
import { html, htmlToResponse, mapIterable } from "@mastrojs/mastro";
import { Layout } from "../components/Layout.ts";
import * as db from "../database.ts";

export const GET = (req: Request) => {
  // no await here to not break streaming
  const titlePromise = db.loadTitle();
  const rows = db.loadWidgets();

  return htmlToResponse(
    Layout({
      title: "My widgets",
      children: html`
        <h1>${titlePromise}</h1>
        <ul>
          ${mapIterable(rows, (row) =>
            html`<li>${row.title}</li>`
          )}
        </ul>
      `,
    })
  );
}
```

We use Mastro's `mapIterable` function, because while standard [Iterator helpers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/map) are specced and implemented, [async iterator helpers](https://github.com/tc39/proposal-async-iterator-helpers) are still a work in progress. See this [working example](https://github.com/mastrojs/mastro/tree/main/examples/postgresql)

To stream HTML out-of-order, see [Declarative Partial Updates](https://developer.chrome.com/docs/web-platform/declarative-partial-updates).

To stream JSON, see [HTTP Streaming in the guide](/guide/caching-service-workers-streaming/#http-streaming).


## Reading files

To abstract over the different environments Mastro runs in – the [Mastro VS Code extension](/guide/setup/) and Node.js – the `@mastrojs/mastro` package also exports a few functions to read out files from your project folder: [`readDir`](https://npmx.dev/package-docs/@mastrojs/mastro#variable-readDir), [`findFiles`](https://npmx.dev/package-docs/@mastrojs/mastro#variable-findFiles) (uses `fs.glob`), [`readTextFile`](https://npmx.dev/package-docs/@mastrojs/mastro#variable-readTextFile), and [`readFile`](https://npmx.dev/package-docs/@mastrojs/mastro#variable-readFile).
