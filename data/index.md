---
title: "No dependencies. No build step.\nJust HTML, CSS and JavaScript."
metaTitle: 'Mastro: No dependencies. No build step. Just HTML, CSS and JavaScript.'
description: "A simple web framework and static site generator for people who care about their users and web standards."
layout: hero
---

<div class="herolist">

Mastro is a **server framework** and **static site generator** for people who care about their users and web standards.
Build fast [server-rendered](#fast-server-rendered-html) websites, ship JavaScript for [islands only](#interactive-user-interfaces).

Implemented in just **~900 lines of TypeScript**, Mastro is a vanishingly thin layer: your server code runs directly on Node.js, your unobfuscated client code directly on the high-performance rendering engine that is a modern browser.

<a class="button" data-goatcounter-click="home.start" href="/docs/getting-started/">Get started</a>
<a class="button -secondary" href="/docs/">Docs</a>
<a class="button -minimal" data-goatcounter-click="home.github" href="https://github.com/mastrojs/mastro/">☆ GitHub</a>

<div class="tip text-center mt-3 mb-3">

## As seen on the Internet!

<div class="flex-center">

  <a href="https://thenewstack.io/minimalist-mastro-framework-offers-modern-take-on-mpas/"><img alt="The New Stack" loading="lazy" src="/assets/home/thenewstack.svg" width="400" height="48"></a>

  <a href="https://typescript.fm/bonus54"><img alt="TypeScript.fm" loading="lazy" srcset="/assets/home/typescriptfm@2x.webp 2x, /assets/home/typescriptfm.webp" width="150" height="150"></a>

  <a href="https://thathtml.blog/2024/12/new-custom-element-superclass-on-the-block/"><img alt="That HTML blog" loading="lazy" src="/assets/home/thathtmlblog.svg" width="400" height="91"></a>

</div>

<div class="flex-center">

<blockquote>
Mastro's source code is extremely readable.<br>
– <a href="https://typescript.fm/bonus54">Erik Onarheim</a>
</blockquote>

<blockquote>
A library worth checking out!<br>
– <a href="https://thathtml.blog/2024/12/new-custom-element-superclass-on-the-block/">Jared White</a>
</blockquote>

</div>
</div>


## Simple to start, powerful when you need it

- **No bloat**: implemented in just [~900 lines](https://github.com/mastrojs/mastro/tree/main/libs/mastro/src#readme) of TypeScript, Mastro is [fast](#fast-for-everyone).
- **No build step** (until you [add one](/guide/bundling-assets/)): your code ships exactly how you wrote it.
- **No JavaScript** (until you [ship some](/guide/interactivity-with-javascript-in-the-browser/)): create fast content-driven [MPA](/guide/client-side-vs-server-side-javascript-static-vs-ondemand-spa-vs-mpa/) websites.
- **No dependencies**: use web standards instead of keeping up with the frontend treadmill.
- **No VC-money**: no eventual enshittification – selling is none of our business.
- **No lock-in**: swap out Mastro or fork it – it's open source and only [~900 lines](https://github.com/mastrojs/mastro/tree/main/libs/mastro/src#readme).

<a class="button" href="/docs/getting-started/">Get started</a>

</div>



<div class="home-example">
<div>

## Fast server-rendered HTML

Whether you do [static site generation](/guide/client-side-vs-server-side-javascript-static-vs-ondemand-spa-vs-mpa/) or use Mastro as a [full-stack framework](/guide/forms-and-rest-apis/#a-mock-database), your [route handlers](/docs/routing/#route-handlers) are always plain functions returning a web standard `Response`. You can compose the [built-in HTML helpers](/docs/html-components/), or use a different templating language.

You control precisely what code stays on the server, and what gets shipped to the browser. To keep your website fast, the default is the server.

</div>
<div>
<section class="tab-group -code">
<header>
  <label><input type="radio" name="htmlcode" class="tab1" checked>routes/index.server.ts</label>
  <label><input type="radio" name="htmlcode" class="tab2">components/Layout.ts</label>
</header>

<div tabindex=0 id="content1">

```ts
import { readMarkdownFiles } from "@mastrojs/markdown";
import { html, htmlToResponse } from "@mastrojs/mastro";
import { Layout } from "../components/Layout.ts";

export const GET = async () => {
  const posts = await readMarkdownFiles("posts/*.md");
  return htmlToResponse(
    Layout({
      title: "My blog",
      children: posts.map((post) => html`
        <p>${post.meta.title}</p>
      `)
    })
  );
};
```
</div>
<div tabindex=0 id="content2">

```ts
import { html, type Html } from "@mastrojs/mastro";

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
        <h1>${props.title}</h1>
        ${props.children}
      </body>
    </html>
  `;
```

</div>
</section>
</div>
</div>

<div class="home-example">
<div>

## Interactive user interfaces


To add [client-side](/guide/client-side-vs-server-side-javascript-static-vs-ondemand-spa-vs-mpa/) interactivity as a progressive enhancement, use either plain JavaScript or [add a library](/docs/install-npm-packages-with-no-build-step/#on-the-client). Popular examples include [HTMX](https://htmx.org/), [Alpine](https://alpinejs.dev/), [Datastar](https://data-star.dev/), [Unpoly](https://unpoly.com/), [ArrowJS](https://arrow-js.com/), or [Reactive Mastro](/reactive/). Even [Preact](https://preactjs.com/guide/v11/getting-started/#no-build-tools-route) and [Vue.js](https://vuejs.org/guide/quick-start.html#using-vue-from-cdn) work without a complex build tool like Vite.

Reactive Mastro lets you share templates and logic between the server and [client islands](/reactive/usage/#client-side-rendering-islands). It allows you to initialize state directly from your server-generated HTML – no duplicating the data as JSON.

<a class="button" href="/reactive/">Reactive Mastro</a>

</div>
<div>

```ts title=routes/index.server.ts
import { html, htmlToResponse } from "@mastrojs/mastro";
import { Layout } from "../components/Layout.ts";

export const GET = () =>
  htmlToResponse(
    Layout(html`
      <script type="module" src="/my-counter.client.js"></script>
      <my-counter>
        Count is <span data-bind="count">0</span>
        <button data-onclick="inc">Click me</button>
      </my-counter>
    `)
  );
```

```ts title=routes/my-counter.client.ts
import { ReactiveElement, signal } from "@mastrojs/reactive";

customElements.define("my-counter", class extends ReactiveElement {
  count = signal(parseInt(this.querySelector("span").textContent));
  inc () {
    this.count.set(c => c + 1);
  }
});
```

</div>
</div>

<div class="home-example">
<div>

## Everything is a route

Regardless of whether you use the default [file-based router](/docs/routing/), or the Express-like [programmatic router](/docs/routing/#programmatic-router), a route is just a web standard [Request/Response handler](/blog/2026-01-29-everything-is-a-route-one-interface-for-servers-static-sites-and-assets/).

In Unix, everything is a file. In Mastro, everything is a route.
It's such a great interface that Mastro decided to go all-in on it. Use it to:

- return HTML or [component-scoped CSS](/blog/2026-05-26-component-scoped-css-without-build-step/),
- process an HTML form and do a redirect,
- build a [JSON REST API](/guide/forms-and-rest-apis/#client-side-fetching-a-rest-api) (optionally with [tRPC-like type-safety](https://github.com/mastrojs/mastro/tree/main/libs/api)),
- [transform images](/guide/bundling-assets/#transforming-images),
- etc.

Even Mastro's [middleware](/docs/middleware/) is using the same fetch handler API.

<a class="button -secondary" href="https://github.com/mastrojs/mastro/tree/main/examples/">Mastro example projects</a>
<a class="button -minimal" href="https://github.com/mastrojs/mastrojs.github.io">Source of this website</a>


</div>
<div>

```ts title=routes/subscribe.server.ts
import { html, htmlToResponse } from "@mastrojs/mastro";
import { Layout } from "../components/Layout.ts";

export const GET = () =>
  htmlToResponse(
    Layout(html`
      <form action="." method="POST">
        <label>
          E-Mail
          <input type="email" name="email">
        </label>
        <button>Subscribe</button>
      </form>
    `)
  );

export const POST = async (req: Request) => {
  const data = await req.formData();
  await db.subscriptions.insert({ email: data.get("email") });
  return Response.redirect(new URL("/thanks", req.url), 303);
};
```

```ts title=routes/api.server.ts
import { jsonResponse } from "@mastrojs/mastro";

export const POST = async (req: Request) => {
  const data = await req.json();
  const comment = await db.comments.insert(data);
  return jsonResponse(comment);
};
```

</div>
</div>


## Easy for beginners

<div class="col-2">
<div>

Put your first website live without installing anything on your computer: The popular VS Code editor also runs in the browser.

<a class="button" data-goatcounter-click="home.try" data-goatcounter-title="beginners" href="https://vscode.dev/github/mastrojs/template-basic">Launch Mastro in your browser</a>

</div>
<div>

Start with learning HTML and CSS. Then build a static blog and a to-do list app with JavaScript. Finally, serve a REST API.

<a class="button -secondary" href="/guide/">Follow the guide</a>
</div>
</div>


## Powerful for experienced developers

> I've seen things you wouldn't believe. Megabytes of JavaScript on fire in the browser. I watched towers of complex abstractions collapse upon themselves. All those websites will be lost in time, like tears in rain. Time to let them die.

To adopt Mastro incrementally, start using its [html templates](/docs/html-components/) in your existing codebase before switching, or [migrate route by route](/blog/2025-11-06-migration-from-express/).


<a class="button" href="/docs/getting-started/">Install Mastro</a>
<a class="button -secondary" href="/docs/">Docs</a>
<a class="button -minimal" data-goatcounter-click="home.github" href="https://github.com/mastrojs/mastro/">☆ Mastro on GitHub</a>


## Fast for everyone

<div class="col-2">

<div class="pagespeed">

**Great UX**: websites built with Mastro are fast – even on [low-end devices on 3G](/guide/client-side-vs-server-side-javascript-static-vs-ondemand-spa-vs-mpa/).

<a href="https://pagespeed.web.dev/">

- ![100%](/assets/home/circle.svg) Performance
- ![100%](/assets/home/circle.svg) Accessibility
- ![100%](/assets/home/circle.svg) SEO

</a>
</div>
<div>

**Great DX**: dev server starts instantly, and SSG is fast – e.g. for [500 markdown files](https://github.com/mb21/bench-framework-markdown/commit/87e5713b01d298394f866ec3cb86da46db910ada):

|          |       |         |
|:---------|------:|:--------|
| Mastro   |  0.5s | &nbsp;🏁 |
| 11ty     |  0.7s |         |
| Astro    |  2.2s |         |
| Next.js  | 16.3s |         |

</div>
</div>




## A foundation to build upon

The minimal Mastro [core package](https://npmx.dev/package/@mastrojs/mastro) doesn’t come "batteries included", but it's built to be extended.

<div class="col-2">
<div>

### Extensions / plugins

- Tiny libs in the `@mastrojs` namespace:
  - [markdown](https://github.com/mastrojs/mastro/tree/main/libs/markdown) to HTML
  - [images](https://github.com/mastrojs/mastro/tree/main/libs/images) – resize/compress/etc.
  - [og-image](https://github.com/mastrojs/mastro/tree/main/libs/og-image) – generate images from text
  - [feed](https://github.com/mastrojs/mastro/tree/main/libs/feed) – generate RSS/Atom feeds
  - [atproto](https://github.com/mastrojs/mastro/tree/main/libs/atproto) – add support for [Standard.site](/blog/2026-06-05-how-to-add-standard-site-support-to-your-website/)
  - [api](https://github.com/mastrojs/mastro/tree/main/libs/api) – type-safe REST APIs and clients
  - [result](https://github.com/mastrojs/mastro/tree/main/libs/result) – a minimal `Result` type
- [Install](/docs/install-npm-packages-with-no-build-step/) 3rd-party packages like:
  - [Kysely](https://www.kysely.dev/) – type-safe SQL query builder
  - [Sveltia CMS](https://github.com/mastrojs/template-sveltia-cms) – git-based CMS

</div>
<div>

### Escape the frontend treadmill

Most JavaScript frameworks and complex build systems were designed to solve problems that no longer exist.

<a class="button" href="/docs/why-mastro/">Why Mastro?</a>
</div>
</div>


## Join the community

We're building an inclusive community, where people of all kinds of backgrounds and experience levels feel welcome and safe, and help each other. A place to ask questions and learn new things.

<div class="col-2">
<div>

### Want help or chat?

Talk to us on [Bluesky](https://bsky.app/profile/mastrojs.bsky.social),
<a data-goatcounter-click="home.github.discussions" href="https://github.com/mastrojs/mastro/discussions">GH Discussions</a>, or:

<a class="button" data-goatcounter-click="home.discord" href="https://discord.gg/gmw2VEW5Rw">Discord</a>
<a class="button -secondary" data-goatcounter-click="home.stoat" href="https://stt.gg/k7QMEaP1">Stoat</a>
</div>
<div>

### Star us on GitHub!

Every star and every share helps.

<a class="button -secondary" data-goatcounter-click="home.github.issues" href="https://github.com/mastrojs/mastro/">GitHub</a>
<a class="button -minimal" data-goatcounter-click="home.github.issues" href="https://github.com/mastrojs/mastro/issues/new">Report a bug</a>
</div>
</div>
