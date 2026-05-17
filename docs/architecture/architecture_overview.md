# MT4 SLA Audit Engine — Architecture Overview

**Version:** 5.x  
**Status:** Portfolio documentation

---

## 1. Background and Problem Statement

### Why MT4 Manager-side review was insufficient

The MT4 Manager console provides trade monitoring and reporting capabilities, but they present structural limitations for systematic compliance review:

- **Reactive, not analytical** — alerts fire on individual trade events, without behavioral context across time or accounts
- **Single-account scope** — no cross-account pattern correlation
- **Manual review dependency** — a compliance officer must actively inspect logs; there is no batch behavioral analysis
- **No structured audit workflow** — reports can be exported manually, but there is no systematic process for behavioral flagging, evidence packaging, or tracking repeat activity across sessions

MT4 Manager review can answer "what happened to this account?" It cannot answer "is this behavior systematically anomalous across the platform?"

### Why platform-wide pattern monitoring required external analysis

Latency-sensitive trading patterns — consistently profitable trades closed within seconds of a price movement — cannot be reliably detected at the single-account level. Effective detection requires:

- Cross-account behavioral comparison under common market conditions
- Statistical velocity analysis (how fast was price movement captured relative to hold duration)
- Session-level accumulation of per-account flag counts
- Per-symbol calibration against asset-class-specific volatility characteristics

These are data analysis tasks. They belong outside the MT4 stack.

---

## 2. Technical Evolution

### Phase 1 — MT5 Manager API Prototype

The initial prototype connected to a broker system via the MT5 Manager API using Python. This provided direct programmatic query capability.

**Limitations encountered:**
- MT5 Manager API access requires IT-level broker configuration and credentialed server-side access
- Non-intrusive deployment was structurally impossible — the API requires server-side installation components
- Distribution and licensing constraints on the MT5 Manager API for third-party tools
- Tight coupling to a specific MT5 server build version

### Phase 2 — MT4 EX4 Embedded Approach

An MT4 Expert Advisor (EX4) was developed to export trade data via file I/O from within an MT4 terminal.

This stage validated the core detection logic — the PPM and velocity signals produced the expected results when tested against individual account trade records. The single-account analysis confirmed the approach was sound.

**Why it was abandoned:**
- Deploying on broker infrastructure required running an MT4 terminal instance server-side, which was operationally invasive
- Different MT4 build versions across broker environments caused repeated compatibility issues
- The single-account architecture of an EA meant that moving to platform-wide analysis would still require aggregation outside of MT4
- Binary EX4 distribution without source reduces auditability for the broker

Platform-wide analysis only became practical after moving all logic to an external process.

### Phase 3 — Python External Audit Engine (Current Architecture)

The architecture shifted to a fully external Python engine reading CSV exports produced by MT4 Manager. This eliminated server-side installation requirements entirely.

**Design constraints satisfied:**
- No modification to MT4 terminal or server configuration
- No write access to the trading platform
- No API credentials beyond what MT4 Manager already uses for its own exports
- Deployable by operations staff without IT involvement

---

## 3. Non-Intrusive CSV-Based Architecture

```
MT4 Manager Terminal
        │
        │  CSV export (MT4 Manager report function)
        │  interval: broker-configured, typically 30–60 seconds
        │  content: recently closed orders
        │  note: export triggering is broker-side; this engine only reads
        ▼
┌─────────────────────────┐
│   Watched Input Folder  │  e.g. C:\MT4_Data_Exchange\
│   (local or network)    │
└───────────┬─────────────┘
            │  file polling (configurable interval)
            ▼
┌─────────────────────────┐
│   CSV Ingest Module     │  encoding-tolerant reader
│                         │  tries: utf-8-sig, utf-16, gbk, latin-1
│                         │  deduplication by ticket ID (in-memory set)
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Pre-Filter            │  Hold time > max threshold → skip
│                         │  Pending/limit orders → skip
│                         │  Already-processed tickets → skip
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Analysis Engine       │  PPM calculation
│                         │  Velocity calculation
│                         │  Per-symbol threshold lookup
│                         │  Triple-gate evaluation
└─────────┬───────────────┘
          │
    ┌─────┴──────┐
    ▼            ▼
 Flagged      Not flagged
    │            │
    ▼            ▼
 Evidence     Archive CSV
 record       (timestamped, no alert)
    │
    ▼
 Append to
 SLA_Audit_Report.csv
```

