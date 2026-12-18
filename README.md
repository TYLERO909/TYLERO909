<div align="center">

# LORD MUNDY

**Software Engineer · Trading Systems · Real Time Data Infrastructure**

Founder and lead engineer at SEVEN OF LONDON. I design, build and operate production systems for market data, blockchain analytics and quantitative risk measurement.

[Portfolio](https://lordmundy.github.io) · [SEVEN OF LONDON](https://sevenoflondon.xyz)

![JavaScript](https://img.shields.io/badge/JavaScript-1c1c1c?style=flat-square&logo=javascript&logoColor=00e5ff)
![Node.js](https://img.shields.io/badge/Node.js-1c1c1c?style=flat-square&logo=nodedotjs&logoColor=00e5ff)
![WebSockets](https://img.shields.io/badge/WebSockets-1c1c1c?style=flat-square&logo=socketdotio&logoColor=00e5ff)
![Linux](https://img.shields.io/badge/Linux-1c1c1c?style=flat-square&logo=linux&logoColor=00e5ff)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-1c1c1c?style=flat-square&logo=googlecloud&logoColor=00e5ff)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-1c1c1c?style=flat-square&logo=telegram&logoColor=00e5ff)
![Claude and MCP](https://img.shields.io/badge/Claude_%2F_MCP-1c1c1c?style=flat-square&logo=anthropic&logoColor=00e5ff)

</div>

---

### At a glance

| 42,983 | 278 | 33 | 9 |
|:---:|:---:|:---:|:---:|
| lines of production code | source files | test suites | systems in production or daily use |

Source code is proprietary. The projects below describe the engineering; architecture walkthroughs are available on request.

---

### Featured projects

#### On Chain Flow Intelligence &nbsp;`Node.js` `WebSockets` `Telegram Bot API` `systemd`
Real time monitoring service that tracks large holder and institutional wallet activity across four blockchains, classifies each movement and delivers alerts within seconds.
- Streaming connections to four chains with automatic multi provider failover
- Proprietary wallet registries with confidence scoring
- Publishes a rolling data feed consumed by the other services
- 8,740 lines, 12 test suites, heartbeat watchdog, running continuously

#### Market Structure Engine &nbsp;`JavaScript` `Zero dependency` `CLI`
A proprietary analysis method translated from written rules into a deterministic, dependency free engine that produces the same read on any market every time.
- 724 line formal specification with traceable rule references
- 53 unit tests, 6,322 lines, command line scanner for batch analysis

#### Automated Market Reports &nbsp;`Node.js` `Scheduling` `State persistence`
Scheduled service that combines the analysis engine with live chain data into structured reports, plus event driven alerts when conditions change.
- Output matched manual expert analysis exactly on first production run
- Restart safe state, 11 regression tests pinned to real market data

#### Order Flow Terminal &nbsp;`Node.js` `WebSockets` `Chrome DevTools Protocol` `MCP`
Low latency order flow visualisation rendered inside a desktop charting platform, plus an MCP server that gives an AI assistant programmatic read and control of the chart.
- Aggregates order books and trades from multiple venues in real time
- Event alerts confirmed against live order flow

#### HOLLOW ORDER FLOW &nbsp;`Node.js` `Relay server` `Access control`
The order flow terminal delivered to subscribers through a relay server with per user access codes, so a single release reaches every member instantly.
- Per member settings and themes
- Built in diagnostics tool that traces and repairs a member's connection end to end

#### Evidence Ledger &nbsp;`Statistics` `Data pipeline`
Measurement system that records every signal as an event, scores it against subsequent market movement and tests it against a statistical baseline after costs with multiple testing control. Nothing reaches execution without passing it.

#### Risk Gated Strategy Engine &nbsp;`Node.js` `Backtesting`
Around the clock strategy monitor with grading, shadow ledger, backtester and performance tracking. Every model is evaluated net of fees and stays disabled until it clears that bar.

#### Market Data Recorder &nbsp;`Node.js` `REST APIs` `Append only storage`
Collector that captures minute level derivatives market data into append only files for research and reproducible backtests.

---

### Engineering practices

- **Reliability:** systemd services with restricted permissions, no inbound ports, external watchdogs that detect stalled processes, alerting on failure and recovery
- **Testing:** unit and regression suites pinned to real recorded data
- **Minimal dependencies:** core engines written without third party packages
- **Reproducibility:** append only data capture and versioned specifications
- **Release safety:** every deployment backed up before rollout

---

<div align="center">

[lordmundy.github.io](https://lordmundy.github.io) · [sevenoflondon.xyz](https://sevenoflondon.xyz)

</div>
