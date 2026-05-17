# SLA Execution Audit Infrastructure
# 非侵入式交易执行审计基础设施

> Sanitized Portfolio Edition / 脱敏作品集版本

![Architecture Diagram](docs/images/architecture_diagram.svg)

---

# 1. Executive Summary | 项目简介

## English

This project is a non-intrusive execution audit infrastructure designed for MT4/MT5 broker environments.

The system originated from a real broker-side operational problem:

A broker observed that certain accounts appeared to systematically exploit execution delays between standard LP feeds and market movements. In fast-moving market conditions, the broker suspected that brief sub-second execution delays could be systematically exploited by specific trading patterns.

The core question was:

> Can platform-wide behavioral analysis identify accounts potentially exploiting execution latency patterns?

Traditional MT4 Manager-side review could only inspect accounts one-by-one, making it difficult to identify cross-account behavioral patterns such as:

- latency arbitrage
- burst execution behavior
- quote lag exploitation
- abnormal ultra-short holding patterns

To solve this, the project evolved through three stages:

```text
MT5 prototype
→ MT4 EX4 attempt
→ External Python-based audit infrastructure
```

The final architecture uses a CSV-based external audit engine that performs cross-account behavioral analysis without injecting into broker trading servers.

This repository is a sanitized portfolio edition. Commercial deployment modules, licensing systems, client-specific materials, and sensitive operational logic are intentionally excluded.

---

## 中文

本项目是面向 MT4 / MT5 经纪商环境的非侵入式交易执行审计基础设施。

项目起源于一个真实的经纪商风控需求：某经纪商发现，部分账户可能正在利用 LP 报价与市场波动之间的亚秒级执行延迟进行套利，并希望通过跨账户行为分析来识别这类模式。

传统 MT4 Manager 端只能逐账户审计，无法跨账户识别行为异常。

系统经历如下演化：

```text
MT5 原型 → MT4 EX4 尝试 → Python 外置审计引擎
```

最终采用 CSV 数据交换 + 外置 Python 分析引擎，实现跨账户行为分析，同时避免直接侵入交易服务器。

本仓库为脱敏作品集版本，商业部署模块、授权系统、客户专属资料及敏感规则逻辑已被移除。

---

# 2. Core Problem | 核心问题

## English

Most MT4 operational review workflows rely on Manager-side manual inspection.

| Problem | Impact |
|---|---|
| Account-by-account review | Cannot identify cross-account behavioral patterns |
| Weak historical linkage | Repeated abnormal patterns are easily missed across sessions |
| Manual investigation overhead | Operationally expensive at scale |
| No standardized evidence workflow | Dispute resolution and review risk |

The project was designed around one goal:

> Build a broker-side audit tool capable of detecting execution anomalies across accounts without interfering with order execution.

---

## 中文

传统 MT4 风控审计的核心局限：

| 问题 | 影响 |
|---|---|
| 只能逐账户审计 | 无法跨账户识别行为模式 |
| 缺乏跨会话关联 | 重复异常容易遗漏 |
| 人工排查成本高 | 运营效率低 |
| 缺乏标准化证据链 | 纠纷处理与审计风险高 |

---

# 3. Architecture Evolution | 架构演化

## English

### Stage 1 — MT5 Prototype

The initial attempt used the MT5 Manager API directly from Python.

Limitations:

- MT5 Manager API access requires IT-level broker configuration and credentialed access
- Non-intrusive deployment was structurally impossible — the API requires installation of server-side components
- Distribution constraints on the MT5 Manager API for third-party tools made this impractical
- Tight coupling to a specific MT5 server build version

---

### Stage 2 — MT4 EX4 Attempt

A second iteration developed an MT4 Expert Advisor (EX4) to export trade data via file I/O.

This stage validated the core detection logic at the single-account level — the PPM and velocity signals behaved as expected when tested against individual account trade records.

However, deploying the EA on broker infrastructure required running an MT4 terminal instance server-side, which was invasive and had build-version compatibility issues across different broker environments. Moving the analysis layer entirely outside MT4 was the cleaner path.

---

### Stage 3 — External Python Audit Infrastructure

The final architecture moved all analysis logic into an external Python engine reading CSV exports from MT4 Manager's report function.

This required no server-side software installation, no write access to the trading platform, and no API credentials beyond what MT4 Manager already uses for its own exports. Deployment was handled by the broker's operations team without IT involvement.

