---
title: "Where and when does your JavaScript run?"
---

JavaScript started out in the browser as a way to add a bit of interactivity to pages. However, Node.js allows you to run JavaScript also on your server or laptop, and generate HTML there, which is often more efficient. There are three distinct but closely related concepts, that are often muddled together:

1. [Client-side vs server-side JavaScript](#client-side-vs-server-side-javascript)
2. [Static site generation (SSG) vs running a server](#static-site-generation-vs-running-a-server)
3. [SPA (Single-Page App) vs MPA (Multi-Page App)](#spa-vs-mpa)

We'll look at each of those in turn. Concepts 2. and 3. are orthogonal, and are summarized in this table:

<table>
<thead>
<tr>
  <th style="width: 5%"></th>
  <th style="width: 48%">Static site generation</th>
  <th>Running a server</th>
</tr>
</thead>
<tbody style="vertical-align: top">
<tr>
  <td><p><strong>MPA</strong></p></td>
  <td><p>HTML for all pages is pre-generated at build time (e.g. 11ty, Jekyll, Hugo).</p></td>
  <td><p>HTML is generated on the server on-demand, each time a request for a page comes in (e.g. PHP, Rails).</p></td>
</tr>
<tr>
  <td><strong>SPA</strong></td>
<td>For the initial page load, HTML is generated on the client in plain SPAs (e.g. <em>Create React App</em>), and pre-generated when using a static site generator (e.g. Next.js SSG). For later pages, HTML is always generated on the client.</td>
<td>For the initial page load, HTML is generated on the server. For later pages, HTML is generated on the client. (e.g. Next.js SSR)</td>
</tr>
</tbody>
</table>


## Client-side vs server-side JavaScript

Since a browser is also known as a _client_, JavaScript that runs in the user's browser is known as **client-side JavaScript**.

The basic functionality of a page should be usable even without JavaScript. Because during every page load, there is a time where JavaScript is still loading, or perhaps it fails to execute at all – maybe because the user just entered a tunnel with their mobile phone, or are using an older device, or perhaps because the developer made a small programming error causing the JavaScript to crash, or [some other reason](https://piccalil.li/blog/a-handful-of-reasons-javascript-wont-be-available/). This concept of making a website first work under suboptimal conditions, and rely on more advanced tech like client-side JavaScript only for enhancements, is known as [progressive enhancement](https://thehistoryoftheweb.com/the-inclusive-web-of-progressive-enhancement/).

That's why client-side JavaScript is best used sparingly. Although unfortunately, some websites download millions of lines of JavaScript every time you open them. Client-side JavaScript frameworks like React run the program to generate the HTML right in the browser – every time you open the page!

This may make sense for an app like Google Docs, Figma, or Visual Studio Code. Or perhaps even for an interactive dashboard, used only by a small number of internal people that you know will be on fast machines on a fast network, or that will load the page once and then keep it open for hours. But for [most websites](https://calendar.perfplanet.com/2025/the-curious-case-of-the-shallow-session-spas/), it just makes everything slow for little reason – especially on mobile phones, with their [limited computing power and slow networks](https://infrequently.org/series/performance-inequality/). Just because your website is fast on your iPhone doesn't mean it's tolerable on an average Android phone:

<figure style="max-width: initial;">
<div style="display: flex; gap: 1em; font-size: 0.6em; flex-wrap: wrap; margin-bottom: 1rem;">
  <span style="display: flex; align-items: center; gap: 0.25em;"><svg width="15" height="15" fill="#00254E"><rect width="100%" height="100%"></rect></svg> Android Single-Core</span>
  <span style="display: flex; align-items: center; gap: 0.25em;"><svg width="15" height="15" fill="#8EB2D9"><rect width="100%" height="100%"></rect></svg> Budget Android Single-Core</span>
  <span style="display: flex; align-items: center; gap: 0.25em;"><svg width="15" height="15" fill="#BFA084"><rect width="100%" height="100%"></rect></svg> Low-End Single-Core</span>
  <span style="display: flex; align-items: center; gap: 0.25em;"><svg width="15" height="15" fill="#FFBF3E"><rect width="100%" height="100%"></rect></svg> iOS Single-Core</span>
</div>


<img src="/assets/guide/mobile-performance.svg">

<figcaption>Geekbench 6 Single-Core scores – <em>source: <a href="https://infrequently.org/2025/11/performance-inequality-gap-2026/#sc">Performance Inequality Gap</a></em></figcaption>
</figure>

However, JavaScript is a general-purpose programming language like any other. Using Node.js, you can run JavaScript code on your server or laptop, generate the HTML there, and only send that to your user's browser – just like people have done for ages with other general-purpose programming languages like PHP, Ruby or Python.

This is generally known as **server-side JavaScript** – regardless of whether you do static site generation or run a server. The important part is that unlike client-side JavaScript, it doesn't run in the user's browser.

In recent years, so-called meta-frameworks have sprung up for various client-side frameworks: for example _Next.js_ or _Remix_ for React, _Nuxt_ for Vue.js, or _SvelteKit_ for Svelte. Those do **server-side rendering (SSR)**, meaning they run the HTML-generation first on the server, and then send the HTML along for the first page load. But after that, the page is still "hydrated" on the client (and even "React Server Components" are [reconciled](https://nextjs.org/docs/14/app/building-your-application/rendering/server-components) on the client). Running [all that JavaScript](https://calendar.perfplanet.com/2025/fast-by-default/) on the browser's main thread causes the page to stay unresponsive for longer, as seen in metrics like [Total Blocking Time](https://web.dev/articles/tbt). Finally, making sure all your code can be executed on the server, as well as on the client, adds a lot of complexity.

:::tip
## Test and improve your website's performance

- [WebPageTest](https://www.webpagetest.org)
- [PageSpeed Insights](https://pagespeed.web.dev/) and the "Lighthouse" tab in Chrome's dev tools
- SpeedCurve's [Web Performance Guide](https://www.speedcurve.com/web-performance-guide/)
:::


## Static site generation vs running a server

Mastro can be used as a _static site generator_ – i.e. running the code to pregenerate all pages of your website ahead of time. (This is what we'll do in the first half of this guide). A static website is very fast, and doesn't require you to run a server. So no need to harden your server against load spikes or attacks. Unless you have specific requirements, this is the best way to run a modern website.

In later chapters of this guide, we'll use Mastro as a _web server_, which runs the code to generate a page each time a user visits the page. (This is sometimes called _on-demand_ or _server-side rendering_ as well.) While more complex to operate, running a server gives you the ability to return a potentially different page each time it is visited.
We'll again look at the [various ways to run Mastro later](/guide/cli-install/#different-ways-to-run-mastro).


## SPA vs MPA

As discussed [above](#client-side-vs-server-side-javascript), instead of generating HTML on the server, client-side JavaScript frameworks do it in the user's browser. A lot of them even take that approach so far, that when a user clicks a link, the website takes control of loading the next page away from the browser, and reimplements the functionality in client-side JavaScript. (In that case, you won't see a request of type `document` in your browser's network dev tools.) This approach is called a Single-Page App (SPA), and just recently [peaked in popularity](https://nolanlawson.com/2022/05/21/the-balance-has-shifted-away-from-spas/).

The initial theory behind SPAs was that custom client-side JavaScript can do a better job at page navigation than the browser. But browsers have improved a lot since the 2000s, when they would still show a white screen flashing in-between page navigations. SPAs may still be the right approach for highly interactive apps like Figma. But nowadays, for almost all websites, an SPA architecture makes things slow and complex for no reason. All that JavaScript that's reimplementing browser functionality, _and_ all the code and templates to render the next page, need to be downloaded and executed – perhaps on an underpowered Android phone over a slow 3G network. And if navigating to a new page requires loading new data from the server, the SPA needs to do a network roundtrip anyway!

SPA proponents will argue that all this upfront work is worth it, if users then visit lots of pages. But on average, after the first page load, users [only visit one more page anyway](https://infrequently.org/2025/11/performance-inequality-gap-2026/#are-spas-working%3F).

One of the last remaining reasons to choose an SPA is if you need to keep cursor state in text inputs across page navigations (or positions of scrollable elements on the page). Or if you need to keep audio or video playing across page navigations – but even that [can be faked with an MPA](https://frontendmasters.com/blog/view-transitions-playing-video/).

That's why Mastro is proudly MPA-first. Exclusively focusing on this use-case allows the framework, and the websites you build with it, to be much leaner and faster.

:::tip
## Buttery smooth navigation in MPAs

Browsers have really stepped up their game regarding page navigation.

- Using [MPA view transitions](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API/Using#basic_mpa_view_transition), you can get page transitions, as smooth as in any SPA, by adding [two lines of CSS](https://webkit.org/blog/16967/two-lines-of-cross-document-view-transitions-code-you-can-use-on-every-website-today/) to your MPA. They are [implemented](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@view-transition#browser_compatibility) in Chrome and Safari (and Firefox has signalled intent to ship).
- [Back/forward cache](https://web.dev/articles/bfcache) is implemented in all browsers. This means for example that unless you break the bfcache, an infinite-loading list added with client-side JavaScript will still be there on browser back navigation in your MPA.
- [Speculation Rules API](https://developer.mozilla.org/en-US/docs/Web/API/Speculation_Rules_API) allows you to instruct the browser to preload entire pages a user might navigate to.
:::
