# Malik Abuallatta

Full-stack developer and computer engineering student in Gaza, Palestine. I build web apps that keep working when a connection drops and developer tools that make failures easier to trace.

[Portfolio](https://malikahed.github.io/portfolio/?view=work) · [LinkedIn](https://www.linkedin.com/in/malik-abuallatta-a6849a37b/) · [Email](mailto:malikabuallatta@gmail.com)

## Open source

I contributed three merged changes to [REA](https://github.com/morluto/rea), a project with over 500,000 GitHub stars as of December 2026.

| Problem | What I changed | Merged PR |
| --- | --- | --- |
| Interrupted CI runs lost the final test report. | I wrote a Vitest reporter that logs active files, elapsed time and completion counts every 30 seconds. | [#14685](https://github.com/morluto/rea/pull/14685) |
| A test could start and stop between two reports. | I added a per-file event journal and reserved time to save diagnostics before the job timeout. | [#19551](https://github.com/morluto/rea/pull/19551) |
| A successful CLI command could exit with an error when its data contained a field like `healthy: false`. | I carried the command’s own verdict through result delivery, keeping the exit code independent of the data. | [#19552](https://github.com/morluto/rea/pull/19552) |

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
