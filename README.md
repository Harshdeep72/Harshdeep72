<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner.svg" alt="Harshdeep72 — builds it, breaks it in the lab, writes it down" width="100%" />
</picture>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1100&color=34D399&center=true&vCenter=true&width=640&lines=scraping+reddit+at+scale+without+a+ban;hardening+windows+one+.bat+at+a+time;then+writing+down+what+broke" alt="typing tagline" />
</a>

<img src="https://komarev.com/ghpvc/?username=Harshdeep72&label=PROFILE+VIEWS&style=for-the-badge&color=047857" alt="profile views" />
<img src="https://img.shields.io/github/followers/Harshdeep72?label=FOLLOWERS&style=for-the-badge&color=047857&labelColor=0b1220" alt="followers" />
<img src="https://img.shields.io/badge/STATUS-BUILDS%20IN%20PUBLIC-38bdf8?style=for-the-badge&labelColor=0b1220" alt="status" />

[**about**](#about) &nbsp;·&nbsp; [**stack**](#stack) &nbsp;·&nbsp; [**projects**](#projects) &nbsp;·&nbsp; [**pipeline**](#pipeline) &nbsp;·&nbsp; [**signal**](#signal)

</div>

<br />

## about

Most of what's here started as a problem I hit and refused to work around. A proctored
exam app that wouldn't run on Arch. A school network that wouldn't stay locked down.
A scraper that got banned after 40 requests. I build the fix, use it, then write the
README that I wish had existed when I started — architecture, failure modes, and the
bits that broke twice.

<table>
<tr>
<td width="50%" valign="top">

**Currently**<br />
Shipping `outpostV2` — a Discord bot, API and admin dashboard for Reddit microtasks
that has to survive 1000+ accounts in flight.

**Operating rule**<br />
If it isn't documented, it isn't finished.

</td>
<td width="50%" valign="top">

```yaml
handle:    Harshdeep72
since:     2023
mode:      build → break → document
toolshed:  python · typescript · linux · .bat
lab:       parrot os · virtualbox · esp32
```

</td>
</tr>
</table>

---

## stack

<div align="center">

<sub>**LANGUAGES & WEB**</sub>

![Python](https://img.shields.io/badge/Python-0b1220?style=flat-square&logo=python&logoColor=34d399)
![TypeScript](https://img.shields.io/badge/TypeScript-0b1220?style=flat-square&logo=typescript&logoColor=34d399)
![JavaScript](https://img.shields.io/badge/JavaScript-0b1220?style=flat-square&logo=javascript&logoColor=34d399)
![HTML](https://img.shields.io/badge/HTML-0b1220?style=flat-square&logo=html5&logoColor=38bdf8)
![Shell](https://img.shields.io/badge/Shell-0b1220?style=flat-square&logo=gnubash&logoColor=38bdf8)
![Batch](https://img.shields.io/badge/Batchfile-0b1220?style=flat-square&logo=windows&logoColor=38bdf8)

<sub>**BUILD & RUN**</sub>

![Node.js](https://img.shields.io/badge/Node.js-0b1220?style=flat-square&logo=nodedotjs&logoColor=34d399)
![React](https://img.shields.io/badge/React-0b1220?style=flat-square&logo=react&logoColor=34d399)
![Next.js](https://img.shields.io/badge/Next.js-0b1220?style=flat-square&logo=nextdotjs&logoColor=34d399)
![Vite](https://img.shields.io/badge/Vite-0b1220?style=flat-square&logo=vite&logoColor=34d399)
![Express](https://img.shields.io/badge/Express-0b1220?style=flat-square&logo=express&logoColor=38bdf8)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0b1220?style=flat-square&logo=postgresql&logoColor=38bdf8)
![Docker](https://img.shields.io/badge/Docker-0b1220?style=flat-square&logo=docker&logoColor=38bdf8)
![Fly.io](https://img.shields.io/badge/Fly.io-0b1220?style=flat-square&logo=flydotio&logoColor=38bdf8)

<sub>**SECURITY & LAB**</sub>

![Arch Linux](https://img.shields.io/badge/Arch%20%2F%20AUR-0b1220?style=flat-square&logo=archlinux&logoColor=34d399)
![Parrot OS](https://img.shields.io/badge/Parrot%20OS-0b1220?style=flat-square&logo=linux&logoColor=34d399)
![Wireshark](https://img.shields.io/badge/PCAP%20%2F%20Wireshark-0b1220?style=flat-square&logo=wireshark&logoColor=34d399)
![VirtualBox](https://img.shields.io/badge/VirtualBox-0b1220?style=flat-square&logo=virtualbox&logoColor=38bdf8)
![ESP32](https://img.shields.io/badge/ESP32-0b1220?style=flat-square&logo=espressif&logoColor=38bdf8)

</div>

---

## projects

**systems & security**

| project | what it is | built with |
| :-- | :-- | :-- |
| **[codetantra-sea](https://github.com/Harshdeep72/codetantra-sea)** | Arch Linux `PKGBUILD` and deployment suite for the CodeTantra Secure Exam App — maps the official Debian release onto Arch paths, patches the TLS cert handling that breaks the proctoring engine, and ships as a clean AUR package. | `Shell` `Arch` |
| **[automated-endpoint-hardening](https://github.com/Harshdeep72/automated-endpoint-hardening)** | Windows endpoint hardening suite — SSID whitelisting, ad-hoc network blocking, policy enforcement, and a rollback script so a bad policy never leaves a machine stranded. | `Batchfile` |
| **[SYN-Flood-Lab](https://github.com/Harshdeep72/SYN-Flood-Lab)** | SYN flood DoS simulation in a controlled Parrot OS lab over VirtualBox host-only networking, with the packet capture and forensic read-through of what actually happened on the wire. | `Lab` `PCAP` |
| **[network-plus-garden](https://github.com/Harshdeep72/network-plus-garden)** | CyberNet — a CompTIA Network+ (N10-009) digital garden: 257 notes, a knowledge graph between concepts, practice quiz and study timer. | `TypeScript` `React` |

**tooling & bots**

| project | what it is | built with |
| :-- | :-- | :-- |
| **[outpostV2](https://github.com/Harshdeep72/outpostV2)** | Reddit microtasks platform in one pnpm monorepo — discord.js v14 bot, Express 5 API, React 19 admin dashboard, Drizzle ORM on Postgres (Neon), Python `curl_cffi` validation pipeline, proxy pools and background schedulers. | `TypeScript` `Node` |
| **[checker](https://github.com/Harshdeep72/checker)** | Reddit stealth checker built to track 1,000+ accounts, posts and comments without getting rate-limited — virtualized React UI, queue runner, per-item status instead of one bulk `Promise.all`. | `React` `Vite` |
| **[reddit-inspector](https://github.com/Harshdeep72/reddit-inspector)** | Bulk audit system for Reddit content status and author verification states, with layered scrape-bypass, database integrations and a full architecture manual. | `Python` |
| **[redditapi](https://github.com/Harshdeep72/redditapi)** | RedditOSINT API packaged and deployed as a Docker service. | `Python` `Docker` |

**smaller things**

<table>
<tr>
<td width="50%" valign="top">

**[music-bot](https://github.com/Harshdeep72/music-bot)**<br />
<sub>discord.py music bot, cogs + fly.io deploy</sub>

**[Music-app](https://github.com/Harshdeep72/Music-app)**<br />
<sub>Next.js player</sub>

**[esp32](https://github.com/Harshdeep72/esp32)**<br />
<sub>captive-portal login page</sub>

</td>
<td width="50%" valign="top">

**[portfolio](https://github.com/Harshdeep72/portfolio)** · **[portfoliov2](https://github.com/Harshdeep72/portfoliov2)**<br />
<sub>Next.js and Vite/React portfolio builds</sub>

**[CMS](https://github.com/Harshdeep72/CMS)**<br />
<sub>Python CLI contact manager</sub>

</td>
</tr>
</table>

---

## pipeline

<img src="assets/flow.svg" alt="OSINT collection pipeline: fetch → validate → store → serve" width="100%" />

The part that took the most rewrites wasn't the scraping, it was staying alive while
doing it: rotate identities, validate before you spend a request, dedupe before you
write, and never let a queue grow faster than it drains.

---

## signal

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Harshdeep72&show_icons=true&count_private=true&include_all_commits=true&hide_rank=true&hide_border=true&bg_color=0D1117&title_color=34D399&icon_color=38BDF8&text_color=94A3B8&v=3" alt="github stats" height="168" />
<img src="https://streak-stats.demolab.com?user=Harshdeep72&hide_border=true&background=0D1117&ring=34D399&fire=38BDF8&currStreakLabel=6EE7B7&sideLabels=94A3B8&dates=475569&currStreakNum=E2E8F0&sideNums=E2E8F0" alt="streak" height="168" />

<br />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Harshdeep72&layout=compact&langs_count=8&hide_border=true&bg_color=0D1117&title_color=34D399&text_color=94A3B8&v=3" alt="top languages" height="168" />

<br />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Harshdeep72&theme=tokyonight" alt="profile summary" width="98%" />

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Harshdeep72/Harshdeep72/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Harshdeep72/Harshdeep72/output/github-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/Harshdeep72/Harshdeep72/output/github-snake.svg" width="100%" />
</picture>

</div>

<br />

<div align="center">

<sub>`build → break → document`</sub>

<sub>the lab notes are the deliverable.</sub>

</div>
