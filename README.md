<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Atharva Tribhuwane, full-stack engineer. I build web apps with Angular, NestJS and MongoDB.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/atharva-tribhuwane/"><img src="./assets/link-linkedin.svg" height="42" alt="LinkedIn"></a>
  <a href="https://medium.com/@tribhuwane.a"><img src="./assets/link-medium.svg" height="42" alt="Medium"></a>
  <a href="https://www.npmjs.com/~atharva-tribhuwane"><img src="./assets/link-npm.svg" height="42" alt="npm"></a>
  <a href="mailto:tribhuwane.a@gmail.com"><img src="./assets/link-email.svg" height="42" alt="Email"></a>
</p>

## Hi, I'm Atharva 👋

A Full-Stack Engineer with 4 years of experience, currently working at Halma plc in Ahmedabad, India.

I enjoy working across every layer of an application from the pixels people interact with to the backend logic, databases, and infrastructure that make everything work behind the scenes.

For me, development goes beyond just writing code. I'm involved in pretty much the entire journey of building and maintaining software whether it's setting up deployments and CI/CD pipelines, troubleshooting production issues, maintaining servers, or making sure existing systems stay secure and up to date.

I like getting my hands dirty, figuring out how things work under the hood, solving problems that don't always have straightforward answers, and building things that are reliable, scalable, and genuinely useful.
<br/>
<br/>

# 🛠️ Tech stack

<img src="./assets/stack.svg" width="100%" alt="Front end: Angular, React, TypeScript, JavaScript, RxJS, Angular Material, Tailwind, Chart.js, Highcharts, GSAP, Web Workers, IndexedDB. Back end: Node.js, NestJS, Express, BullMQ, Redis, MongoDB, SQL, JWT, REST APIs, streaming APIs, cron jobs. Tools: Docker, Nginx, Azure Pipelines, GitHub Actions, Git, npm, Vite.">
<br/>
<br/>

# 💼 Work projects

These are products I work on at Halma plc.

<img src="./assets/sensitconnect.svg" width="100%" alt="SensitConnect: a platform for environmental monitoring devices. It collects their readings and shows live and past data on dashboards.">

📊 **SensitConnect: January 2023 to Present**

I've been working on SensitConnect since January 2023, getting hands-on experience across pretty much every part of the application — frontend, backend, database, and everything in between.

Over the years, I've worked on several areas of the product, including:

- Built interactive sensor charts and correction dashboards using Highcharts and Chart.js, leveraging Web Workers to process large datasets without blocking the main UI thread.
- Designed and implemented the alert system to monitor instrument readings and handle alerts.
- Introduced IndexedDB caching to reuse previously fetched data, making chart rendering and CSV report generation more efficient.
- Reworked MongoDB's data storage structure to improve the retrieval of historical instrument readings.
- Optimized CSV report generation by switching to cursor-based, batch processing instead of loading entire datasets into memory.
- Designed and implemented the multi-tenant access system, handling users and their access across different customers.
- Handled application-wide version migrations, covering everything from frontend upgrades to backend and database changes.

🔧 **Beyond development**, I also get involved in keeping things running in production. This includes investigating and troubleshooting issues, handling customer-reported requests, maintaining servers, and making sure the application continues to run smoothly.

<br/>
<br/>


<img src="./assets/syncit-cloud.svg" width="100%" alt="SyncIT Cloud: a cloud platform for gas-detection instruments. Technicians take readings in a mobile app, and admins manage them in a web portal.">

☁️ **SyncIT Cloud: Backend Engineering & Full-Stack Development May 2025 to Present**

I've been the primary backend engineer on SyncIT Cloud since the very beginning, helping build the platform from the ground up while also contributing to its frontend. The project brings together four legacy products into a single platform, which has involved quite a bit of architectural planning and rethinking how things work.

Here's what I've been working on:

- Designed and built the database architecture from scratch, bringing data from four legacy products into a unified system.
- Designed the two-way synchronization mechanism between mobile applications and the cloud, ensuring data stays consistent across both ends.
- Integrated BullMQ and Redis to handle large synchronization workloads in the background, with automatic retries, failure handling, and job tracking.
- Implemented JWT-based authentication along with role-based access control and granular permissions across tenants and sites.
- Designed and implemented the transition from a single-tenant architecture to a multi-tenant system.
- Set up the Angular admin portal with reusable components and contributed to a complete UI/UX overhaul of the application.
- Handled application-wide version migrations across the frontend, backend, and database.

🛡️ **Security & Maintenance:** I also take care of identifying and fixing vulnerabilities, addressing security issues, and keeping the application up to date as it evolves.
<br/>
<br/>
<br/>
# 🚀 Personal projects

