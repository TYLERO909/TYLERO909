# SEVEN OF LONDON

Trading infrastructure, on chain intelligence and risk measurement. Built and run by one desk.

**42,983 lines of code · 278 code files · 33 test files**

Source is private; this page describes what each system does and how it is built.

Site: [sevenoflondon.xyz](https://sevenoflondon.xyz) · Portfolio: [lordmundy.github.io](https://lordmundy.github.io)

---

## Live infrastructure

### On chain flow intelligence (live)
Real time monitoring of large holder and institutional wallet activity across four blockchains, classified and delivered as alerts within seconds.
- Streaming chain connections with multi provider failover
- Proprietary wallet registries with confidence scoring
- Rolling flow feed consumed by the desk's other systems
- 8,740 lines, 12 test files, heartbeat watchdog

### Market structure engine
The desk's proprietary discretionary method, codified into a written specification and a zero dependency engine that reads any market the same way, every time.
- 724 line internal specification with traceable rule references
- 53 engine tests, 6,322 lines

### Automated market reads (live)
Scheduled structure reports for the major crypto assets, combining the engine's read with on chain flow, plus event alerts when key conditions change.
- Matched the desk's manual analysis exactly on first run
- Restart safe state, 11 tests pinned on real exchange data

### Order flow terminal
A live order flow display integrated into the desk's charting platform, with programmatic chart access for AI assisted analysis.
- Multi venue order book and trade aggregation
- Real time positioning and liquidity data
- Automated alerts confirmed by order flow

### HOLLOW ORDER FLOW: member service (live)
The order flow terminal delivered to members as a subscription service, gated by individual access codes, so one release reaches every member at once. Members keep their own settings; a support tool diagnoses and fixes a member's view end to end.

### Operations
Managed services with locked down permissions and no inbound ports, an external watchdog that catches a process alive but stalled, and alerts on failure and recovery. Every deploy is backed up first.

---

## Risk and measurement

### Evidence Ledger
Every alert and every call is recorded and scored against what the market did afterwards, then tested against a statistical baseline after costs. It measures; it never trades. No signal goes to execution without passing it.

### Risk gated strategy engine (paper)
Around the clock strategy monitoring with grading, shadow ledger, backtester and performance tracking. Every model is reported net of fees; none is cleared to trade until it passes that bar.

### Market data recorder
Minute level derivatives market data captured into append only files for research.

---

**Stack:** Node.js · systemd · launchd · cloud VM · Telegram Bot API · exchange and blockchain data APIs · MCP · Claude Code