---

## 中文

### 阶段 1：MT5 原型

尝试通过 MT5 Manager API 直接接入。

主要限制：
- API 接入需要 IT 级别配置和授权
- 非侵入式部署在架构上不可行
- MT5 Manager API 的第三方分发限制

### 阶段 2：MT4 EX4 尝试

通过 MT4 EA 导出交易数据。

该阶段在**单账户层面**验证了 PPM / 速度信号的有效性，检测逻辑表现符合预期。

但在经纪商服务器上部署 EA 需要侵入性安装，且不同 MT4 版本间存在兼容性问题，因此最终放弃该路径。

### 阶段 3：Python 外置审计引擎

将所有分析逻辑移至外置 Python 引擎，通过读取 MT4 Manager 报告导出的 CSV 文件进行分析。无需服务器端安装，经纪商运营团队即可部署。

---

# 4. High-Level Architecture | 高层架构

```text
                +-------------------+
                |   MT4 / MT5       |
                | Trading Platform  |
                +---------+---------+
                          |
                    CSV Export
                    (MT4 Manager report function,
                     placed in watched folder)
                          |
                          v
          +---------------+----------------+
          |  External Python Audit Engine  |
          +---------------+----------------+
                          |
        +-----------------+-----------------+
        |                 |                 |
        v                 v                 v
 Behavioral         Risk Classification  Evidence
 Analysis               Engine           Package
        |                 |                 |
        +-----------------+-----------------+
                          |
                          v
              Risk Review / Broker Workflow
```

**How CSV exports are obtained:**
In the tested deployment, CSV exports were generated manually or via scheduled task using MT4 Manager's Report function and placed in the watched folder at a configurable interval. The export triggering mechanism is configured broker-side and is outside the scope of this system. The audit engine only reads what is placed in the watched folder.

---

# 5. Example Workflow | 示例流程

```text
sample_mt4_export.csv    →  raw trade records from MT4 Manager export
         ↓
   Python audit engine   →  CSV ingest, pre-filter, PPM/velocity scoring
         ↓
sample_audit_output.csv  →  flagged records with risk tier and ticket reference
         ↓
  manual broker review   →  compliance officer reviews; broker acts if warranted
```

Sample files for both steps are in `sample_data/`. These use synthetic data — no real broker records.

样本文件见 `sample_data/`，均为合成数据，不含真实 Broker 交易记录。

---

# 6. Behavioral Analysis Logic | 行为分析逻辑

## English

The system does not classify accounts based on profitability. It evaluates:

- holding duration patterns
- execution burst behavior
- PPM deviation from entry price
- velocity characteristics (price movement per second)
- repeated strike patterns across a session

The first version was intentionally scoped to per-account, per-trade analysis. Cross-account correlation is not implemented in the current version.

---

## 中文

系统不以盈利为判定标准，核心分析维度：

- 持仓时间结构
- 同秒爆发行为
- PPM 偏离
- 速度特征（每秒价格变动）
- 会话内重复触发模式

当前版本为单账户、逐笔分析。跨账户关联分析未实现。

---

# 7. Risk-Review Design | 风险复核设计

## English

The audit engine produces a structured evidence log. It does not take enforcement action.

```
Detection  →  this system (automated)
Decision   →  compliance officer review (human)
Enforcement →  broker admin action
```

This separation is deliberate. Automated enforcement without human review creates regulatory liability. The system is a detection tool, not an enforcement actor.

The architecture includes:

- tiered risk classification (HIGH / REPEAT / CRITICAL)
- append-only evidence log (CSV)
- human review as a required step before any account action
- full traceability back to original MT4 ticket numbers

---

## 中文

审计引擎生成结构化证据日志，不执行任何强制操作。

架构设计遵循"检测 → 人工复核 → 执行"三层分离原则：

- 分层风险评级（HIGH / REPEAT / CRITICAL）
- 仅追加的证据日志（CSV）
- 账户处理前必须经人工复核
- 完整回溯至原始 MT4 订单号

---

# 8. Real-World Validation | 实战验证

## English

The audit framework was validated against 11 anonymized trading accounts in a sample-based manual review. This is not production-scale statistical validation — it is a manually reviewed sample that informed threshold calibration and confirmed the core detection signals behaved as intended.

The sample included accounts with different behavioral profiles:

- burst execution patterns (consistently profitable, ultra-short holds)
- high-frequency scalping activity
- legitimate profitable directional traders
- normal retail trading activity

