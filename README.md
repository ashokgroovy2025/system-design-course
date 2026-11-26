<div align="center">

<img src="groovy-logo.svg" alt="Groovy" height="48" />

# System Design, step by step

**A free, interactive system design course. Every idea is an animated diagram you step through.**

52 lessons · 9 modules · 587 animated steps · Practice questions · Design Lab · Cheatsheets

[**Open the course →**](https://ashokgroovy2025.github.io/system-design-course/)

<img src="docs/hero.png" alt="Course home page: hero, stats and the module list" width="900" />

</div>

---

## Why this course

Most system design material is a wall of text and a static box diagram. Here you **watch the system change**. Each lesson starts with a simple setup, then adds a problem: traffic spikes, a server dies, a cache key expires, a payment call times out. You step through the fix one change at a time while live metrics (latency, error rate, cost, hit ratio) update next to the diagram.

<div align="center">
<img src="docs/demo.gif" alt="Stepping through the Load Balancing lesson" width="820" />
</div>

## Features

- **Animated, step-through diagrams.** Requests, responses, retries and failures move across an isometric canvas. Go back and forth with the arrow keys.
- **Key metrics on every step.** See p95 latency, errors, throughput and more change as the design evolves.
- **9 modules, 52 lessons.** From how a request travels to complete designs for payments, video, ride-hailing and a web crawler.
- **Practice.** Napkin-math questions with a short explanation for every answer.
- **Design Lab.** Read a brief, pick your components, and get told exactly why a choice is overkill or risky.
- **Cheatsheets.** Latency numbers, availability tables, capacity rules of thumb and a glossary.
- **Light and dark mode**, progress saved in your browser, works on phones and tablets.
- **No sign-up, no tracking, no backend.** It is a static site.

<div align="center">
<img src="docs/lesson-dark.png" alt="Ride-hailing lesson in dark mode" width="820" />
</div>

## What you will learn

| # | Module | Lessons |
|---|---|---|
| 01 | **Foundations** | How a Request Travels · Latency & Throughput · Napkin Math |
| 02 | **Scaling** | Vertical vs Horizontal · Load Balancing · Stateless Services · Caching · Content Delivery · Distributed Caching |
| 03 | **Data & Storage** | SQL vs NoSQL · Indexes · Search & Inverted Indexes · Storage Engines · Bloom Filters & Sketches · Replication · Sharding · Consistent Hashing · Unique IDs at Scale · CAP & Consistency · Consensus & Leaders · Transactions & Isolation · Files & Media |
| 04 | **Communication** | REST, RPC & GraphQL · API Gateways & Reverse Proxies · Message Queues · Pub/Sub & Events · Idempotency & Exactly-once · Real-time Updates |
| 05 | **Reliability** | Redundancy & Failover · Multi-region & Geo-replication · Rate Limiting · Timeouts & Retries · Observability |
| 06 | **Architecture** | Monolith vs Microservices · Service Discovery · Sagas & Distributed Tx · Event Sourcing & CQRS · Batch & Stream Processing |
| 07 | **Security** | Authentication · Authorization · Encryption & Secrets |
| 08 | **Shipping** | Testing · CI/CD & Deployments |
| 09 | **Whole Systems** | HLD & LLD · URL Shortener · News Feed · Chat · Notifications · Payments · Video Streaming · Ride-hailing · Web Crawler |

Good for interview prep, for engineers moving into backend or platform work, and for anyone who learns better by seeing things move.

## Run it locally

The site is plain static files, so any static server works:

```sh
git clone https://github.com/ashokgroovy2025/system-design-course.git
cd system-design-course
python3 -m http.server 8000
# open http://localhost:8000
```

All links are relative, so it runs at the domain root or under a sub-path (as on GitHub Pages) without changes.

## Deploy

Pushing to `main` publishes the site with GitHub Pages through [`.github/workflows/pages.yml`](.github/workflows/pages.yml). In the repository settings, set **Pages → Source** to **GitHub Actions**.

## Contributing

Feedback is very welcome:

- **Found a mistake** in a number, a diagram or an explanation? [Open an issue](https://github.com/ashokgroovy2025/system-design-course/issues) with the lesson name and step.
- **Want a topic covered?** Open an issue tagged `lesson idea` and describe the problem it should teach.
- **Practice questions and Design Lab briefs** are the easiest place to start. Suggest one in an issue with the question, the options, the answer and a one-line explanation.

Please keep explanations plain, give real numbers where you can, and say when something is a rough estimate.

## Acknowledgements

The interactive diagram engine and the original course this edition is built on were created by **Dilum Sanjaya** and are used with his permission. This edition adds Groovy branding, extra lessons (API gateways, distributed caching, search, probabilistic data structures, idempotency, multi-region, event sourcing and five whole-system designs), plus the Practice, Design Lab and Cheatsheets pages.

## Licence

Copyright © 2026 Ashok Sachdev (Groovy). All rights reserved; portions © Dilum Sanjaya, used with permission. See [LICENSE](LICENSE).
You are welcome to use the hosted course for learning. Please do not republish the code or content without permission.

<div align="center">

**If this helped you, a ⭐ helps other learners find it.**

Made by **Ashok Sachdev** · Groovy

</div>
