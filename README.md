<div align="center">

<img src="assets/00-login.png" width="220" />

# InfluenceMe

**UGC Marketplace — Connect creative talent with real opportunities**

![Status](https://img.shields.io/badge/Status-Beta%20in%20Progress-6c47ff?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-iOS%20%2F%20Android-0a84ff?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-React%20Native%20%2F%20Node.js%20%2F%20PostgreSQL-20232a?style=flat-square)
![Arch](https://img.shields.io/badge/Architecture-Enterprise%20%2F%20Domain--Driven-6c47ff?style=flat-square)

</div>

---

## What is InfluenceMe?

InfluenceMe is a **mobile-first marketplace** that connects **brands, creators, and agencies** for UGC (User Generated Content) campaigns — focused initially on the Colombian and Latam market.

The core value proposition is simple:

> *A brand should be able to find relevant creative talent, build a shortlist, and launch a campaign faster than doing it manually through Instagram, TikTok, or WhatsApp.*

This is not another social network. It's a **lightweight operating system for discovering and managing creative talent in campaigns.**

---

## The Problem It Solves

Today, brands in Latam find creators through:
- Manual Instagram/TikTok browsing
- WhatsApp referrals and DMs
- Spreadsheets and screenshots
- No organized workflow, no history, no structure

InfluenceMe replaces that chaos with a structured, professional flow — from discovery to active collaboration.

---

## Core User Roles

| Role | What they do |
|------|-------------|
| **Brand / Agency / Producer** | Discover creators, build shortlists, create campaigns, review proposals, manage active collaborations |
| **Creator** | Build a professional profile, discover campaigns, apply or receive invitations, manage deliverables |

---

## Key Features

### 🔍 Discovery (Brand side)
Brands browse creator profiles with visual cards showing niche, location, rate in COP, and availability. Two layout modes: immersive extended view and compact grid.

<div align="center">
<img src="assets/05-brand-discovery-extended.png" width="220" />
&nbsp;&nbsp;&nbsp;
<img src="assets/19-creator-offers.png" width="220" />
</div>

---

### ⭐ Shortlist — Professional Talent Management
Shortlist is not a "favorites" feature. It's a **professional hiring tool** — brands curate pre-selected creators per campaign, with a profile snapshot preserved at the moment of selection.

<div align="center">
<img src="assets/07-brand-shortlist.png" width="220" />
</div>

---

### 📋 Campaign Creation — 8-Step Structured Flow
Brands create campaigns through a guided 8-step wizard capturing everything a creator needs to evaluate an opportunity: product type, industry, budget in COP, deliverables, deadlines, creative guidelines, usage rights, and revision rules.

<div align="center">
<img src="assets/09-brand-create-campaign.png" width="220" />
</div>

---

### 🤝 Proposal Flow — Mutual Acceptance Model
The platform enforces a **mutual acceptance protocol**:
- Creator applies → Brand must accept
- Brand invites → Creator must accept
- Both accept → Collaboration moves to `in_progress`
- Contact details unlocked only after mutual acceptance

<div align="center">
<img src="assets/10-proposals-received.png" width="220" />
&nbsp;&nbsp;&nbsp;
<img src="assets/13-proposals-in_progress.png" width="220" />
</div>

---

### 🏁 Milestones — Collaboration Lifecycle
Active collaborations are tracked through a structured milestone system:

`Collaboration accepted` → `Campaign in progress` → `Deliverable draft` → `Brand review` → `Delivery confirmation` → `Creator payment`

<div align="center">
<img src="assets/15-milestones.png" width="220" />
</div>

---

### 📊 Brand Dashboard
Action-oriented dashboard: pending proposals, pending clarifications, draft campaigns to publish, and a live campaign summary — all in one view.

<div align="center">
<img src="assets/03-brand-dashboard.png" width="220" />
&nbsp;&nbsp;&nbsp;
<img src="assets/17-creator-private-dashboard.png" width="220" />
</div>

---

## Architecture

### Monorepo Structure

```
influenceme/
├── apps/
│   ├── mobile/          # React Native + Expo (iOS & Android)
│   └── api/             # Node.js REST API
├── packages/
│   └── shared/          # Shared TypeScript contracts, enums, types, validators
└── package.json         # pnpm workspaces
```

### Why This Structure?

The monorepo with a `shared` package is the most important architectural decision in the project. It enforces **a single source of truth** for the entire domain:

- `CampaignStatus` means exactly the same thing in the DB, the API, and the mobile app
- `CreatorNiche` enums are defined once and consumed everywhere
- API request/response shapes are typed contracts, not assumptions
- Breaking a contract in one layer immediately surfaces as a TypeScript error in the others

This eliminates an entire category of bugs common in decoupled codebases: silent field mismatches, inconsistent state names, and payload drift between teams.

---

### Domain Model

```
User
 ├── CreatorProfile
 │    ├── niches, rates (COP), availability, location
 │    ├── Portfolio (media)
 │    └── TrustSignals
 └── BrandProfile
      ├── company type, industry, location
      └── Campaigns[]
           ├── CampaignStatus: draft → ready_to_match → matching → in_progress → completed
           ├── Shortlist[] (snapshot at selection time)
           ├── Proposals[]
           │    ├── ProposalStatus: pending → connected → in_progress → archived
           │    └── Clarifications[] (structured Q&A, not chat)
           └── Deliverables[] (drafts, revisions, confirmations)
```

---

### Campaign State Machine

```
draft
  └─► ready_to_match   (brand publishes)
        └─► matching         (creator applies or brand invites)
              └─► in_progress     (mutual acceptance confirmed)
                    └─► completed
                    └─► cancelled
```

**Key rule:** A campaign moves to `in_progress` only after **both parties accept** the collaboration. Only the selected creator can see the campaign once it's in progress — it disappears from public Discovery for all others.

---

### Proposal State Machine

```
pending_brand_review   ← creator applied
pending_creator_response ← brand invited
  └─► connected        (mutual interest confirmed)
        └─► in_progress    (collaboration accepted by both)
              └─► archived
```

---

### Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Mobile | React Native + Expo | Cross-platform, fast iteration, EAS build pipeline |
| Language | TypeScript (end-to-end) | Type safety across the entire monorepo |
| Backend | Node.js | Pragmatic, matches frontend team skillset |
| ORM | Prisma | Type-safe DB queries, schema-first migrations |
| Database | PostgreSQL | Relational model fits marketplace domain perfectly |
| Monorepo | pnpm workspaces | Shared contracts without publishing packages |
| Auth | JWT + refresh tokens + OTP | Passwordless flow, no friction for Latam users |
| Design System | Custom tokens (glassmorphism, dark-first) | Differentiated visual identity per role |

---

### Key Architectural Decisions

**1. COP as the only currency**
No multi-currency complexity for beta. Simplifies UI, validation, and campaign comparability for the target market.

**2. Clarifications instead of chat**
Instead of building a full messaging system, creators can send structured clarifications with category chips before accepting a collaboration. Keeps the surface small and focused.

**3. Shortlist as snapshot**
When a brand adds a creator to a shortlist, a snapshot of the creator's profile is stored at that moment. This preserves the context even if the creator updates their rates or bio later.

**4. Contact gate**
Creator contact information (WhatsApp, email) is only unlocked after both parties have accepted the collaboration. This gives the platform organizational value even when users eventually communicate externally.

**5. Single active collaboration per campaign (beta)**
To reduce operational complexity during beta validation, each campaign supports one active collaboration at a time. This simplifies state management significantly.

---

## Auth Flow

```
Email input
  └─► OTP sent (6-digit code)
        └─► Verified
              └─► Role selection (first time: Creator / Brand)
                    └─► Intake wizard
                          └─► App
```

Google OAuth also supported. Apple login planned post-beta.

---

## Screens Overview

| Screen | Role | Description |
|--------|------|-------------|
| Login / OTP | Both | Passwordless auth via email OTP or Google |
| Role Selection | Both | Choose Creator or Brand path on first login |
| Brand Dashboard | Brand | Pending actions, proposal summary, recent campaigns |
| Discovery | Brand | Browse creators by niche, location, rate |
| Shortlist | Brand | Curated creator list per campaign |
| Create Campaign | Brand | 8-step wizard for campaign creation |
| Proposals (Received/Sent/Connected/In Progress/Archived) | Brand | Full proposal lifecycle management |
| Milestones | Brand | Active collaboration tracker |
| Creator Profile (public/private) | Both | Portfolio, niches, trust signals, pre-deliveries |
| Offers | Creator | Discover available brand campaigns |
| Highlights | Both | UGC video feed for inspiration and discovery signals |
| Trust Pulse | Creator | Availability, response time, completed campaigns |

---

## Project Status

| Area | Status |
|------|--------|
| Auth (OTP + Google) | ✅ Stable |
| Role system (Brand / Creator) | ✅ Stable |
| Creator profile + intake | ✅ Stable |
| Brand profile + intake | ✅ Stable |
| Campaign creation (8-step) | ✅ Stable |
| Discovery (Brand) | ✅ Stable |
| Shortlist | ✅ Stable |
| Proposal flow (full lifecycle) | ✅ Stable |
| Milestones + contact gate | ✅ Stable |
| Pre-deliveries (drafts) | ✅ Stable |
| Highlights (video feed) | ✅ Stable |
| Trust Pulse signals | ✅ Stable |
| Design system (dark, glassmorphism) | ✅ Stable |
| Shared contracts (monorepo) | ✅ Stable |
| Deploy (Expo EAS + cloud backend) | 🔄 In progress |
| Realistic seed data | 🔄 In progress |

---

## Why This Project Exists

This is a personal project built to validate a real market pain point in Latam — and to apply enterprise-grade engineering discipline to a product problem I believe is worth solving.

Every architectural decision was made with scalability, domain clarity, and maintainability in mind — not just to ship screens.

---

## License

This repository is a **showcase only**. No source code is published here.

The product, codebase, and all related intellectual property are proprietary.

© 2026 Daniel Marcovich. All rights reserved.

---

<div align="center">
  <strong>Built by <a href="https://linkedin.com/in/daniel-m-rincon">Daniel Marcovich</a></strong><br/>
  <sub>Senior Software Engineer · React Native · TypeScript · Node.js · Enterprise Architecture</sub>
</div>
