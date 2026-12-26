![Flow — AI Social-Media Scheduler & Automation](docs/cover.jpg)

# Flow — AI Social-Media Scheduler & Automation

> Build smarter. Automate everything.

**Flow** is a SaaS platform I launched and run under TapCards LLC — plan, create, and schedule content across **Facebook, Instagram, X, and LinkedIn** with AI captions, bulk scheduling, a content calendar, team workflow, and analytics in one place.

![live](https://img.shields.io/badge/status-live-brightgreen?style=flat-square) ![stack](https://img.shields.io/badge/stack-Laravel·PHP·AI%20APIs-777BB4?style=flat-square) ![source](https://img.shields.io/badge/source-commercial%20(private)-lightgrey?style=flat-square)

**Live:** [flow.tapcardss.com](https://flow.tapcardss.com)

![Flow home](docs/home.jpg)

> Case study. It runs on a licensed commercial platform that I customise, extend and operate. The source isn't published here.

## Why it exists

Scheduling tools are either toy-simple or enterprise-priced. Flow gives a creator or small team multi-network publishing, AI assistance, and a calendar at an honest price — and quietly grows its own SEO footprint through an automated content engine.

## Architecture

```mermaid
flowchart TD
  CRON["per-minute cron"] --> SR["schedule:run"]
  SR --> PUB["publishing:dispatch-due"]
  SR --> AIP["ai-publishing:dispatch-queued"]
  SR --> RSS["rss-schedules:dispatch-queued"]
  PUB --> API["Facebook · Instagram · X · LinkedIn APIs"]
  SR --> BLOG["blog:generate-daily<br/>everyThirtyMinutes · once/day marker"]
  BLOG --> ST["strategist<br/>pick topic + keyword"]
  ST --> CW["copywriter<br/>AI → clean HTML post"]
  CW --> IMG["branded GD cover card"]
  IMG --> PUBL["publish → IndexNow ping"]
```

## Features

Multi-platform publishing · AI captions · content calendar & bulk scheduling · team workflow · analytics.

## Engineering deep-dives

**1. A scheduler that self-heals.** Nothing scheduled publishes unless a cron job fires `schedule:run`. The daily blog was pinned to `dailyAt('09:15')` — due at *exactly one minute*, so a single missed cron tick silently skipped the whole day. I moved it to `everyThirtyMinutes()` across a morning window guarded by a once-per-day marker file: exactly one post per day, but now it *self-heals* if any tick is missed.

**2. Free-tier AI routing under constraints.** The text generators only support two providers, and the obvious free model kept returning `503`s. I pointed the OpenAI-compatible slot at **Groq** (fast, free, reliable) and fixed a settings screen that listed only retired models, so saving it no longer broke a working setup. Image generation needs paid quota, so the daily blog draws its own branded cover cards on the server.

**3. The Instagram "9004" bug.** Instagram's Graph API wouldn't accept uploads ("only photo or video can be accepted") while Facebook published fine. Root cause: the media resolver returned a **root-relative** URL (`/storage/...`); Facebook tolerated it, Instagram needs an **absolute, publicly-fetchable** URL. One-line fix — prepend `config('app.url')` when the path is relative — and IG publishing worked.

**4. Growth engineering.** Centralised technical SEO (canonical/OG/Twitter, JSON-LD incl. `SoftwareApplication` with live prices, sitemap/robots/llms, per-page titles), GA4 with **Consent-Mode** cookie consent, a gated `sign_up` conversion designed to keep the original traffic source, IndexNow instant indexing, and a Core-Web-Vitals pass that stripped ~280 KB of unused charting JS off every marketing page.

## Tech

**PHP · Laravel · AI APIs (OpenAI-compatible / Gemini) · MySQL · GA4 · Technical SEO**

## My role

Founder of TapCards LLC. I lead the product, backend & AI integration, SEO/growth engineering, deployment, and ops.

## More

![Flow features](docs/features.jpg)

---

<sub>Run, customised and extended by me, founder of TapCards LLC.</sub>
