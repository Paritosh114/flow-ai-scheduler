# Flow — AI Social-Media Scheduler & Automation

> Build smarter. Automate everything.

**Flow** is a SaaS platform I designed, built, and operate under TapCards LLC. It helps creators and teams plan, create, and schedule content across **Facebook, Instagram, X, and LinkedIn** — with AI-assisted captions and images, bulk scheduling, a content calendar, team workflow, and analytics in one place.

🔗 **Live:** [flow.tapcardss.com](https://flow.tapcardss.com)

> This repository is a **case study** — the product is commercial, so the source isn't published here. It documents what the platform does and the engineering I built.

![Flow home](docs/home.jpg)

---

## What it does

- **Multi-platform publishing** — schedule and publish to Facebook, Instagram, X, and LinkedIn from one composer.
- **AI content** — generate captions and images, with language/tone controls.
- **Content calendar & bulk scheduling** — plan a week of posts at once and see everything on a calendar.
- **Team workflow** — collaborate on drafts and approvals.
- **Analytics** — track how published content performs.

## Engineering highlights (what I built)

- **AI publishing pipeline** — a provider-agnostic text/image generation layer (OpenAI-compatible endpoints) wired into the composer, with language enforcement and token/length handling so output stays on-brief.
- **Automated SEO blog engine** — a scheduled command that researches a topic, writes a full long-form HTML post with on-page SEO (keyword placement, internal links, FAQ/table sections), generates an on-brand cover image, and self-publishes — self-healing across a time window so a missed cron tick never skips a day.
- **Growth & analytics plumbing** — GA4 with **Consent-Mode** cookie consent (GDPR/DPDP-compliant), a gated `sign_up` conversion event that preserves the original traffic source, and **IndexNow** instant indexing.
- **Technical SEO/GEO** — canonical/OG/Twitter metadata, JSON-LD (`Organization` / `WebSite` / `SoftwareApplication` with live pricing / `Article`), per-page titles & descriptions, sitemap/robots/llms, and comparison/"best-of" money pages.
- **Performance** — trimmed heavy unused JS from marketing/auth pages (removed ~280 KB of charting libs that weren't used there) to improve Core Web Vitals.
- **Billing** — Razorpay checkout integrated for paid plans.

## Tech

**PHP · Laravel · AI APIs · MySQL · GA4 · Technical SEO**

## My role

Founder & full-stack engineer — product, backend & AI integration, SEO/growth engineering, deployment, and operations.

---

<sub>© TapCards LLC. "Flow" and its branding belong to TapCards LLC. This case study is for portfolio purposes.</sub>
