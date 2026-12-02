# Deqiang Ye · Gary

**Applied AI & Quantitative Research Engineering**

I build retrieval and agent systems, ML infrastructure, and research tooling for financial time series. My projects document how results were measured, where they break down, and how to reproduce them.

## Applied AI and software systems

- **Multi-Source RAG** combines BM25 and dense retrieval, reranking, and claim-level conflict checks. On 12 synthetic evaluation queries, the full pipeline raised source-overlap hit rate from **75.0% to 91.7%** versus retrieval alone. [Repository](https://github.com/Pangqiang-Gary/multi_source_rag) · [Ablations and failure cases](https://github.com/Pangqiang-Gary/multi_source_rag/blob/main/report.md)
- **Bank Capability Runner** turns LLM-guided discovery in a synthetic banking sandbox into a reviewed, typed capability that replays with **zero model calls** and supports same-session operator handoff. [Repository](https://github.com/Pangqiang-Gary/bank-capability-runner) · [Design and validation](https://github.com/Pangqiang-Gary/bank-capability-runner/blob/main/REPORT.md)
- **LogSentinel** processes streaming logs and detects anomalies with versioned models, atomic activation and rollback, and tenant-level isolation. [Repository](https://github.com/Pangqiang-Gary/logsentinel) · [Verification workflow](https://github.com/Pangqiang-Gary/logsentinel/actions/workflows/ci.yml)

## Quantitative research and evaluation

- **Qlib US Walk-Forward** adapts Microsoft Qlib's Alpha158 and LightGBM workflow to US equities. The cost-aware study remained **research only** after mean Rank IC of **−0.0053** across three chronological folds. [Methods and results](https://github.com/Pangqiang-Gary/qlib-us-walk-forward#recorded-results)
- **TradingAgents Blind Evaluation** freezes candidates, isolates agent memory, and seals predictions before scoring to make forward evaluations auditable. [Harness and protocol](https://github.com/Pangqiang-Gary/tradingagents-blind-eval)
- **Time-Series Risk Alert** compares a Transformer with classical baselines for equity-index drawdown alerts using chronological splits, calibration, and threshold sweeps. [Repository](https://github.com/Pangqiang-Gary/time-series-risk-alert) · [Regime-analysis draft](https://github.com/Pangqiang-Gary/time-series-risk-alert/pull/2)

## Team contributions

- **Emergency-department knowledge retrieval.** Implemented Qdrant-backed search, an agent retrieval workflow, structure-aware ingestion, and integration verification across five merged pull requests.
- **Native RAG.** Contributed a deterministic Wiki compiler, shared Core integration, and a FastAPI adapter through merged pull requests.
- **LawGPT.** Submitted four independently installable RAG implementations with host adapters and verification notes. The pull request is open.

[Contribution record and pull requests](CONTRIBUTIONS.md) · [PostgreSQL query generator coursework](https://github.com/Pangqiang-Gary/CS562-final)
