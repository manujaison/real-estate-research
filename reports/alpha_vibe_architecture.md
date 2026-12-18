# 🧠 Advanced Alpha Factor & Multi-Tier Screening Architecture (Project Alpha-Vibe)
*Author: Jarvis (Hermes)*
*Objective: Scale daily high-conviction green signals from 4-5 to 15-20+ using multi-tier orthogonal alpha factors.*

---

## 1. The Multi-Tier Scoring & Factor Pipeline
To prevent buying stocks at cyclical peaks or falling into value traps while scaling our daily green signal output, we introduce a **3-Tier Orthogonal Scoring Matrix**:

### Tier 1: Quality & Economic Moat (The Foundation)
*   **ROIC vs. WACC Spread:** Must maintain positive economic spread (`ROIC > 13.5%`).
*   **Piotroski F-Score:** Must score `>= 5/9` to filter out deteriorating balance sheets and avoid dying companies.
*   **Sloan Accrual Ratio:** Ensures net income is backed by cash flow from operations, eliminating accounting trickery.

### Tier 2: Institutional Flow & Gamma Anomalies (The Timing Edge)
*   **Dark Pool Accumulation Proxy (`InstitutionalFlowEngine`):** Measures 5-day vs. 20-day volume surges combined with price momentum.
*   **Volatility Risk Premium (VRP):** Favors assets where Implied Volatility is mispriced low relative to realized volatility expansion.

### Tier 3: Dynamic Multi-Strategy Classification
Instead of demanding that a stock pass every single super-investor filter at once, the screener classifies candidates into distinct alpha buckets:
1.  *Compounders* (Buffett Moat + High ROIC)
2.  *Value Bargains* (Schloss / Graham Low P/B + Zero Net Debt)
3.  *Growth Breakouts* (CANSLIM / Minervini Momentum)
4.  *Volume Surges* (Institutional Flow Accumulation)

---

## 2. Pre-Commit Quality Gates (`.pre-commit-config.yaml`)
To enforce robust vibecoding standards and secret hygiene across all repositories, we implement automated pre-commit checks:
- **Secret Scanning:** Blocks API keys, Fyers tokens, and Telegram bot secrets before they enter git history.
- **Syntax & AST Validation:** Ensures all Python files compile cleanly.
- **Protected Branch Enforcement:** Prevents direct commits to `main`.