### Key design decisions

- **Archive on process** — each input CSV is moved to a timestamped archive folder after processing. This prevents reprocessing on restart and creates a history of all ingested data.
- **In-memory deduplication** — ticket IDs seen in the current session are tracked in a set. Duplicate rows from overlapping export windows are silently skipped.
- **Read-only by design** — the engine has no connection to MT4 and no write path to the trading system.
- **Encoding resilience** — MT4 Manager exports vary in encoding across broker versions and locales. GBK appeared in practice on Chinese-locale broker servers. The ingest module tries each encoding in order rather than failing.
- **UTF-8 BOM output** — the audit report is written with a UTF-8 BOM so it opens correctly in Excel without import configuration.

### CSV export mechanism

In the tested deployment, CSV exports were generated manually or via scheduled task using MT4 Manager's Report function and placed in the watched folder. The export triggering mechanism is broker-configured and outside the scope of this system. The audit engine only reads what arrives in the watched folder — it does not poll MT4 directly.

---

## 4. Compliance-Oriented Design Principles

### Separation of detection, decision, and enforcement

The audit engine produces a structured evidence log. It does not take enforcement action.

```
Detection layer    →  this system (automated, algorithmic)
Decision layer     →  compliance officer review (human judgment)
Enforcement layer  →  broker admin action (MT4 account management)
```

This separation is deliberate. The system is designed as a compliance tool, not a compliance actor.

### Audit trail requirements

Each flagged record contains the fields required to constitute a reviewable evidence item:

| Field | Purpose |
|-------|---------|
| `Time` | Close timestamp — ties to MT4's immutable trade record |
| `Account` | Login number — identifies the account for compliance lookup |
| `Ticket` | MT4 ticket number — unique, immutable, traceable to original order |
| `Symbol` | Asset traded |
| `Type` | Direction (BUY / SELL) |
| `Volume` | Lot size |
| `HoldSec` | Hold duration in seconds — core input to the detection logic |
| `NetProfit` | After commission and swap |
| `MaxPPM` | Price movement magnitude (normalized) |
| `Velocity` | Movement speed — primary anomaly signal |
| `Violations` | Cumulative flag count for this account in the current session |
| `RiskLevel` | Tier classification |

### Time handling

All analysis uses broker server time as reported in the MT4 export. The system does not independently convert timezones. This keeps the evidence record directly traceable to the MT4 source and avoids errors from timezone assumptions.

---

## 5. Detection Logic — Conceptual Design

### Price Movement Per Million (PPM)

Price movement is normalized as parts per million of the entry price:

```
movement_ppm = ( |close_price - open_price| / open_price ) × 1,000,000
```

PPM produces a scale-independent metric. This allows the same detection framework to operate across symbols with very different absolute price levels — spot gold in the low thousands versus a major FX pair near 1.0.

### Velocity

```
velocity = movement_ppm / hold_seconds
```

Velocity captures how rapidly a price move was exploited relative to hold duration. A position that captures a large percentage move in two or three seconds has high velocity. The same percentage move captured over forty-five minutes has near-zero velocity. These two cases are fundamentally different from a latency exploitation standpoint, even if the profit figures are similar.

### Triple-Threshold Gate

A trade is flagged only when all three conditions are met simultaneously:

```
net_profit   ≥  symbol_profit_threshold
movement_ppm ≥  symbol_ppm_threshold
velocity     ≥  symbol_velocity_threshold
```

Any single condition is insufficient:

- High profit alone → may reflect a large position held legitimately for a sustained move
- High PPM alone → may reflect normal intraday volatility with minimal profit captured
- High velocity alone → may reflect a fast-moving market the trader did not profit from

Only the intersection is treated as anomalous.

### Per-Symbol Calibration

Thresholds are configured independently per symbol family. XAUUSD and EURUSD operate at very different price scales — a fixed PPM threshold that is meaningful for gold is meaningless for FX majors, and vice versa. In practice, initial threshold values were set manually based on sample review and adjusted iteratively.

### ATR-Referenced Calibration (not yet implemented)

