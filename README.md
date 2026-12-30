<div align="center">

# Hrushikesh Jetti (`@OnlyBugs05`)

**Emergent Ventures Grant Recipient · Rust & Solana Systems Engineer · Web3 Security**

<p align="center">
  <a href="https://kits.onlybugs05.xyz/"><img src="https://img.shields.io/badge/Starter%20Kits-9a3412?style=for-the-badge&logo=rocket&logoColor=f7f6f2" /></a>
  <a href="https://onlybugs05.xyz/"><img src="https://img.shields.io/badge/Writing-1a1916?style=for-the-badge&logo=readme&logoColor=f7f6f2" /></a>
  <a href="https://x.com/OnlyBugs05"><img src="https://img.shields.io/badge/X-@OnlyBugs05-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
  <a href="https://hackerone.com/onlybugs05"><img src="https://img.shields.io/badge/HackerOne-494649?style=for-the-badge&logo=hackerone&logoColor=white" /></a>
</p>

</div>

---

## Highlights

- **Emergent Ventures Grant Recipient** — Awarded for **`sol-fastlane`**, an open-source async Rust Solana RPC latency, slot-lag, and failover router.
- **Anchor v2 Open-Source Contributor** — PR #5352 on `otter-sec/anchor`.
- **ShieldPay v1.0.5 Security Credit** — Independently credited in release notes for 4 reproduced Solana payment-verification fixes.
- **Rust / Solana / Quant Tooling** — Building sBPF profilers, low-latency DEX data recorders, pure-Rust CLIs, and adversarial backtesting harnesses.

---

## Open-Source Projects

| Project | Stack | What It Does |
| :--- | :--- | :--- |
| **[sol-fastlane-rs](https://github.com/onlybugs05/sol-fastlane-rs)** *(EV Grant)* | Rust, Tokio, Solana RPC | Drop-in HTTP + WS failover proxy, singleflight read cache & slot-lag router ([site](https://sol-fastlane.hrushikeshjetti.tech/)) |
| **[sol-flame](https://github.com/onlybugs05/sol-flame)** | Rust, Mollusk SVM, DWARF | Zero-overhead sBPF Compute Unit & memory flamegraph profiler for Solana programs |
| **[tickstream-sample-data](https://github.com/onlybugs05/tickstream-sample-data)** | Rust, Parquet, Python | Free live `1,965`-row Hyperliquid + Binance USD-M Futures dataset (~12× Snappy Parquet compression) |
| **[perp-bot-adversarial-backtest](https://github.com/onlybugs05/perp-bot-adversarial-backtest)** *(MIT)* | Python, Quant | 19-day Hyperliquid L2 adversarial backtest (`191,520` book rows): `75% WR` → `-0.57R/trade`, `27/27` perturbations losing |
| **[vuln-vortex](https://github.com/onlybugs05/vuln-vortex)** | Python, Security | Automated reconnaissance & vulnerability scanning suite |

---

## Engineering Source Kits (`$29–$99`)

Source-available, zero secrets, **51/51 passing unit tests** + clean backend TypeScript, instant ZIP delivery via **Dodo Payments** (Card / Apple Pay / Google Pay):

- **[tickstream — Hyperliquid + Binance Recorder (`$59`, MIT)](https://kits.onlybugs05.xyz/tickstream-rust-recorder/)** — Pure-Rust WS-to-CSV/JSONL/Snappy Parquet recorder with gap detection & Linux x86_64 binary (`9/9 cargo test` passing).
- **[Hypernova Rust Execution Kit (`$59`)](https://kits.onlybugs05.xyz/hypernova-rust-execution-kit/)** — Async Tokio REST/WS perp engine, live Node.js dashboard, `audit.py` adversarial simulator (`26/26 cargo test` passing).
- **[SolSight RWA Mobile Kit (`$59`)](https://kits.onlybugs05.xyz/solsight-rwa-mobile-kit/)** — Native Android Expo + Solana MWA app + Express CoinGecko RWA/Jupiter proxy + SGT auth (`tsc --noEmit` passing).
- **[Lighter Zero-Fee Bot Kit (`$39`)](https://kits.onlybugs05.xyz/lighter-zero-fee-bot-kit/)** — Python `lighter-sdk` starter with Hyperliquid + Lighter WS feeds, dry-run default, 3-stage ratchet & risk governor (`5/5 pytest` passing).
- **[SolTerm — Rust + Solana Terminal (`$29`, MIT)](https://kits.onlybugs05.xyz/solterm-rust-solana-tui/)** — Pure-Rust developer TUI + scriptable `--json` CLI with offline Ed25519 & PDA deriver (`6/6 cargo test`). No `solana-cli` needed.
- **[All-Access Bundle — All 6 Kits (`$99`, save `$146`)](https://kits.onlybugs05.xyz/all-access-bundle/)** — All 5 paid kits + free **Catalyst-X Crypto News NLP Alert Kit** (`5/5 unittest` passing).

👉 **Storefront:** [kits.onlybugs05.xyz](https://kits.onlybugs05.xyz/) · **Writing & Free Tools:** [onlybugs05.xyz](https://onlybugs05.xyz/) · **X:** `@OnlyBugs05` · **Email:** `hrushikeshjetti13@gmail.com`

---

## Free Tools & Technical Guides
- **Calculators:** [Perp Slippage & Realized-R](https://onlybugs05.xyz/tools/perp-slippage-calculator/) · [Wilson Win-Rate CI](https://onlybugs05.xyz/tools/wilson-win-rate-calculator/) · [Solana SOL ↔ Lamports & Fees](https://onlybugs05.xyz/tools/solana-unit-converter/)
- **Guides:** [Adversarial Backtest Post-Mortem](https://onlybugs05.xyz/posts/adversarial-backtest-rust-perp-bot/) · [Backtesting Perp Bots Without Overfitting](https://onlybugs05.xyz/posts/how-to-backtest-perp-trading-bot-without-overfitting/) · [Pure-Rust Solana PDA & Ed25519](https://onlybugs05.xyz/posts/solana-pda-ed25519-curve-check-rust/) · [SolTerm Architecture](https://onlybugs05.xyz/posts/solterm-rust-solana-tui-cli/)

*Honest disclaimer: Trading starter kits are infrastructure software with dry-run defaults — no profitability or ROI is guaranteed.*
