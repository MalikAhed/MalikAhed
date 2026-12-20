# Malik Abuallatta

Full-stack developer and computer engineering student in Gaza, Palestine. I build web apps that keep working when a connection drops and developer tools that make failures easier to trace.

[Portfolio](https://malikahed.github.io/portfolio/?view=work) · [LinkedIn](https://www.linkedin.com/in/malik-abuallatta-a6849a37b/) · [Email](mailto:malikabuallatta@gmail.com)

## Open source · [REA](https://github.com/morluto/rea)

[**20 merged pull requests**](https://github.com/morluto/rea/pulls?q=is%3Apr+is%3Amerged+author%3AMalikAhed) across REA’s analysis engine, command-line interface, CI and multilingual documentation.

### Performance highlights

| Change | Before → after | What I changed |
| --- | --- | --- |
| [Snapshot staging](https://github.com/morluto/rea/pull/22272) | **134 → 72 ms** | I cached failed lookups so 1,000 queries sharing a broken chain of 500 records could reuse the result. Replay still requires complete evidence. |
| [JSON size checks](https://github.com/morluto/rea/pull/22273) | **44 → 21 ms** | I counted bytes directly instead of building temporary JSON strings. A 20,000-entity state measured exactly 3,052,936 bytes in both versions. |

*Warm medians from local Node.js benchmarks. The linked PRs include test cases, methodology and memory tradeoffs.*

### Reliability and usability

- **[CI diagnostics](https://github.com/morluto/rea/pull/14685)** · I built a Vitest reporter that shows which files are still running every 30 seconds, then added a [per-file event journal](https://github.com/morluto/rea/pull/19551) to capture what happens between reports before a timeout.
- **[CLI exit codes](https://github.com/morluto/rea/pull/19552)** · I separated command outcomes from returned data so a successful command can report `healthy: false` without signaling failure to a script.
- **[Arabic guide search](https://github.com/morluto/rea/pull/22195)** · I made search ignore optional Arabic vowel marks. Typing **تتبع كود** now finds **تتبّع كود التصدير** while preserving the original spelling on screen.

## Selected work

**[Dukkan POS](https://malikahed.github.io/dukkan-pos/) · [Source](https://github.com/MalikAhed/dukkan-pos)**<br>
Arabic checkout for small shops in Gaza. Shopkeepers can scan a barcode with a phone, record a sale and track customer debt offline. IndexedDB transactions keep receipts and balances together.

**[StockThink](https://malikahed.github.io/stockthink/app.html) · [Source](https://github.com/MalikAhed/stockthink)**<br>
A chess review tool built with TypeScript and Stockfish WebAssembly. It replays engine suggestions on the board so a player can compare a mistake with the alternative.

**[Khutwa](https://khutwaa.pages.dev/)**<br>
My Tawjihi learning platform. I built an IndexedDB outbox that keeps answers on the device until the Cloudflare backend acknowledges them. Retrying after a lost response keeps progress from being counted twice.

**[WeatherAPI SDK](https://github.com/MalikAhed/WeatherAPI-sdk)**<br>
I used Voxgig SDKGen to build a TypeScript client for current weather, forecasts and location search. Offline transport tests check request parameters and how the SDK handles credentials.

**[Portfolio World](https://malikahed.github.io/portfolio/) · [Source](https://github.com/MalikAhed/portfolio)**<br>
A Three.js tour of my projects with an HTML work index that also works without WebGL.

I'm open to full-stack, frontend and developer tooling roles. [Get in touch](mailto:malikabuallatta@gmail.com).
