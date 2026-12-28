# E-Commerce Behavioral Email Automation Engine

> **Portfolio Note:** Built as part of internal e-commerce automation tooling (originally developed under company dev account `homecartelmarketing-lgtm`, mirrored here for portfolio review).

Event-driven behavioral email automation service built with **Node.js, Fastify 5, and Vitest**. Tracks storefront shopper activity (browse sessions, cart abandonment, and customer lifecycle stages) and triggers automated, templated email flows with a live operations monitor UI.

## Key Features

- **Storefront Activity Tracker:** Lightweight browser script (`public/homecartel-tracker.js`) capturing shopper browse and cart events into backend routes.
- **Automated Behavioral Flows:** Pre-built responsive HTML/text email builders and schedulers for:
  - Welcome Guide
  - Browse Abandonment
  - Cart Abandonment
  - Customer Winback
- **Operations Activity Monitor:** Web dashboard (`public/index.html`) displaying identified shopper cards, current funnel stage, and one-click stage actions.
- **Automated Test Suite:** Unit, scheduler, route, and end-to-end tests powered by **Vitest**.

## Tech Stack

- **Runtime & Server:** Node.js (ESM), Fastify 5
- **Testing:** Vitest
- **Integrations:** Shopify Storefront tracking, SMTP/Email sender pipeline, Scheduler jobs

## Local Setup

```bash
npm install
cp .env.example .env   # Configure SMTP and storefront webhook/API settings
npm test               # Run Vitest suite
npm start              # Start Fastify server
```
