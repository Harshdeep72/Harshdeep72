<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner.svg" alt="Harshdeep72 — builds it, breaks it in the lab, writes it down" width="100%" />
</picture>

[**how I work**](#how-i-work) &nbsp;·&nbsp; [**shipping log**](#shipping-log) &nbsp;·&nbsp; [**projects**](#projects) &nbsp;·&nbsp; [**pipeline**](#pipeline) &nbsp;·&nbsp; [**toolkit**](#toolkit) &nbsp;·&nbsp; [**numbers**](#numbers)

</div>

<br />

## how I work

Most repos here started as something that annoyed me enough to fix.

A proctored exam client that wouldn't install on Arch. A school network that ignored every
lockdown I tried to apply. A scraper that got banned after forty requests. I build the
thing, run it myself, then write down the part that broke twice — the proxy rotation, the
rate-limit ceiling, the TLS interceptor that kills the proctoring engine on first boot.

The READMEs here are longer than usual on purpose. If you're the next person hitting the
same wall, I'd rather you skip my mistakes than repeat them.

---

## shipping log

| when | what landed |
| :-- | :-- |
| 2025-03 | **[Music-app](https://github.com/Harshdeep72/Music-app)** — Next.js music player. First repo on this account. |
| 2025-07 → 11 | **[esp32](https://github.com/Harshdeep72/esp32)** captive-portal login page, then **[CMS](https://github.com/Harshdeep72/CMS)** — a Python contact manager written to learn CLI design properly. |
| 2025-12 | **[SYN-Flood-Lab](https://github.com/Harshdeep72/SYN-Flood-Lab)** — first controlled lab: SYN flood between Parrot OS guests over host-only networking, packet capture and forensic read-through. |
| 2026-03 | **[portfolio](https://github.com/Harshdeep72/portfolio)** → **[portfoliov2](https://github.com/Harshdeep72/portfoliov2)**, plus **[music-bot](https://github.com/Harshdeep72/music-bot)** (discord.py, Docker, fly.io). |
| 2026-05 | **[network-plus-garden](https://github.com/Harshdeep72/network-plus-garden)** — 257 Network+ notes with a knowledge graph, quiz and study timer. Then **[outpost](https://github.com/Harshdeep72/outpost)** → **[outpostV2](https://github.com/Harshdeep72/outpostV2)**. |
| 2026-06 | Reddit/OSINT run: **[redditapi](https://github.com/Harshdeep72/redditapi)**, **[checker](https://github.com/Harshdeep72/checker)**, **[reddit-inspector](https://github.com/Harshdeep72/reddit-inspector)**. |
| 2026-07 | **[automated-endpoint-hardening](https://github.com/Harshdeep72/automated-endpoint-hardening)** and **[codetantra-sea](https://github.com/Harshdeep72/codetantra-sea)** — the two that started as "this doesn't work on my machine". |

---

## projects

**systems & security**

| project | what it is | built with |
| :-- | :-- | :-- |
| **[codetantra-sea](https://github.com/Harshdeep72/codetantra-sea)** | Arch Linux `PKGBUILD` and deployment suite for the CodeTantra Secure Exam App — maps the official Debian release onto Arch paths, patches the TLS cert handling that breaks the proctoring engine, ships AUR-ready. | `Shell` `Arch` |
| **[automated-endpoint-hardening](https://github.com/Harshdeep72/automated-endpoint-hardening)** | Windows endpoint hardening suite — SSID whitelisting, ad-hoc network blocking, policy enforcement, and a rollback script so a bad policy never strands a machine. | `Batchfile` |
| **[SYN-Flood-Lab](https://github.com/Harshdeep72/SYN-Flood-Lab)** | SYN flood DoS simulation on Parrot OS over VirtualBox host-only networking, with packet capture and the forensic read-through of the wire. | `Lab` `PCAP` |
| **[network-plus-garden](https://github.com/Harshdeep72/network-plus-garden)** | CyberNet — CompTIA Network+ (N10-009) digital garden: 257 notes, a knowledge graph between concepts, practice quiz and study timer. | `TypeScript` `React` |

**tooling & bots**

| project | what it is | built with |
| :-- | :-- | :-- |
| **[outpostV2](https://github.com/Harshdeep72/outpostV2)** | Reddit microtasks platform in one pnpm monorepo — discord.js v14 bot, Express 5 API, React 19 admin dashboard, Drizzle ORM on Postgres (Neon), Python `curl_cffi` validation pipeline, proxy pools, background schedulers. | `TypeScript` `Node` |
| **[checker](https://github.com/Harshdeep72/checker)** | Reddit stealth checker for 1,000+ accounts, posts and comments without rate-limit lockout — virtualized React UI, queue runner, per-item status instead of one bulk `Promise.all`. | `React` `Vite` |
| **[reddit-inspector](https://github.com/Harshdeep72/reddit-inspector)** | Bulk audit of Reddit content status and author verification states — layered scrape bypass, database integrations, full architecture manual with mermaid diagrams. | `Python` |
| **[redditapi](https://github.com/Harshdeep72/redditapi)** | RedditOSINT API packaged and deployed as a Docker service. | `Python` `Docker` |

<sub>smaller: [music-bot](https://github.com/Harshdeep72/music-bot) · [Music-app](https://github.com/Harshdeep72/Music-app) · [esp32](https://github.com/Harshdeep72/esp32) · [portfolio](https://github.com/Harshdeep72/portfolio) · [portfoliov2](https://github.com/Harshdeep72/portfoliov2) · [CMS](https://github.com/Harshdeep72/CMS)</sub>

---

## pipeline

<img src="assets/flow.svg" alt="OSINT collection pipeline: fetch → validate → store → serve" width="100%" />

The scraping wasn't the hard part — staying alive while doing it was. Rotate identities,
validate before you spend a request, dedupe before you write, and never let the queue
grow faster than it drains.

---

## toolkit

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,typescript,javascript,react,nextjs,nodejs,docker,linux&theme=dark" />
  <img src="https://skillicons.dev/icons?i=python,typescript,javascript,react,nextjs,nodejs,docker,linux&theme=light" alt="python, typescript, javascript, react, nextjs, nodejs, docker, linux" />
</picture>

**Also in the shed** — pnpm monorepos, Vite, Express 5, Drizzle ORM, PostgreSQL (Neon),
Fly.io, Arch packaging (AUR), Parrot OS, VirtualBox, Wireshark/PCAP, ESP32

---

## numbers

<div align="center">

<img src="https://streak-stats.demolab.com?user=Harshdeep72&hide_border=true&background=0D1117&ring=34D399&fire=38BDF8&currStreakLabel=6EE7B7&sideLabels=94A3B8&dates=475569&currStreakNum=E2E8F0&sideNums=E2E8F0" alt="streak" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Harshdeep72&layout=compact&langs_count=8&hide_border=true&bg_color=0D1117&title_color=34D399&text_color=94A3B8&v=4" alt="top languages" height="165" />

<br />

<img src="https://raw.githubusercontent.com/Harshdeep72/Harshdeep72/main/profile-3d-contrib/profile-night-rainbow.svg" alt="3D contribution calendar" width="98%" />

</div>

---

<div align="center">

<sub>the banner, the flow diagram and the boot log are hand-built SVG in `assets/` — no generator, no template.</sub>
<sub>the 3D contribution calendar is rebuilt nightly by a workflow; everything else is mine.</sub>

</div>