Notably, the account with the highest cumulative profit in the sample set (~$40,000) was correctly classified as non-anomalous because its holding durations and velocity profile remained within normal ranges. This confirmed that the velocity-based triple gate does not penalize profitable trading as such.

False positive rate was not formally measured. Threshold values were calibrated through manual review of flagged samples.

---

## 中文

系统基于 11 个脱敏账户样本进行了人工复核验证，属于样本级验证，非生产级统计证明，主要用于校准阈值和验证检测信号有效性。

样本中盈利最高的账户（约 4 万美元）被系统正确判定为正常，因为其持仓时长和速度特征均在正常范围内。这验证了基于速度的三重门不会误判正常盈利交易者。

误报率未经正式统计，阈值通过人工复核样本迭代校准。

---

# 9. Repository Layout | 仓库结构

```
docs/            Architecture notes and design documentation
sample_data/     Illustrative MT4 export CSV and matching audit output CSV (synthetic data)
src_sanitized/   Not included in this edition — source contains commercial logic
```

This edition omits the production source, licensing system, and deployment scripts.

本版本已移除生产源码、授权系统及部署脚本。

---

# 10. Repository Scope | 仓库范围说明

## English

This repository intentionally excludes:

- commercial deployment modules
- licensing systems
- customer-specific packages
- proprietary thresholds
- production credentials
- real broker data

The repository is intended as a portfolio case study and architecture reference, not a deployable product.

---

## 中文

本仓库刻意移除了商业部署模块、授权系统、客户专属资料、核心参数阈值、生产环境密钥及真实 Broker 数据。

仅作为作品集案例与架构参考，不作为可部署产品。

---

# 11. Lessons Learned | 项目经验总结

## English

**Symbol threshold calibration required per-symbol thinking, not global rules.**

The first pass used a single global PPM threshold. It immediately produced problems: a threshold tuned for XAUUSD (price ~2600) generated constant noise on EURUSD (price ~1.08) because a 0.2% move means very different absolute price values. The final design uses per-symbol threshold families. Initial values came from manual review of flagged samples and were adjusted iteratively.

**CSV encoding was an unexpected deployment issue.**

MT4 Manager exports from different broker environments came in different encodings — UTF-8, UTF-16, and GBK on Chinese-locale broker servers. The first ingest version failed silently on some of these. Encoding fallback logic (trying each encoding in sequence until one parses) was not in the original design but became necessary before the first real deployment.

**Non-intrusive deployment was an operational requirement, not just a technical preference.**

Getting permission to install software on a broker's production MT4 server is difficult regardless of technical merit. The CSV-based approach required only enabling a periodic export from MT4 Manager, which the broker's operations team could configure without involving their IT department. This was what made the difference between a theoretical tool and one that could actually be deployed.

**Session-scoped state is a meaningful limitation in practice.**

The current version keeps all violation counts in memory and resets on restart. This means the system needs to run continuously to be useful — a restart mid-session clears all accumulated context. For a proof-of-concept this was an acceptable tradeoff. For a production deployment, persistent state backed by a file or database would be needed.

---

## 中文

**按品种校准阈值是必须的。**
第一版使用全局 PPM 阈值，结果 XAUUSD 与 EURUSD 互相干扰——两者价格规模差异太大。最终改为按品种族分别配置阈值，初始值通过人工复核样本迭代确定。

**CSV 编码是真实部署中遇到的意外问题。**
不同经纪商环境的 MT4 Manager 导出文件编码不一致（UTF-8、UTF-16、GBK），第一版解析器在部分场景下静默失败。编码回退逻辑是在第一次真实部署前临时加进去的。

**非侵入式部署是运营需求，不只是技术偏好。**
在经纪商生产服务器上安装任何程序都面临审批障碍。CSV 方式只需要配置定期导出，运营团队自己能完成，这是该方案能够落地的关键原因。

**会话级状态是当前版本的实际限制。**
所有违规计数保存在内存中，重启后清零。生产环境需要文件或数据库持久化支持。

---

# 12. Disclaimer | 免责声明

This repository is a sanitized portfolio edition. All sensitive operational logic, production credentials, and customer-specific materials have been removed. Presented for architectural and portfolio demonstration purposes only.

本仓库为脱敏作品集版本，所有生产环境敏感信息已移除，仅用于架构展示与作品集演示。
