# Cloudflare Pages

We have deployed our Remix app on Cloudflare Pages (+ Workers). It is Software-as-a-Service (SaaS) that allows us to deploy our app on edge fucntions. Traditionally, a server-side rendered app (a Remix app, or for example, a Next.js app) is deployed to a long-running server that provides the rendered app through HTTP, and run on Node.js. An alternative is serverless functions, that can be called from the client and provide us with the rendered app too, and these also traditionally run on Node.js. However, an additional alternative is Edge functions, which are replicated on the 'Edge', close to the user, so response times are fast. These run on the faster V8 engine (same engine as Chromium), meaning we can't get all the capability of a traditional Node.js server, but for our relitavely simple app we don't need to depend on any libraries that can't run on V8, meaning Edge funtions on V8 is suitable. Vercel and Cloudflare are examples of providers of Edge function SaaSes, and we have chosen Cloudflare for its generous free tier. We did consdider hosting our Remix app on a Render web-service, which is a long-running Node.js server. However, it has a long 'cold-start' time on the free tier, which we did not consider acceptable, so we went in the direction of hosting our app on Edge functions.

# Cloudflare D1
Our Prisma ORM is connected through an adapter to Cloudflare D1, a DaaS that is hosted on the Edge and wraps SQLite.

[Click here to view our website](https://learn-to-bank.pages.dev/)

[Click here to view our admin console](https://learn-to-bank-admin-console.pages.dev/)

We would appreciate it if our web apps were assessed with a fresh user account.