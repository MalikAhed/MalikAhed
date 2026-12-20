<h1 align="center">Malik Abuallatta</h1>

<p align="center"><strong>Full-stack developer · Computer engineering student</strong></p>

<table align="center">
  <tr>
    <td align="center"><a href="https://malikahed.github.io/portfolio/"><img src="https://api.iconify.design/mdi/account.svg?color=%237C3AED" width="28" height="28" alt="Portfolio" /><br /><strong>Portfolio</strong></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/malik-abuallatta-a6849a37b/"><img src="https://api.iconify.design/simple-icons/linkedin.svg?color=%230A66C2" width="28" height="28" alt="LinkedIn" /><br /><strong>LinkedIn</strong></a></td>
    <td align="center"><a href="mailto:malikabuallatta@gmail.com"><img src="https://api.iconify.design/simple-icons/gmail.svg?color=%23EA4335" width="28" height="28" alt="Email" /><br /><strong>Email</strong></a></td>
    <td align="center"><a href="https://api.whatsapp.com/send?text=Hi%20Malik"><img src="https://api.iconify.design/simple-icons/whatsapp.svg?color=%2325D366" width="28" height="28" alt="WhatsApp" /><br /><strong>WhatsApp</strong></a></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>What I build</h3>
      <p>I turn complex workflows into calm, useful browser products that help people learn, decide, and get things done.</p>
      <p>My work spans learning platforms, offline-first PWAs, developer tools, and interactive WebGL experiences, with a focus on clear flows and thoughtful details.</p>
      <p><strong><a href="https://khutwaa.pages.dev/">Khutwa</a></strong> is my education startup: a structured learning workspace that connects trusted source material, practice, worked solutions, review cards, and measurable progress.</p>
      <p><strong><a href="https://malikahed.github.io/dukkan-pos/">Dukkan POS</a></strong> is built for small shops in Gaza that rely on paper notebooks when barcode scanners are hard to get and checkout software is English-only. It gives shopkeepers an Arabic checkout that uses their phone camera to scan products, look up prices, and log sales and debts offline.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Currently focused on</h3>
      <ul>
        <li>Turning real user stories into focused product experiences</li>
        <li>Designing accessible interfaces with clear information architecture</li>
        <li>Keeping systems small, inspectable, and easy to reproduce</li>
        <li>Using motion and interaction to communicate state and purpose</li>
        <li>Testing the details that make a product feel dependable</li>
      </ul>
    </td>
  </tr>
</table>

## Open-source contributions

