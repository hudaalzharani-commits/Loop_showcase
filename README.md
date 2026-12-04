<p align="center">
  <img src="./assets/loop-banner.png" alt="LOOP: find your hackathon team, build it, win it together" width="100%" />
</p>

# LOOP

**Find your hackathon team. Build it. Win it together.**

> iPhone app · Arabic-first · Saudi hackathons and student builders · Product & systems case study

[![Website](https://img.shields.io/badge/Website-loopbuilders.app-801C42?style=for-the-badge)](https://loopbuilders.app)
[![Status](https://img.shields.io/badge/Status-Live_on_the_App_Store-D8C3A5?style=for-the-badge)](#status)
[![Documentation](https://img.shields.io/badge/Docs-Case_Study-02050F?style=for-the-badge)](./docs/README.md)

---

## Overview

**LOOP** is the hackathon app for students and builders in Saudi Arabia: find the hackathons that are open, find the people who complete your team, and build the project together until the results.

Most hackathon teams are formed in noisy group chats and fall apart before the work starts. LOOP turns the whole journey into one product: open seats per role, a team group with tasks and a deadline clock, and moments that celebrate the team, from "our team is complete" to "we won".

This repository is a **public showcase**. It documents product thinking, system design, and decisions — not the source code.

---

## Status

| | |
|---|---|
| **Platform** | iPhone (iOS). Android is planned after the iPhone launch |
| **Stage** | Live on the App Store (Saudi Arabia, December 2026), weekly over-the-air updates |
| **Language** | Arabic-first (Saudi dialect), full English mode |
| **Website** | [loopbuilders.app](https://loopbuilders.app): links, legal pages, and the team's admin |

---

## Problem

- Community exists across many chats, but **finding the right person is luck**
- Hackathon recruiting is **noisy and capacity-blind**: "need a designer this weekend" gets lost
- Profiles are thin, so it's **hard to trust skills and commitment**
- A "match" usually **dies before any work starts**

The issue is rarely a lack of people. It's how discovery and teaming are productized.

---

## Solution

1. **Find a hackathon**: open Saudi hackathons in one place, with deadlines and links
2. **Find your team**: teams show the exact roles they still need, or you post what your team is missing
3. **Team up**: join requests, and a "team complete" moment when every seat is filled
4. **Build together**: a team group with chat, live voice, a shared whiteboard, tasks with owners, and a live countdown to the deadline
5. **Finish and win**: a "project done" moment, then the team reports its win and every member gets a trophy on their profile

> *"The real problem wasn't finding developers. It was turning interest into teams that ship."*

---

## Key Features

| Feature | What it does |
|---------|--------------|
| **Hackathons** | Open Saudi hackathons with filters (open now, closing soon, upcoming); new ones are found daily and approved by staff before they appear |
| **Hackathon teams** | Team listings with open seats per role, join requests, "post what your team needs" |
| **Team groups** | Chat, **live voice**, shared **whiteboard**, **tasks** with owners, and a **deadline countdown** behind the chat |
| **Moments** | Full-screen moments for "team complete", "project done" and "we won", each with a share link and a preview card |
| **Trophies** | Teams report a win with the project name and a one-line summary; staff confirm it, and each member gets a trophy on their profile |
| **Today** | Home shows your open team tasks and live sessions |
| **Sessions** | Work rooms with chat, whiteboard, tasks, time left, and a share link (private rooms are join-by-link) |
| **Profiles** | Projects, verified GitHub with real activity, a streak flame from real work (like GitHub commits), badges and trophies |
| **Discover and partners** | Match cards with fit % and "why you fit", requests, private chat with replies, voice notes and GIFs |
| **Share links that spread** | Every profile, team, hackathon and win has a link with a ready message and a "The Loop Times" preview card |
| **Safety** | Automatic text and image filter, report and block everywhere, 24h review promise, account deletion |
| **Admin** | Users, reports, hackathon approvals, win reports, support, error logs and pilot metrics |

Details: [Feature Overview](./docs/feature-overview.md)

---

## Product Flow

```mermaid
flowchart LR
    A["Open hackathon"] --> B["Find a team<br/>(open seats per role)"]
    B --> C{"Accepted?"}
    C -->|Yes| D["Team complete"]
    C -->|No| B
    D --> E["Team group<br/>tasks · voice · whiteboard · countdown"]
    E --> F["Project done"]
    F --> G["We won: trophy on every profile"]
```

**Pipeline:** `Hackathon → Team → Build → Finish → Win`

More: [Discovery & Matching](./architecture/discovery-and-matching.md) · [Hackathon Team Lifecycle](./architecture/hackathon-team-lifecycle.md)

---

## System Architecture

```mermaid
flowchart TB
    APP["iPhone app<br/>Expo · React Native"] --> API["API<br/>Node.js · Express · TypeScript"]
    ADMIN["Web admin + links<br/>React · Vite"] --> API
    API --> DB["PostgreSQL · Prisma"]
    APP --> RT["Realtime (chat, presence)"]
    APP --> VOICE["LiveKit (live voice)"]
    API --> PUSH["Push notifications"]
    EAS["EAS Build + Update"] --> APP
```

| Layer | Technologies |
|-------|--------------|
| iPhone app | Expo, React Native, Expo Router, LiveKit, Sign in with Apple / Google / GitHub |
| Delivery | EAS Build → App Store · EAS Update: every change goes to a preview channel on a TestFlight build first, then is promoted to everyone |
| API | Node.js, Express, TypeScript, Prisma |
| Data & realtime | PostgreSQL (Supabase), Supabase Realtime |
| Web | React, Vite, Tailwind (links, legal pages, staff admin) |
| Hosting | Railway (API) · Vercel (web) · Supabase (data) |

More: [System Architecture Overview](./architecture/system-architecture-overview.md)

---

## How Success Is Measured

LOOP doesn't count sign-ups as success. The admin tracks:

| Metric | Why |
|--------|-----|
| **Teams that finish a project** (north star) | A team only counts if it actually builds and ships |
| Teams completed | Do open seats get filled |
| Week-1 return | Do people find a reason to come back |
| Weekly active teams | Teams working together this week (tasks, chat, voice) |
| New members from shared links | Is growth coming from people sharing LOOP |
| Report response time | Is the community safe (24h promise) |

---

## Engineering Quality

- **2,800+ automated tests** across API, web and app (including screen tests for the iPhone app)
- CI gates: type checks, lint, **Arabic coverage** (every UI string must have Arabic), dependency audit, a blocking secret scan
- Own crash and error reporting into the admin, with alerts to the founder
- Arabic and right-to-left handled on purpose, including mixed Arabic/English share messages
- Privacy by design: matching runs on LOOP's own servers, shared-link analytics keep only the *kind* of link

---

## Screenshots

From the iPhone app in Arabic (test accounts).

<table>
  <tr>
    <td align="center"><img src="./screenshots/01-home.jpg" width="240" alt="Home" /><br/><sub>Home</sub></td>
    <td align="center"><img src="./screenshots/02-hackathons.jpg" width="240" alt="Open hackathons" /><br/><sub>Open hackathons</sub></td>
    <td align="center"><img src="./screenshots/03-post-what-you-need.jpg" width="240" alt="Post what your team needs" /><br/><sub>Post what your team needs</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./screenshots/04-partner-request.jpg" width="240" alt="A partner request" /><br/><sub>A partner request</sub></td>
    <td align="center"><img src="./screenshots/05-team-complete.jpg" width="240" alt="Team complete moment" /><br/><sub>Team complete</sub></td>
    <td align="center"><img src="./screenshots/06-project-done.jpg" width="240" alt="Project done moment" /><br/><sub>Project done</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./screenshots/07-win-moment.jpg" width="240" alt="Win moment with The Loop Times poster" /><br/><sub>We won</sub></td>
    <td align="center"><img src="./screenshots/08-profile.jpg" width="240" alt="Profile with streak and badges" /><br/><sub>Profile: streak and badges</sub></td>
    <td align="center"><img src="./screenshots/09-github-verified.jpg" width="240" alt="Verified GitHub" /><br/><sub>Verified GitHub</sub></td>
  </tr>
</table>

---

## Why The Source Code Is Private

| Reason | Explanation |
|--------|-------------|
| **Product integrity** | Matching, safety and team flows are documented without exposing the implementation |
| **Security** | Keys, configuration and infrastructure details stay private |
| **Review focus** | Reviewers can evaluate the thinking without cloning a codebase |

Source access is available on request for authorized reviewers.

---

## Repository Structure

```text
Loop_showcase/
├── README.md
├── assets/
├── architecture/
│   ├── system-architecture-overview.md
│   ├── discovery-and-matching.md
│   └── hackathon-team-lifecycle.md
├── docs/
│   ├── README.md
│   ├── product-context.md
│   ├── feature-overview.md
│   ├── before-vs-with-loop.md
│   └── glossary.md
└── screenshots/
```

---

## Author

**Huda Mohammed AL Zahrani**
Founder of LOOP · Product Builder · TPM · Systems Thinker

- GitHub: [@hudaalzharani-commits](https://github.com/hudaalzharani-commits)
- LOOP: [loopbuilders.app](https://loopbuilders.app)

---

## License & Usage

This showcase documentation is provided for review purposes. The LOOP implementation and related intellectual property remain private unless agreed otherwise in writing.