<a href="https://github.com/atharva-tribhuwane/nest-tenentify-workspace"><img src="./assets/nest-tenentify.svg" width="100%" alt="nest-tenentify: an npm package for multi-tenant NestJS apps. It handles login checks, permissions and keeping each tenant's data separate."></a>

[![npm version](https://img.shields.io/npm/v/nest-tenentify?style=flat-square&color=7A4DFF&label=npm)](https://www.npmjs.com/package/nest-tenentify)
[![CI](https://img.shields.io/github/actions/workflow/status/atharva-tribhuwane/nest-tenentify-workspace/ci.yml?style=flat-square&label=CI)](https://github.com/atharva-tribhuwane/nest-tenentify-workspace/actions/workflows/ci.yml)

- Works with JWT, API keys, sessions or your own login method.
- You set roles and permissions on a route with decorators.
- Any service can get the current tenant, so you don't have to pass it through every function.
- I did a security review of version 1.0, found five critical bugs and fixed them in 2.0. You can [read the report](https://github.com/atharva-tribhuwane/nest-tenentify-workspace/blob/master/docs/security/SECURITY-AUDIT.md).

<br/>
<br/>

<a href="https://github.com/atharva-tribhuwane/ngx-offload-client"><img src="./assets/ngx-offload-client.svg" width="100%" alt="ngx-offload-client: an npm package for Angular. It loads and caches data in a Web Worker, which helps when API responses are large."></a>

[![npm version](https://img.shields.io/npm/v/ngx-offload-client?style=flat-square&color=7A4DFF&label=npm)](https://www.npmjs.com/package/ngx-offload-client)
[![CI](https://img.shields.io/github/actions/workflow/status/atharva-tribhuwane/ngx-offload-client/ci.yml?style=flat-square&label=CI)](https://github.com/atharva-tribhuwane/ngx-offload-client/actions/workflows/ci.yml)

I made this after running into slow pages while loading large chart data. I wrote about that problem [in this article](https://medium.com/@tribhuwane.a/how-i-loaded-huge-data-in-the-browser-without-freezing-it-8d0532fe94a1).

- Shows cached data first, then updates it in the background.
- Cancels the old request when the inputs change.
- If two components ask for the same data at the same time, only one request is sent.
- If the worker crashes, `GET` requests run again on the main thread. A `POST` that may have already gone out is not sent again.

There's more detail in the [architecture notes](https://github.com/atharva-tribhuwane/ngx-offload-client/blob/main/ARCHITECTURE.md).
<br/>
<br/>

<a href="https://github.com/atharva-tribhuwane/pillarpocdemo"><img src="./assets/pillar.svg" width="100%" alt="PILLAR: a demo website for an invite-only professional network, with a page for each member level. React 19, TypeScript, GSAP, Tailwind."></a>

🏛️ **PILLAR**

PILLAR is an invite-only professional network built for senior leaders, bringing together people across four membership tiers: Board, C-Suite, VP/Founder/Director, and Senior IC.

I worked on building the platform's frontend experience, starting with a public-facing website where visitors can explore the different membership tiers and submit applications to join. These applications are also forwarded to Google Forms for review. Once an admin approves an application, they can issue an invite code that allows the selected member to register and access the platform with role-based permissions.

The Board (T1) membership currently has access to a more complete member experience, including a personalized feed, private M&A rooms, investment opportunities, a member directory, and messaging. The other membership tiers currently have a basic account area, with more features planned for the future.

🚀 **Deployment & Implementation:** PILLAR is currently a frontend prototype deployed on Netlify. It uses a mock API with browser localStorage to simulate authentication and data persistence instead of a dedicated backend. This makes it suitable for demonstrating the product experience, but it would need a proper backend and server-side authentication before being used with real members and sensitive data.
<br/>
<br/>
<br/>
# ✍️ Articles

<a href="https://medium.com/@tribhuwane.a/how-i-loaded-huge-data-in-the-browser-without-freezing-it-8d0532fe94a1"><img src="./assets/article-huge-data.svg" width="100%" alt="How I Loaded Huge Data in the Browser Without Freezing It."></a>

<a href="https://medium.com/@tribhuwane.a/angular-signals-vs-rxjs-why-signals-dont-replace-rxjs-operators-fde12294aa76"><img src="./assets/article-signals.svg" width="100%" alt="Angular Signals vs. RxJS: Why Signals Don't Replace RxJS Operators."></a>

<a href="https://medium.com/@tribhuwane.a/your-api-is-doing-too-much-move-the-work-to-a-queue-149e25cb8e91"><img src="./assets/article-queue.svg" width="100%" alt="Your API Is Doing Too Much. Move The Work to a Queue. "></a>