[**20 merged pull requests in REA**](https://github.com/morluto/rea/pulls?q=is%3Apr+is%3Amerged+author%3AMalikAhed) · Selected highlights

- **[Snapshot performance](https://github.com/morluto/rea/pull/22272)** · I cached failed lookups across 1,000 queries sharing a broken chain of 500 records. Median staging time fell from **134 ms to 72 ms** while replay still required complete evidence.
- **[JSON size checks](https://github.com/morluto/rea/pull/22273)** · I counted bytes directly and stopped once the size limit was exceeded. Measuring 20,000 entities took **21 ms instead of 44 ms**, with the same exact byte count.
- **[CLI reliability](https://github.com/morluto/rea/pull/19552)** · I separated exit codes from returned data so a successful command can report `healthy: false` without signaling failure to a script.
- **[CI diagnostics](https://github.com/morluto/rea/pull/19551)** · I added a per-file event journal to capture tests that start and finish between progress reports.
- **[Arabic guide search](https://github.com/morluto/rea/pull/22195)** · I made **تتبع كود** match **تتبّع كود التصدير** without changing the spelling readers see.

*Timings are warm medians from local benchmarks. The linked PRs include the methodology and tradeoffs.*

**[REA](https://github.com/morluto/rea) — CI observability · December 2026**

Contributed a custom Vitest reporter that logs active test modules and progress every 30 seconds in fast built-dependent GitHub Actions shards, helping diagnose interrupted test runs. Added regression coverage for reporting, cancellation and report compatibility. The PR documents 512 passing focused tests, and GitHub Actions CI succeeded.

[**Merged PR #14685 — changelog credit included**](https://github.com/morluto/rea/pull/14685)

## Khutwa

Khutwa is a Tawjihi learning web app with lessons, practice questions, worked solutions, and review cards. Subscribers can keep studying downloaded lessons offline.

I built an IndexedDB outbox that keeps answers on the device until the Cloudflare backend confirms receipt. If the connection drops or the response is lost, retries don’t double-count progress. [See the browser tests for offline sync and safe retries](https://github.com/MalikAhed/khutwa-webapp/blob/main/tests/browser/browser-progress-sync.mjs).

[Open the Khutwa web app](https://khutwaa.pages.dev/)

## WeatherAPI SDK for Voxgig

I used Voxgig SDKGen to build a TypeScript client for current weather, forecasts, and location search.

[View the WeatherAPI SDK](https://github.com/MalikAhed/WeatherAPI-sdk)

## What I work with

<p align="center">
  <img src="https://cdn.simpleicons.org/javascript/F7DF1E" width="40" height="40" alt="JavaScript" />
  <img src="https://cdn.simpleicons.org/typescript/3178C6" width="40" height="40" alt="TypeScript" />
  <img src="https://cdn.simpleicons.org/nodedotjs/5FA04E" width="40" height="40" alt="Node.js" />
  <img src="https://cdn.simpleicons.org/react/61DAFB" width="40" height="40" alt="React" />
  <img src="https://cdn.simpleicons.org/html5/E34F26" width="40" height="40" alt="HTML5" />
  <img src="https://api.iconify.design/simple-icons/css3.svg?color=%231572B6" width="40" height="40" alt="CSS3" />
  <img src="https://cdn.simpleicons.org/tailwindcss/06B6D4" width="40" height="40" alt="Tailwind CSS" />
  <img src="https://cdn.simpleicons.org/vite/646CFF" width="40" height="40" alt="Vite" />
  <img src="https://cdn.simpleicons.org/sqlite/003B57" width="40" height="40" alt="SQLite" />
  <span style="display:inline-block;background:#ffffff;padding:4px;border-radius:6px;line-height:0"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/threejs/threejs-original.svg" width="40" height="40" alt="Three.js logo" /></span>
  <img src="https://cdn.simpleicons.org/webgl/990000" width="40" height="40" alt="WebGL" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="40" height="40" alt="Python" />
  <img src="https://cdn.simpleicons.org/git/F05032" width="40" height="40" alt="Git" />
  <img src="https://cdn.simpleicons.org/githubactions/2088FF" width="40" height="40" alt="GitHub Actions" />
  <img src="https://cdn.simpleicons.org/greensock/88CE02" width="40" height="40" alt="GSAP" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/playwright/playwright-original.svg" width="40" height="40" alt="Playwright" />
  <img src="https://cdn.simpleicons.org/pwa/5A0FC8" width="40" height="40" alt="Progressive Web App" />
  <img src="https://cdn.simpleicons.org/webassembly/654FF0" width="40" height="40" alt="WebAssembly" />
  <img src="https://cdn.simpleicons.org/firebase/FFCA28" width="40" height="40" alt="Firebase" />
  <img src="https://api.iconify.design/simple-icons/nextdotjs.svg?color=%23000000&background=%23ffffff" width="40" height="40" alt="Next.js" />
  <img src="https://cdn.simpleicons.org/fastapi/009688" width="40" height="40" alt="FastAPI" />
</p>

## Selected work

| Project | What it does | Demo | Repo |
| --- | --- | --- | --- |
| Khutwa · Education startup | Tawjihi learning web app with offline lessons for subscribers. An IndexedDB outbox saves answers locally and syncs them when the connection returns. | [Open the web app](https://khutwaa.pages.dev/) | [Repo](https://github.com/MalikAhed/khutwa-webapp) |
| Dukkan POS | Arabic-first checkout for small shops in Gaza that rely on paper when retail hardware is scarce and checkout tools are English-only. Scan with a phone, look up prices, and log sales and debts offline. | <a href="https://malikahed.github.io/dukkan-pos/"><img src="https://img.shields.io/badge/Demo-22C55E?style=for-the-badge" alt="Demo" /></a> | <a href="https://github.com/MalikAhed/dukkan-pos"><img src="https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository" /></a> |
| WeatherAPI SDK | TypeScript client for current weather, forecasts, and location search. | | <a href="https://github.com/MalikAhed/WeatherAPI-sdk"><img src="https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository" /></a> |
| StockThink | Private, zero-server chess analysis powered by Stockfish WebAssembly and explainable move commentary. | <a href="https://malikahed.github.io/stockthink/"><img src="https://img.shields.io/badge/Demo-22C55E?style=for-the-badge" alt="Demo" /></a> | <a href="https://github.com/MalikAhed/stockthink"><img src="https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository" /></a> |
| Murajaa | Offline-first flashcards with spaced repetition, progress tracking, and JSON import/export. | <a href="https://malikahed.github.io/Murajaa/"><img src="https://img.shields.io/badge/Demo-22C55E?style=for-the-badge" alt="Demo" /></a> | <a href="https://github.com/MalikAhed/Murajaa"><img src="https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository" /></a> |
| Portfolio World | Interactive Three.js/WebGL portfolio focused on composition, interaction, and performance. | <a href="https://malikahed.github.io/portfolio/"><img src="https://img.shields.io/badge/Demo-22C55E?style=for-the-badge" alt="Demo" /></a> | <a href="https://github.com/MalikAhed/portfolio"><img src="https://img.shields.io/badge/Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository" /></a> |

## How I work

```mermaid
%%{init: {"theme": "base", "flowchart": {"curve": "basis", "nodeSpacing": 55, "rankSpacing": 80}, "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#374151", "lineColor": "#6b7280", "secondaryColor": "#ffffff", "tertiaryColor": "#ffffff"}}}%%
flowchart LR
    A([Understand the user]) --> B([Write clear user stories])
    B --> C([Shape the product flow])
    C --> D([Build a responsive interface])
    C --> E([Test real interactions])
    D --> F([Document and refine])
    E --> F

    classDef clean fill:#ffffff,stroke:#374151,stroke-width:1px,color:#111827;
    class A,B,C,D,E,F clean;
    linkStyle default stroke:#6b7280,stroke-width:1.5px;
```

<p align="center"><strong>Open to full-stack, frontend, developer-tool, and educational technology opportunities.</strong></p>
