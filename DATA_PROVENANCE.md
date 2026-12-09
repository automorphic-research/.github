# Data Provenance & Clean-Room Policy

Automorphic Research adheres to a strict **Clean-Room Provenance Policy** for all public repositories and datasets.

## 1. Permitted Sources Only
- Publicly distributed datasets and evidence registries are built **exclusively** from publicly permitted primary sources (such as official U.S. SEC EDGAR submissions APIs) via open, reproducible scripts included in the repository.
- We do **not** redistribute proprietary exchange market data (NYSE, Nasdaq, OPRA, CME) or third-party licensed commercial databases.
- Users wishing to combine our public evidence registries with commercial price/options feeds must supply their own licensed data locally (**BYOD — Bring Your Own Data**).

## 2. Explicit Three-Layer Financial Identity Separation
We never conflate:
1. **Legal Issuer / Filer (`CIK`)**: An SEC reporting registrant. A single issuer may have multiple share classes, ADRs, ETNs, or ETF series/classes.
2. **Security**: A distinct tradable financial instrument.
3. **Ticker Symbol (`Ticker`)**: A mutable, reusable trading venue label.

## 3. Honest Timestamp & Delisting Semantics
- **Filing Acceptance ≠ Public Dissemination**: Per SEC EDGAR documentation, public web availability typically trails acceptance timestamps by 1–3 minutes (and longer during peak load). Our bi-temporal auditor enforces a configurable dissemination buffer (default: 5 minutes) rather than treating acceptance seconds as instantaneously executable intraday timestamps.
- **SEC Deregistration ≠ Exchange Last Trading Day**: Form 25 exchange delisting generally takes effect 10 days after filing (Section 12(b) deregistration typically 90 days); Form 15 governs reporting obligation suspension; trading halts often occur earlier while OTC trading may continue afterward. Where an exact exchange last trading day or delisting return cannot be proven from cited primary sources, we explicitly record `unknown` instead of fabricating dates.
- **Fail-Closed Abstention (`ABSTAIN`)**: When required provenance columns (`available_at`, entity IDs, or reference universe bounds) are absent or ambiguous, our auditors return `ABSTAIN` or `FAIL`—never a silent `PASS`.

## 4. Licensing
- **Source code**: `MIT License`
- **Public-domain evidence indices & documentation**: `CC BY 4.0` (so individual researchers, universities, and institutional buy-side engineering teams can adopt and integrate with zero non-commercial licensing friction).
