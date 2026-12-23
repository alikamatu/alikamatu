<a href="https://alikamatu.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="Hi, I'm Alikamatu Osama. Full-Stack Software Engineer. Backend systems, web and mobile applications, AI integrations." width="100%">
  </picture>
</a>

<p align="center">
  <b><a href="https://alikamatu.com">Portfolio</a></b> &nbsp;·&nbsp;
  <b><a href="https://alikamatu.com/resume.pdf">CV</a></b> &nbsp;·&nbsp;
  <b><a href="https://www.linkedin.com/in/alikamatu">LinkedIn</a></b> &nbsp;·&nbsp;
  <b><a href="https://x.com/notalikamatu">X</a></b> &nbsp;·&nbsp;
  <b><a href="mailto:alikamatu14@gmail.com">alikamatu14@gmail.com</a></b>
</p>

I'm a software engineer in Accra, Ghana. I work at Virtual Solutions Ghana on [Veetickets](https://veetickets.com), an event ticketing platform, across its Next.js web app and its Flutter mobile app. Outside work I build my own products, mostly ones where money or bookings have to come out right.

**🟢 Open to full-time roles**, remote or in Accra.

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://alikamatu.com/projects/veetickets-web"><img src="assets/veetickets.jpg" alt="Veetickets home page" width="100%"></a>
      <h3>Veetickets</h3>
      <p>Event ticketing, at my current job. I work on the organizer portal, who can access what, and the mobile app's checkout and ticket wallet.</p>
      <p><sub>Next.js · TanStack Query · Flutter</sub></p>
      <p><a href="https://alikamatu.com/projects/veetickets-web">Web case study</a> · <a href="https://alikamatu.com/projects/veetickets-customer-app">Mobile case study</a> · <a href="https://veetickets.com">Live site</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://alikamatu.com/projects/allmap-hostels"><img src="assets/allmaphostels.jpg" alt="AllMapHostels home page" width="100%"></a>
      <h3>AllMapHostels</h3>
      <p>Hostel search and booking for students in Ghana: three Next.js applications and one NestJS API. It had 400+ signups in its first 31 days.</p>
      <p><sub>Next.js · NestJS · PostgreSQL · Prisma · Paystack</sub></p>
      <p><a href="https://alikamatu.com/projects/allmap-hostels">Case study</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://alikamatu.com/projects/wessbids"><img src="assets/wessbids.jpg" alt="WessBids home page" width="100%"></a>
      <h3>WessBids</h3>
      <p>Wholesale auctions for a US-based client. It imports bid spreadsheets, finds the highest bids, and keeps an append-only audit log.</p>
      <p><sub>Rust · Axum · PostgreSQL · Next.js</sub></p>
      <p><a href="https://alikamatu.com/projects/wessbids">Case study</a> · <a href="https://solar.verndly.com">Live site</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://alikamatu.com/projects/verndly"><img src="assets/verndly.jpg" alt="Verndly home page" width="100%"></a>
      <h3>Verndly</h3>
      <p>A marketplace for verified sellers, with a payment ledger and optional buyer escrow. Before launch, 11 stores have listed 360 products.</p>
      <p><sub>NestJS · Next.js · PostgreSQL · Redis · Paystack</sub></p>
      <p><a href="https://alikamatu.com/projects/verndly">Case study</a> · <a href="https://verndly.com">Live site</a> · <a href="https://github.com/alikamatu/vendly">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://alikamatu.com/projects/nibbl"><img src="assets/nibbl.jpg" alt="Nibbl home page" width="100%"></a>
      <h3>Nibbl</h3>
      <p>Restaurant ordering and payments, in development. Guests order from a table code, and staff see each order live.</p>
      <p><sub>Go · MongoDB · WebSockets · Next.js</sub></p>
      <p><a href="https://alikamatu.com/projects/nibbl">Case study</a> · <a href="https://nibbl.alikamatu.com">Live site</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://alikamatu.com/projects/cairn-app"><img src="assets/cairn.jpg" alt="Cairn home page" width="100%"></a>
      <h3>Cairn</h3>
      <p>A planner for tasks, habits, and goals, in beta. Changes apply instantly in the browser, and a Gemini assistant answers from your own data.</p>
      <p><sub>Next.js · Zustand · MongoDB · Google Gemini API</sub></p>
      <p><a href="https://alikamatu.com/projects/cairn-app">Case study</a> · <a href="https://github.com/alikamatu/cairn">Code</a></p>
    </td>
  </tr>
</table>

Also open source: [PoolTrace](https://github.com/alikamatu/pooltrace), a NestJS and PostgreSQL pipeline that tracks whether Solana liquidity pools stay active as they age.

## A bug worth explaining

In AllMapHostels, if two students booked the last bed in a room at the same moment, both bookings could succeed. The fix makes each booking lock the room before it checks for space:

```mermaid
sequenceDiagram
    participant A as Student A
    participant DB as PostgreSQL
    participant B as Student B
    A->>DB: Lock the room
    B->>DB: Lock the room
    Note over DB,B: B has to wait
    DB-->>A: 3 of 4 beds taken
    A->>DB: Save booking, count is now 4
    Note over A,DB: A is done, lock released
    DB-->>B: 4 of 4 beds taken
    Note over DB,B: B is refused, nothing is saved
```

[Read how it works, and what it still doesn't solve](https://alikamatu.com/blog/stopping-double-bookings)

## What I work with

| Area | Tools |
| :-- | :-- |
| **Languages** | TypeScript, Go, Rust, Dart |
| **Backend** | NestJS, Node.js, Axum, REST APIs, WebSockets, webhooks |
| **Payments** | Paystack |
| **Data** | PostgreSQL, MongoDB, Prisma, SQLx, Redis, Supabase |
| **Web** | Next.js, React, Tailwind CSS, TanStack Query |
| **Mobile** | Flutter, React Native, Expo |
| **AI** | Google Gemini API, streaming responses |
| **Cloud** | AWS EC2, S3 object storage, Linux, Docker, Nginx, PM2, GitHub Actions |
| **Testing** | Jest, Vitest, Playwright |
