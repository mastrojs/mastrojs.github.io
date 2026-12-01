---
title: You want to build a website?
---

Website solutions generally fall into one of the five following categories. Starting with those giving you the least control, and ending with what's giving you the most control and capabilities:

- Use an **off-the-shelf service** like Wix, Canva or Framer (which produce horribly bloated websites that load slow on mobile phones – it's kind of the fast food of website builders), or Webflow (which is better in terms of output quality). These get you started really quickly and are okay for temporary websites, but they lock you in as it's impossible to switch away from them without redoing your website from scratch.

- **Vibe-code** a website – i.e. tell an AI to do it for you, without looking at the resulting code. Unless you understand what's going on under the hood, and give the tool very specific instructions, this tends to result in similarly bloated websites like the off-the-shelf services mentioned above.

- Use a **traditional CMS** like WordPress, Joomla or Drupal, which are all open source. In contrast to the off-the-shelf services above, this at least gives you the option to move your website to a different hosting company later on, if you should choose to do so. Although there has been [some drama](https://webdesignerdepot.com/the-slow-implosion-of-wordpress-2025-and-the-cms-thats-losing-its-soul/), WordPress has still a huge ecosystem of third-party plugins and themes that you can install and configure without learning any HTML, CSS or other programming language. But their quality varies wildly, and it's often hard to get them to do _exactly_ what you want if you have specific needs (either in terms of functionality or design). And worst of all, you're the one that needs to keep all the plugins updated to avoid security vulnerabilities (which happen semi-regularly), unless you want somebody to hack into your web server.

- Use a **static site generator** such as Jekyll, Hugo or Eleventy. This doesn't require you to run a server, because a static site generator produces the entire website ahead of time. It is then served to your website visitors from a CDN, which is what services like Netlify or GitHub Pages offer you for free (if you have a modest number of visitors). While there are usually some ready-made templates, these tools give you the full power to write your own HTML and CSS, giving you full control over the design and layout of the page.

- Use a **web framework running on a server** like Ruby on Rails, Django or Laravel. In addition of HTML and CSS, these require knowledge of the programming language they're using (Ruby, Python or PHP, respecitvely). Because they server-side render the page on every visit, they also require a server (and usually also a database). If you're not sure, you probably don't need a full-blown framework on a running server.

Finally, if you're building more of a web app (something like Google Docs or Figma), rather than a website, there are [client-side JavaScript frameworks like React, Vue, Svelte or Solid](/guide/client-side-vs-server-side-javascript-static-vs-ondemand-spa-vs-mpa/). However, they add a lot of complexity for little benefit, when all you want is a website.

In this guide, we'll focus on websites. In the first half, we'll be using Mastro as a simple static site generator. In later chapters, we'll use it as a web server.
