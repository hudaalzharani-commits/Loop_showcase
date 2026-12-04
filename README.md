<p align="center">
  <img src="./assets/loop-banner.png" alt="LOOP: find your hackathon team, build it, win it together" width="100%" />
</p>

<p align="center">
  <a href="https://loopbuilders.app">Website</a> ·
  <a href="https://apps.apple.com/sa/app/id6838588653">App Store</a> ·
  <a href="./docs/README.md">Documentation</a>
</p>

---

## Product Overview

LOOP is the hackathon app for students and builders in Saudi Arabia. It brings open hackathons, team formation and the work itself into one product: find a hackathon, fill the roles your team is missing, and build the project together until the results.

| | |
|---|---|
| **Platform** | iPhone (iOS) |
| **Availability** | App Store, Saudi Arabia |
| **Language** | Arabic-first (Saudi dialect), full English mode |

---

## Problem & Solution

Hackathon teams are usually formed in crowded group chats. The right person is found by luck, open roles get lost in the noise, and many teams fall apart before any work starts.

LOOP treats the whole journey as one product:

- **Discovery**: open Saudi hackathons in one place, with deadlines and links
- **Team formation**: teams list the exact roles they still need; anyone can post what their team is missing
- **Execution**: every team gets a shared workspace with chat, live voice, a whiteboard, tasks with owners, and a deadline countdown
- **Recognition**: moments for a complete team and a finished project, and verified trophies for teams that place

---

## Product Flow

```mermaid
flowchart TB
    A["Open hackathon"] --> B["Find a team or<br/>post open roles"]
    B --> C{"Request<br/>accepted?"}
    C -->|No| B
    C -->|Yes| D["Team complete"]
    D --> E["Team workspace<br/>tasks · voice · whiteboard · countdown"]
    E --> F["Project done"]
    F --> G{"Placed at the<br/>hackathon?"}
    G -->|No| H["Share the project<br/>join the next hackathon"]
    G -->|Yes| I["Team reports the win"]
    I --> J{"Verified<br/>by staff?"}
    J -->|Yes| K["Trophy on each<br/>member's profile"]
    J -->|No| H

    classDef step fill:#050B1C,stroke:#D8C3A5,color:#FFFFFF
    classDef decision fill:#050B1C,stroke:#801C42,color:#FFFFFF
    class A,B,D,E,F,H,I,K step
    class C,G,J decision
```

A finished project is the goal for every team. A win and its trophy are outcomes for the teams that place, recorded only after staff verify them.

More: [Hackathon Team Lifecycle](./architecture/hackathon-team-lifecycle.md) · [Discovery & Matching](./architecture/discovery-and-matching.md)

---

## Key Features

| Capability | What it does |
|------------|--------------|
| **Hackathons** | Open Saudi hackathons with an "All" view and a "Closing soon" filter; new listings are found daily and approved by staff before they appear |
| **Team formation** | Team listings with open seats per role, join requests, and posts for the roles a team is missing |
| **Team workspace** | Group chat, live voice, a shared whiteboard, tasks with owners, and a countdown to the team's deadline |
| **Moments and trophies** | Full-screen moments for "team complete", "project done" and "we won"; verified wins become trophies on each member's profile |
| **Profiles** | Projects, verified GitHub activity, a streak based on real work such as GitHub commits, badges and trophies |
| **Sharing** | Every profile, team, hackathon and win has a link with a ready message and a preview card |
| **Safety** | Automatic text and image filtering, report and block across the app, account deletion |

Full list: [Feature Overview](./docs/feature-overview.md)

---

## System Architecture

```mermaid
flowchart TB
    APP["iPhone app<br/>Expo · React Native"] --> API["API<br/>Node.js · Express · TypeScript"]
    WEB["Web: links, legal pages, staff admin<br/>React · Vite"] --> API
    API --> DB["PostgreSQL · Prisma"]
    APP --> RT["Realtime<br/>chat · presence · whiteboard"]
    APP --> VOICE["LiveKit<br/>live voice"]
    API --> PUSH["Push notifications"]
    EAS["EAS Build + Update"] --> APP

    classDef box fill:#050B1C,stroke:#D8C3A5,color:#FFFFFF
    class APP,API,WEB,DB,RT,VOICE,PUSH,EAS box
```

| Layer | Technologies |
|-------|--------------|
| iPhone app | Expo, React Native, Expo Router, LiveKit, Sign in with Apple, Google and GitHub |
| API | Node.js, Express, TypeScript, Prisma |
| Data and realtime | PostgreSQL (Supabase), Supabase Realtime |
| Web | React, Vite, Tailwind |
| Hosting | Railway (API), Vercel (web), Supabase (data) |
| Delivery | EAS Build to the App Store, EAS Update for over-the-air releases |

More: [System Architecture Overview](./architecture/system-architecture-overview.md)

---

## Engineering Quality

- **Automated tests**: 2,800+ across the API, web and iPhone app, including screen tests for the app
- **CI quality gates**: type checks, lint, unit and screen tests, a dependency audit, and a blocking secret scan on every push
- **Arabic and right-to-left**: every UI string is checked for an Arabic translation in tests; layouts and mixed Arabic and English share messages are handled on purpose
- **Security**: private realtime channels with server-side access checks, encrypted third-party tokens, and automatic content filtering
- **Error monitoring**: in-house crash and error reporting into the staff admin, with alerts to the founder
- **Release management**: every app change ships first to a preview channel on a TestFlight build, and is promoted to all users once tested
- **Privacy**: matching runs on LOOP's own servers, no user data is sent to AI services, and shared-link analytics keep only the kind of link

---

## Success Metrics

| Metric | Why it matters |
|--------|----------------|
| **Teams that finish a project** (north star) | A team only counts if it builds and ships |
| Teams completed | Open seats are being filled |
| Week-1 return | People find a reason to come back |
| Weekly active teams | Teams working together this week through tasks, chat or voice |
| New members from shared links | Growth comes from people sharing LOOP |
| Report response time | The community stays safe |

---

## Product Experience

From the iPhone app in Arabic. Other members, team names and the hackathon win shown are test data; Profile and Verified GitHub show the founder's own profile.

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
    <td align="center"><img src="./screenshots/07-win-moment.jpg" width="240" alt="Win moment" /><br/><sub>We won</sub></td>
    <td align="center"><img src="./screenshots/08-profile.jpg" width="240" alt="Profile with streak and badges" /><br/><sub>Profile</sub></td>
    <td align="center"><img src="./screenshots/09-github-verified.jpg" width="240" alt="Verified GitHub" /><br/><sub>Verified GitHub</sub></td>
  </tr>
</table>

---

## Founder

**Huda Mohammed AL Zahrani**
Founder of LOOP · Product Builder · Creative Technologist

- GitHub: [@hudaalzharani-commits](https://github.com/hudaalzharani-commits)
- LOOP: [loopbuilders.app](https://loopbuilders.app)

---

## License & Usage

This repository is a public product showcase. LOOP's production implementation remains proprietary, and the related intellectual property belongs to its owner.
