<div align="center">

<img src="assets/02-brand-dashboard.png" width="230" />
&nbsp;&nbsp;&nbsp;
<img src="assets/17-creator-dashboard.png" width="230" />

# InfluenceMe

### Mobile-first UGC marketplace for brands, creators, and agencies WIP

**A full-stack product showcase focused on marketplace workflows, domain modeling, mobile UX, typed contracts, and scalable product architecture.**

![Status](https://img.shields.io/badge/Status-Beta%20in%20Progress-6c47ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-iOS%20%2F%20Android-0a84ff?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-React%20Native%20%2F%20Node.js%20%2F%20PostgreSQL-20232a?style=flat-square)
![Language](https://img.shields.io/badge/Language-TypeScript-3178c6?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Domain--Driven%20%2F%20Monorepo-6c47ff?style=flat-square)

</div>

---

## About this showcase

InfluenceMe is a proprietary product built as a **mobile-first marketplace** that connects brands, creators, and agencies for UGC campaigns.

This repository is presented as a **portfolio/showcase** for senior full-stack roles. The source code is private, but the product screens, architecture, flows, and domain decisions are documented to demonstrate the engineering depth behind the project.

The product is designed around a real operational problem: brands often manage creator discovery through Instagram, TikTok, WhatsApp, screenshots, and spreadsheets. InfluenceMe turns that unstructured process into a guided workflow for discovery, shortlisting, campaign creation, mutual acceptance, deliverables, and collaboration tracking.

---

## What this project demonstrates

- End-to-end product thinking: discovery, campaign creation, proposals, deliverables, profile management, and collaboration lifecycle.
- Full-stack architecture using **React Native, TypeScript, Node.js, Prisma, and PostgreSQL**.
- Domain-driven modeling for marketplace entities, role-based flows, campaign states, proposal states, deliverables, and profile data.
- Shared TypeScript contracts between the mobile app and the API to reduce payload drift and integration bugs.
- Complex state machines for campaigns, proposals, and active collaborations.
- Custom dark-first design system with role-based visual identity for Brand and Creator experiences.
- Mobile UX implementation with responsive cards, tab navigation, video-first surfaces, filters, bottom sheets, and guided workflows.
- Practical product constraints for beta: single active collaboration per campaign, COP currency, contact gate, and structured clarifications instead of chat.

---

## Product summary

InfluenceMe is not a social network. It is closer to a lightweight operating system for managing creator campaigns.

A brand can:

- Discover creators by niche, location, rate, and profile signals.
- Save creators into campaign-specific shortlists.
- Create structured campaign briefs.
- Invite creators or review incoming creator interest.
- Move a collaboration forward only after mutual acceptance.
- Review pre-deliveries and campaign drafts.
- Track in-progress collaborations.

A creator can:

- Build a professional creator profile.
- Browse available campaign offers.
- Express interest in opportunities.
- Accept brand invitations.
- Upload deliverable drafts.
- Track proposals, collaborations, and review history.

---

## Core roles

| Role | Capabilities |
|---|---|
| **Brand / Agency / Producer** | Discover creators, create campaigns, build shortlists, send invitations, review proposals, approve deliverables, manage active collaborations. |
| **Creator** | Manage a public profile, browse campaign offers, apply to campaigns, respond to invitations, upload drafts, track proposal status, and manage deliverables. |

---

## Screenshots

### Role-based entry points

<div align="center">
  <img src="assets/01-brand-select-role.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/16-creator-select-role.png" width="210" />
</div>

The app supports users with one or multiple profile types. Role selection is not just a UI screen; it reflects the domain model where a user can own a Brand profile, a Creator profile, or both.

---

### Brand experience

<div align="center">
  <img src="assets/02-brand-dashboard.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/03-brand-discovery-large.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/04-brand-discovery-small.png" width="210" />
</div>

Brand users get a hiring-oriented dashboard, creator discovery in multiple layouts, campaign-level shortlists, campaign management, and proposal tracking.

<div align="center">
  <img src="assets/12-brand-all-campaigns-active.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/13-brand-all-campaigns-in-progress.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/15-brand-shortlist.png" width="210" />
</div>

---

### Campaign creation and campaign brief

<div align="center">
  <img src="assets/10-campaign-brief-1.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/11-capaign-brief-2.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/23-creators-offers-brand-brief.png" width="210" />
</div>

Campaign briefs capture structured information such as budget, deadline, deliverables, objective, industry, audience, benefits, requirements, guidelines, and restrictions.

---

### Creator experience

<div align="center">
  <img src="assets/17-creator-dashboard.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/18-creator-dashboard-video.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/19-creator-dashboard-verifications.png" width="210" />
</div>

Creator profiles combine portfolio media, trust signals, creator types, profile metadata, niches, and pre-delivery workflows.

<div align="center">
  <img src="assets/20-creator-deliveries.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/21-creator-deliveries-details.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/21-creator-hightlights.png" width="210" />
</div>

---

### Offers and proposal lifecycle

<div align="center">
  <img src="assets/22-creator-offers.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/24-creators-offers-brand-brief-details.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/25-creator-proposals-my-interest.png" width="210" />
</div>

The proposal system supports creator interest, brand invitations, connected states, active collaborations, and contact unlock rules.

<div align="center">
  <img src="assets/09-brand-proposals-in-progress.png" width="210" />
  &nbsp;&nbsp;
  <img src="assets/26-creator-proposals-in-progress.png" width="210" />
</div>

---

## Full-stack architecture

### Monorepo structure

```txt
influenceme/
├── apps/
│   ├── mobile/          # React Native + Expo mobile app
│   └── api/             # Node.js REST API
├── packages/
│   └── shared/          # Shared TypeScript contracts, enums, DTOs, validators
└── package.json         # pnpm workspaces
```

The most important architectural decision is the `shared` package. It acts as the single source of truth for contracts used across the mobile app, the API, and the database-facing domain layer.

This prevents common integration issues such as:

- Inconsistent enum values between frontend and backend.
- API payload drift.
- Silent field mismatches.
- Duplicate validation logic.
- Different lifecycle states being interpreted differently across layers.

---

## Tech stack

| Layer | Technology | Why it matters |
|---|---|---|
| Mobile | React Native + Expo | Cross-platform mobile delivery with fast iteration. |
| Language | TypeScript | End-to-end type safety across app, API, and shared contracts. |
| Backend | Node.js | Pragmatic API layer aligned with the TypeScript ecosystem. |
| ORM | Prisma | Schema-first database modeling and type-safe queries. |
| Database | PostgreSQL | Relational model fits marketplace flows, state machines, and transactional data. |
| Monorepo | pnpm workspaces | Enables shared contracts without publishing internal packages. |
| Auth | JWT, refresh tokens, OTP, magic link, Google OAuth | Passwordless user experience and mobile-friendly authentication. |
| UI System | Custom dark-first design system | Role-based visual identity, reusable tokens, glassmorphism, and consistent mobile components. |

---

## Domain model

```txt
User
 ├── CreatorProfile
 │    ├── creator types
 │    ├── niches
 │    ├── location and languages
 │    ├── rates in COP
 │    ├── portfolio media
 │    ├── availability
 │    ├── trust signals
 │    └── deliverables
 │
 └── BrandProfile
      ├── company metadata
      ├── industry
      ├── campaigns
      ├── shortlists
      └── proposals

Campaign
 ├── status
 ├── budget
 ├── deadline
 ├── brief
 ├── deliverables
 ├── audience
 ├── creative guidelines
 ├── restrictions
 ├── proposals
 ├── clarifications
 └── active collaboration
```

---

## Campaign lifecycle

```txt
draft
  └── ready_to_match
        └── matching
              └── in_progress
                    ├── completed
                    └── cancelled
```

Key rule: a campaign only moves to `in_progress` after mutual acceptance between the brand and the creator.

During beta, the system supports one active collaboration per campaign. This keeps the lifecycle focused, reduces operational complexity, and makes the collaboration state easier to reason about.

---

## Proposal lifecycle

```txt
creator applies
  └── pending_brand_review
        └── connected
              └── collaboration_active
                    └── archived

brand invites
  └── pending_creator_response
        └── connected
              └── collaboration_active
                    └── archived
```

The proposal flow is intentionally modeled as a mutual acceptance protocol.

- If a creator applies, the brand must accept.
- If a brand invites, the creator must accept.
- Contact information is unlocked only after both parties confirm collaboration.
- Once a collaboration is active, the campaign is removed from public discovery for unrelated creators.

---

## Key engineering decisions

### 1. Shared contracts over duplicated models

The app uses shared TypeScript contracts for enums, DTOs, and validation boundaries. This keeps the mobile app and API aligned and reduces runtime integration bugs.

### 2. State machines for marketplace workflows

Campaigns, proposals, and deliverables are not treated as loose status strings. They are modeled as constrained lifecycle transitions to avoid invalid states.

### 3. Contact gate

WhatsApp, email, and direct contact information are only available after mutual acceptance. This gives the platform workflow value before users move to external communication channels.

### 4. Clarifications instead of full chat

Rather than building a generic messaging system, the product supports structured clarifications. This keeps the beta scope smaller and keeps the communication focused on campaign evaluation.

### 5. Shortlist snapshots

When a brand adds a creator to a campaign shortlist, the system preserves a snapshot of the creator profile at that point in time. This protects the campaign context even if the creator later changes their rates, bio, or portfolio.

### 6. COP-only pricing for beta

The product uses COP as the initial currency to keep the marketplace focused on the Colombian/Latam validation stage and avoid unnecessary multi-currency complexity.

### 7. Role-based design system

The app has separate visual accents for Brand and Creator flows while preserving a shared component language. This improves orientation inside a two-sided marketplace.

---

## Mobile UX and design system

The product uses a dark-first interface with glassmorphism, role-based accent colors, rounded cards, bottom navigation, filter chips, video-first content surfaces, and guided flows.

### Brand visual language

- Accent: cyan / blue.
- Focus: hiring, discovery, campaign management, collaboration status.
- UI density: structured dashboard cards, creator grids, campaign summaries, action cards.

### Creator visual language

- Accent: purple / magenta.
- Focus: portfolio, offers, interests, deliverables, proposal status.
- UI density: media-first profile, offer cards, delivery cards, proposal tabs.

---

## Auth and onboarding flow

```txt
Email input
  └── OTP verification
        └── role selection
              └── profile intake
                    └── app experience
```

Supported authentication patterns include OTP, magic link, refresh tokens, and Google OAuth. The role system supports Brand-only users, Creator-only users, and users with both profiles.

---

## Feature coverage

| Area | Status |
|---|---|
| Passwordless authentication | Stable |
| Role selection | Stable |
| Brand profile | Stable |
| Creator profile | Stable |
| Creator media portfolio | Stable |
| Brand dashboard | Stable |
| Creator dashboard | Stable |
| Discovery | Stable |
| Shortlists | Stable |
| Campaign creation | Stable |
| Campaign brief | Stable |
| Proposal lifecycle | Stable |
| Active collaborations | Stable |
| Contact gate | Stable |
| Pre-deliveries / drafts | Stable |
| Highlights feed | Stable |
| Trust signals | Stable |
| Shared contracts | Stable |
| Seed data | In progress |
| Production deployment | In progress |

---

## Why this project is relevant for senior full-stack roles

InfluenceMe goes beyond building screens. It includes product architecture, domain modeling, API contracts, database relationships, state transitions, mobile UX, and workflow constraints.

This project demonstrates the ability to:

- Translate a real business problem into a working product model.
- Design maintainable frontend and backend boundaries.
- Build a two-sided marketplace with different user journeys.
- Own product flows from UI to database design.
- Define state machines for complex business workflows.
- Create reusable design patterns and role-based UI systems.
- Balance beta constraints with long-term scalability.
- Communicate technical decisions clearly for engineering and product audiences.

---

## Screenshot asset map

The following image paths are referenced by this README. Keep these files under the repository `assets/` directory.

| # | Path | Description |
|---:|---|---|
| 01 | `assets/01-brand-select-role.png` | Brand role selection screen. |
| 02 | `assets/02-brand-dashboard.png` | Brand dashboard with recent campaigns and actions. |
| 03 | `assets/03-brand-discovery-large.png` | Brand discovery immersive creator card layout. |
| 04 | `assets/04-brand-discovery-small.png` | Brand discovery compact grid layout. |
| 05 | `assets/05-brand-hightlights.png` | Brand highlights feed. |
| 06 | `assets/06-brand-public-creator-dashboard-1.png` | Public creator profile viewed by brand. |
| 07 | `assets/07-brand-public-creator-dashboard-2.png` | Public creator profile trust signals. |
| 08 | `assets/08-brand-public-creator-dashboard-3.png` | Public creator profile pre-deliveries. |
| 09 | `assets/09-brand-proposals-in-progress.png` | Brand proposal card in active collaboration state. |
| 10 | `assets/10-campaign-brief-1.png` | Campaign brief preview, top section. |
| 11 | `assets/11-capaign-brief-2.png` | Campaign brief details. |
| 12 | `assets/12-brand-all-campaigns-active.png` | Brand campaigns list, active tab. |
| 13 | `assets/13-brand-all-campaigns-in-progress.png` | Brand campaigns list, in-progress tab. |
| 14 | `assets/14-brand-add-to-shorlist.png` | Add creator to shortlist modal. |
| 15 | `assets/15-brand-shortlist.png` | Campaign shortlist grid. |
| 16 | `assets/16-creator-select-role.png` | Creator role selection screen. |
| 17 | `assets/17-creator-dashboard.png` | Creator profile dashboard. |
| 18 | `assets/18-creator-dashboard-video.png` | Creator video detail view. |
| 19 | `assets/19-creator-dashboard-verifications.png` | Creator trust signals / verifications tab. |
| 20 | `assets/20-creator-deliveries.png` | Creator pre-deliveries list. |
| 21 | `assets/21-creator-deliveries-details.png` | Creator deliverable details and review history. |
| 22 | `assets/21-creator-hightlights.png` | Creator highlights feed. |
| 23 | `assets/22-creator-offers.png` | Creator offers list. |
| 24 | `assets/23-creators-offers-brand-brief.png` | Creator view of brand campaign brief. |
| 25 | `assets/24-creators-offers-brand-brief-details.png` | Creator offer details and application CTA. |
| 26 | `assets/25-creator-proposals-my-interest.png` | Creator proposals, my interests tab. |
| 27 | `assets/26-creator-proposals-in-progress.png` | Creator proposals, in-progress collaboration. |
| 28 | `assets/27-bill.pdf` | Optional generated bill / payment document sample. |

> Note: Some filenames intentionally match the current uploaded assets, including existing typos such as `hightlights`, `capaign`, and `shorlist`. Rename them only if you also update the README references.

---

## Repository status

This is a showcase repository. The application source code is private and proprietary.

The screenshots and architecture documentation are provided to demonstrate the product, engineering decisions, and full-stack ownership behind InfluenceMe.

---

## Author

**Daniel Marcovich**  
Senior Software Engineer · Full-Stack Developer · React Native · React · TypeScript · Node.js · PostgreSQL · Product Architecture

[LinkedIn](https://linkedin.com/in/daniel-m-rincon)

---

## License

This repository is a showcase only. No source code is published here.

The product, codebase, and all related intellectual property are proprietary.

© 2026 Daniel Marcovich. All rights reserved.