A planned improvement would anchor PPM thresholds to the symbol's Average True Range (ATR) over a recent lookback window rather than a static constant. This would keep thresholds calibrated to current market volatility. The current version uses static per-symbol values.

---

## 6. Risk Classification

Flagged trades are assigned one of three tiers:

```
┌──────────────┬──────────────────────────────────────────────────────┐
│ 🔴 CRITICAL  │ Price movement exceeds 2× the per-symbol PPM         │
│              │ threshold. Strong single-trade indicator.             │
├──────────────┼──────────────────────────────────────────────────────┤
│ 🟠 REPEAT    │ Account has accumulated ≥3 violations in the          │
│              │ current session. Indicates a behavioral pattern       │
│              │ rather than a one-off event.                          │
├──────────────┼──────────────────────────────────────────────────────┤
│ 🟡 HIGH      │ All three thresholds met, first or second occurrence  │
│              │ for this account in this session.                     │
└──────────────┴──────────────────────────────────────────────────────┘
```

Classification is session-scoped. All violation counts reset on program restart. Persistent cross-session accumulation is a known gap in the current version.

---

## 7. Evidence Package Generation

Each run produces or appends to `SLA_Audit_Report.csv`:

- **Append-only** — historical records are never modified
- **UTF-8 BOM encoding** — direct Excel compatibility without import configuration
- **Paired with archived source data** — the original MT4 export CSV is timestamped and archived, preserving the raw evidence alongside the flagged records

A complete evidence package for a dispute or compliance review comprises:

1. `SLA_Audit_Report.csv` — machine-generated flag records
2. The archived MT4 export CSV for the flagged time window
3. A human-readable summary prepared by the compliance officer

The system generates items 1 and 2. Item 3 is a human step.

---

## 8. Why Profitable Traders Are Not Automatically Flagged

A deliberate design constraint: profit magnitude alone does not trigger a flag.

A trader who holds a XAUUSD position for forty-five minutes and earns a large profit because the market moved in their favor is doing normal directional trading. The system excludes these cases at two levels:

1. **Hold time pre-filter** — trades held beyond the configured maximum window are excluded from analysis entirely.

2. **Velocity gate** — a large profit made over a sustained duration produces near-zero velocity. The velocity threshold is not met, so the triple gate does not fire.

```
Example: 45-minute hold, large profit, 0.2% price move
→ velocity ≈ 0.07 PPM/sec
→ velocity threshold: not met
→ result: not flagged
```

This was validated in the sample review: the highest-profit account in the 11-account sample was correctly not flagged because its velocity profile was consistent with normal directional trading.

---

## 9. Deployment Comparison

| Dimension | This System | Server-Side Plugin |
|-----------|------------|-------------------|
| Installation | Deploy files, run script or exe | Install DLL or plugin into MT4 server process |
| MT4 server access | CSV export only (read) | Direct API and write access |
| Risk to live trading | Minimal — isolated from execution path; shares server resources | Plugin bugs can affect matching engine stability |
| Deployment downtime | None | Typically requires MT4 server restart |
| Broker IT involvement | Minimal — configure CSV export | Full IT engagement required |
| Source auditability | Python source readable by technical auditors | Binary DLL, opaque internals |
| Portability | Works across MT4 brokers via standard CSV | Tightly coupled to specific MT4 build |
| Data latency | 10–60 second lag (export interval) | Real-time event stream |

The 10–60 second lag is an acceptable tradeoff for retrospective SLA monitoring. Latency exploitation patterns are fully detectable from the completed trade record without real-time stream processing.

---

## 10. Current Limitations

| Limitation | Impact |
|-----------|--------|
| Session-scoped violation counts | Cross-session repeat patterns require manual correlation of reports; restart clears all state |
| No persistent baseline storage | Monthly or weekly accumulation tracking not supported |
| No dashboard UI | Output is CSV only; visualization requires external tooling |
| Single-process, single-folder monitoring | Cannot aggregate across multiple MT4 server exports in one run |
| Static thresholds | No automatic recalibration as market volatility conditions change |
| False positive rate not formally measured | Threshold values based on manual sample review, not statistical validation |

---

*This document is part of the MT4 SLA Audit Engine public portfolio.*  
*No proprietary thresholds, client data, or license internals are present.*
