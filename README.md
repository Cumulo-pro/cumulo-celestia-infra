<div align="center">

<img src="assets/banner.png" alt="Celestia infrastructure by Cumulo: Fibre, node guides, research and Celestia Underneath" width="100%">

![Fibre](https://img.shields.io/badge/Fibre%20mainnet-live%20since%202026--10--20-FFA500?labelColor=321A0C)
![API](https://img.shields.io/badge/Fibre%20API-v1%2C%20no%20key-606C37?labelColor=321A0C)
![Networks](https://img.shields.io/badge/networks-celestia%20%C2%B7%20mocha--5-606C37?labelColor=321A0C)
![Updated](https://img.shields.io/badge/updated-2026--12-A86A24?labelColor=321A0C)

**[Fibre monitor](https://cumulo.pro/services/celestia/fibre)**  ·  **[Fibre API](https://cumulo.pro/services/celestia/fibre-api)**  ·  **[Celestia services](https://cumulo.pro/services/celestia/)**  ·  **[Revision history](#-revision-history)**

</div>

Guides, tools and research that [Cumulo](https://cumulo.pro) has published while running Celestia infrastructure. The largest part is about **Fibre**, Celestia's validator-operated blob publishing protocol: how we set up the servers on `mocha-5` and mainnet, a free public API that monitors every Fibre host, a Grafana dashboard pack, and a Telegram bot. Around it you will find how-tos for bridge nodes, an ecosystem research report and the dataset behind Celestia Underneath.

Everything here comes from our own operation. Host names, addresses and keys are never published: every value that depends on your setup appears as a `<placeholder>`.

---

## 🕓 Revision history

| Date | In short |
|---|---|
| **2026-12** (current) | Front page and documentation index. Grafana dashboard pack, API guide and network dashboard updated. |
| 2026-11 | Fibre API front page, Grafana dashboard pack, Grafana tip in the API guide. |
| 2026-10 | Mainnet Fibre setup with mTLS, API usage guide, Telegram bot with CI. |
| 2026-09 | Fibre server setup on `mocha-5`. |
| 2026-07 | bot.fun technical evaluation. |
| 2025-07 | Celestia Underneath dataset format and JSON Schema. |
| 2025-01 | Bridge node filesystem and snapshot guides. |

<details open>
<summary><b>2026-12</b> · front page and updates</summary>

**➕ Added**
- This front page, with the banner and the documentation index grouped as current, reference and historical.
- Status line under the title of every document.
- Screenshots of the live Fibre monitor in light and dark.

**🔼 Improved**
- Grafana dashboard pack, Fibre API usage guide and network dashboard refreshed.

</details>

<details>
<summary><b>2026-11</b> · Fibre API and Grafana</summary>

**➕ Added**
- Front page for the Fibre API folder, with a quick start and a table of what to read for each goal.
- Grafana dashboard pack for a validator's own Fibre server, in a Prometheus and an Infinity version.

**🔼 Improved**
- API usage guide points to the dashboard pack.

</details>

<details>
<summary><b>2026-10</b> · mainnet Fibre, API and bot</summary>

**➕ Added**
- Mainnet setup guide: Fibre on its own host, signing link protected with mutual TLS.
- Fibre Network Monitor API usage guide with real responses.
- Telegram bot `@CumuloFibreBot`, with tests and a CI workflow.

</details>

---

## 📊 Dashboard

The [Fibre Network Monitor](https://cumulo.pro/services/celestia/fibre) checks every Fibre provider each minute from three regions (US, EU, AS) and shows readiness against the 2/3 threshold, latency, signatures, shard retention and blob activity. The API in this repository serves the same data.

<a href="https://cumulo.pro/services/celestia/fibre">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/fibre-dashboard-dark.png">
<img src="assets/fibre-dashboard-light.png" alt="Fibre Network Monitor on Celestia mainnet, overview tab" width="100%">
</picture>
</a>

<sub>Fibre Network Monitor, Celestia mainnet, captured on 2026-12-09. The live page shows current figures.</sub>

---

## 🧭 Why this repository exists

Fibre needs validators to run a second service next to the node, sign payment promises through the node's signer and keep shards of every blob. Most of what an operator needs is spread across release notes and specs. We wrote down what we did, what we measured and what went wrong, so the next operator starts from a working setup. The same applies to the older bridge node guides.

---

## 🛠️ What is in this repository

| Area | What you get | Where |
|---|---|---|
| **Fibre server setup** | Two write-ups of our own setups: colocated on `mocha-5`, and on a separate host with mTLS for mainnet. Checklists, systemd units, firewall, monitoring, fallback plan, lessons learned. | [`docs/fibre-setup`](docs/fibre-setup) |
| **Fibre Network Monitor API** | Free public read-only API: readiness, quorum latency by region, signatures, shard retention, blobs, publishers, escrow. JSON, Prometheus, Atom feed, badges and a daily archive. | [`docs/fibre_api`](docs/fibre_api) |
| **Grafana dashboard pack** | Your validator's Fibre server in your own Grafana, as a Prometheus dashboard (recommended) or an Infinity dashboard. | [`tools/fibre-grafana-dashboard`](tools/fibre-grafana-dashboard) |
| **Telegram bot** | `@CumuloFibreBot`: network, validator and market reports and shareable cards. Python, MIT, tested on 3.11 to 3.13 in CI. Also a worked example of a client of the API. | [`tools/fibre-telegram-bot`](tools/fibre-telegram-bot) |
| **Bridge node guides** | Fixing EXT4 large directory warnings, moving a bridge node to ZFS with a limited ARC, and downloading the official snapshot inside `screen`. | [`Filesystem_bridge_nodes.md`](Filesystem_bridge_nodes.md), [`Snapshot_with_Screen.md`](Snapshot_with_Screen.md) |
| **Research** | Hands-on technical evaluation of bot.fun on Eden, with screenshots and transaction hashes. | [`research`](research) |
| **Celestia Underneath** | Format and JSON Schema of the project catalogue behind [Celestia Underneath](https://cumulo.pro/celestia/underneath). | [`celestia_underneath`](celestia_underneath) |

---

## 🌐 How the Fibre pieces fit together

```
 Fibre servers (validators)
        │  probed every minute from US, EU and AS
        ▼
 Fibre Network Monitor API  ──►  Fibre dashboards on cumulo.pro
        │                        (mainnet and mocha-5)
        ├──►  Prometheus metrics  ──►  Grafana dashboard pack (your validator)
        ├──►  JSON / Atom / badges ──►  Telegram bot, uptime monitors, your own tools
        └──►  Daily archive with checksums
```

The API distinguishes `no data` from zero: `null` is returned when nothing was measured, never a made-up zero. The 2/3 check is exact integer math on the server.

---

## ⚠️ Notes

- The **Fibre setup guides are snapshots of the day they were written**. The `mocha-5` guide is dated 24 Sept 2026, before the Mocha v10 activation. The mainnet guide is dated 18 Oct 2026, before mainnet activation; Fibre has been live on mainnet since 2026-10-20. Check the official Celestia docs for the current procedure.
- The **bridge node guides date from January 2025**. Commands that touch disks and filesystems are examples: adapt device names to your host and keep a backup.
- The **Celestia Underneath format guide** describes the catalogue format. The catalogue itself and its tooling are not in this repository, and some key names in the guide differ from the schema, which is the reference.
- The **bot.fun report** covers a closed beta tested on 7 to 9 July 2026. Findings reflect that version only.

---

## 📚 Documentation

**Current**
- [Fibre API: front page](docs/fibre_api/README.md), [usage guide](docs/fibre_api/fibre-api-guide.md), [network dashboard](docs/fibre_api/fibre-network-dashboard.md)
- [Grafana dashboard pack](tools/fibre-grafana-dashboard/README.md)
- [Telegram bot](tools/fibre-telegram-bot/README.md), [contributing](tools/fibre-telegram-bot/CONTRIBUTING.md), [event discovery notes](tools/fibre-telegram-bot/DISCOVERY.md)

**Reference**
- [Fibre server setup, mainnet (18 Oct 2026)](docs/fibre-setup/Fibre_Mainnet_Setup.md)
- [Fibre server setup, mocha-5 (24 Sept 2026)](docs/fibre-setup/Fibre_Server_Setup.md)
- [bot.fun technical evaluation (July 2026)](research/bot-fun/bot-fun-evaluation-report.md), [research index](research/README.md)
- [Celestia Underneath dataset format](celestia_underneath/Project_Dataset.md), [JSON Schema](celestia_underneath/data/schema.json)

**Historical**
- [ZFS filesystem for bridge nodes (Jan 2025)](Filesystem_bridge_nodes.md)
- [Official snapshot download with screen (Jan 2025)](Snapshot_with_Screen.md)

---

## 🗂️ Repository layout

```
.
├── assets/                       banner, social preview, dashboard screenshots
├── docs/
│   ├── fibre-setup/              Fibre server setup guides (mocha-5, mainnet)
│   ├── fibre_api/                API front page, usage guide, network dashboard, generator
│   └── images/                   screenshots used by the API docs
├── tools/
│   ├── fibre-grafana-dashboard/  Prometheus and Infinity dashboards
│   └── fibre-telegram-bot/       source, tests, fixtures, Docker and systemd files
├── research/bot-fun/             evaluation report and evidence images
├── celestia_underneath/          dataset format guide and JSON Schema
├── Filesystem_bridge_nodes.md
├── Snapshot_with_Screen.md
└── .github/workflows/            CI for the Telegram bot
```

---

## 💬 Feedback

Questions, mistakes or ideas: open an issue in this repository or reach us at [cumulo.pro](https://cumulo.pro).

<div align="center">

Built and operated by **[Cumulo](https://cumulo.pro)**

</div>
