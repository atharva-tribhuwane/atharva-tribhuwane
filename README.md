<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Atharva Tribhuwane, full-stack engineer. I build web apps with Angular, NestJS and MongoDB, mostly for IoT products.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/atharva-tribhuwane/"><img src="./assets/link-linkedin.svg" height="42" alt="LinkedIn"></a>
  <a href="https://medium.com/@tribhuwane.a"><img src="./assets/link-medium.svg" height="42" alt="Medium"></a>
  <a href="https://www.npmjs.com/~atharva-tribhuwane"><img src="./assets/link-npm.svg" height="42" alt="npm"></a>
  <a href="mailto:tribhuwane.a@gmail.com"><img src="./assets/link-email.svg" height="42" alt="Email"></a>
</p>

Hi, I'm Atharva. I'm a full-stack engineer with 4 years of experience, working at Halma plc in Ahmedabad, India. I work on every layer, from the web interface to the database. I also handle deployments, CI/CD, production incidents, troubleshooting and server maintenance, along with version migrations and security fixes.

## Tech stack

<img src="./assets/stack.svg" width="100%" alt="Front end: Angular, React, TypeScript, JavaScript, RxJS, Angular Material, Tailwind, Chart.js, Highcharts, GSAP, Web Workers, IndexedDB. Back end: Node.js, NestJS, Express, BullMQ, Redis, MongoDB, SQL, JWT, REST APIs, streaming APIs, cron jobs. Tools: Docker, Nginx, Azure Pipelines, GitHub Actions, Git, npm, Vite.">

## Work projects

These are products I work on at Halma plc.

<img src="./assets/sensitconnect.svg" width="100%" alt="SensitConnect: a platform for environmental monitoring devices. It collects their readings and shows live and past data on dashboards.">

I've worked on SensitConnect since January 2023, across the front end, back end and database. Some of what I've done:

- Built sensor charts and correction dashboards with Highcharts and Chart.js. Large datasets are processed in Web Workers so the page doesn't freeze.
- Designed the alert system for instrument readings.
- Added IndexedDB caching, so charts and CSV reports reuse data the browser already has.
- Changed how readings are stored in MongoDB, to make loading past data faster.
- Rewrote CSV reports to read data in small batches instead of loading it all into memory.
- Designed and built multi-tenant user access.
- Handled version migrations for the whole application, from the front end to the database.

I also take care of production troubleshooting, customer service requests and server maintenance.

<img src="./assets/syncit-cloud.svg" width="100%" alt="SyncIT Cloud: a cloud platform for gas-detection instruments. Technicians take readings in a mobile app, and admins manage them in a web portal.">

I've been the main backend engineer on SyncIT Cloud since May 2025, and I work on the front end too. So far I've:

- Designed the database from scratch. The platform brings four older products into one.
- Designed the two-way sync between the mobile apps and the cloud.
- Used BullMQ and Redis to run large syncs in the background. Failed jobs are retried automatically.
- Added JWT login, with roles and permissions for each tenant and site.
- Designed the move from single-tenant to multi-tenant.
- Set up the Angular admin portal with reusable components, and contributed to changing the entire UI/UX of the front end.
- Handled application version migrations.

I also fix vulnerabilities and handle security issues when they come up.

## Personal projects

<a href="https://github.com/atharva-tribhuwane/nest-tenentify-workspace"><img src="./assets/nest-tenentify.svg" width="100%" alt="nest-tenentify: an npm package for multi-tenant NestJS apps. It handles login checks, permissions and keeping each tenant's data separate."></a>

[![npm version](https://img.shields.io/npm/v/nest-tenentify?style=flat-square&color=7A4DFF&label=npm)](https://www.npmjs.com/package/nest-tenentify)
[![CI](https://img.shields.io/github/actions/workflow/status/atharva-tribhuwane/nest-tenentify-workspace/ci.yml?style=flat-square&label=CI)](https://github.com/atharva-tribhuwane/nest-tenentify-workspace/actions/workflows/ci.yml)

- Works with JWT, API keys, sessions or your own login method.
- You set roles and permissions on a route with decorators.
- Any service can get the current tenant, so you don't have to pass it through every function.
- I did a security review of version 1.0, found five critical bugs and fixed them in 2.0. You can [read the report](https://github.com/atharva-tribhuwane/nest-tenentify-workspace/blob/master/docs/security/SECURITY-AUDIT.md).

<a href="https://github.com/atharva-tribhuwane/ngx-offload-client"><img src="./assets/ngx-offload-client.svg" width="100%" alt="ngx-offload-client: an npm package for Angular. It loads and caches data in a Web Worker, which helps when API responses are large."></a>

[![npm version](https://img.shields.io/npm/v/ngx-offload-client?style=flat-square&color=7A4DFF&label=npm)](https://www.npmjs.com/package/ngx-offload-client)
[![CI](https://img.shields.io/github/actions/workflow/status/atharva-tribhuwane/ngx-offload-client/ci.yml?style=flat-square&label=CI)](https://github.com/atharva-tribhuwane/ngx-offload-client/actions/workflows/ci.yml)

I made this after running into slow pages while loading large chart data. I wrote about that problem [in this article](https://medium.com/@tribhuwane.a/how-i-loaded-huge-data-in-the-browser-without-freezing-it-8d0532fe94a1).

- Shows cached data first, then updates it in the background.
- Cancels the old request when the inputs change.
- If two components ask for the same data at the same time, only one request is sent.
- If the worker crashes, `GET` requests run again on the main thread. A `POST` that may have already gone out is not sent again.

There's more detail in the [architecture notes](https://github.com/atharva-tribhuwane/ngx-offload-client/blob/main/ARCHITECTURE.md).

<a href="https://github.com/atharva-tribhuwane/pillarpocdemo"><img src="./assets/pillar.svg" width="100%" alt="PILLAR: a demo website for an invite-only professional network, with a page for each member level. React 19, TypeScript, GSAP, Tailwind."></a>

- The background is drawn on a canvas, and the dots move away from your cursor.
- Scroll animations are done with GSAP.
- It has a dark and a light theme.

## Articles

<a href="https://medium.com/@tribhuwane.a/how-i-loaded-huge-data-in-the-browser-without-freezing-it-8d0532fe94a1"><img src="./assets/article-huge-data.svg" width="100%" alt="How I Loaded Huge Data in the Browser Without Freezing It. December 2026, 6 min read."></a>

<a href="https://medium.com/@tribhuwane.a/angular-signals-vs-rxjs-why-signals-dont-replace-rxjs-operators-fde12294aa76"><img src="./assets/article-signals.svg" width="100%" alt="Angular Signals vs. RxJS: Why Signals Don't Replace RxJS Operators. December 2026."></a>

<a href="https://medium.com/@tribhuwane.a/your-api-is-doing-too-much-move-the-work-to-a-queue-149e25cb8e91"><img src="./assets/article-queue.svg" width="100%" alt="Your API Is Doing Too Much. Move The Work to a Queue. October 2026, 8 min read."></a>
