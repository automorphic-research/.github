# Automorphic Research (得一研究)

> **Open-source quantitative data verification lab.**  
> Fail-closed point-in-time causality, entity identity audits, and reproducible primary-source SEC EDGAR evidence.

---

## Start here
[Open Issue 002](https://automorphic-research.github.io/daily-essence/002.html) or inspect the [BLS release table](https://automorphic-research.github.io/daily-essence/payroll-vintages.csv). For September 2026, take the latest row published at or before 2026-11-06T13:30:00Z. Its 60,000 jobs clear a strict 50,000 cutoff (one match) and equal 60,000 (zero matches above it). Publication time does not establish receipt time.

[Replay releases](https://github.com/automorphic-research/macro-clock-us) · [Check issuer identity](https://github.com/automorphic-research/pit-spine-us) · [Inspect SEC comparisons](https://github.com/automorphic-research/accounting-revisions-us)
[Website](https://automorphic-research.github.io/) · [Archive](https://automorphic-research.github.io/daily-essence/) · [RSS](https://automorphic-research.github.io/daily-essence/feed.xml) · [Report a 002 discrepancy](https://github.com/automorphic-research/daily-essence/issues/new?template=vintage-check.yml)

## Flagship Repositories

| Repository | Scope | License | Status |
|---|---|---|---|
| [`pit-spine-us`](https://github.com/automorphic-research/pit-spine-us) | **`automorphic-pit`**: Fail-closed US equity PIT & ticker-reuse auditor CLI/CI gate (`automorphic-pit demo`), curated SEC EDGAR evidence builder, stdlib read-only MCP server, and Report #001 (PyPI: [`automorphic-pit`](https://pypi.org/project/automorphic-pit/) · DOI: [`10.5281/zenodo.25014068`](https://doi.org/10.5281/zenodo.25014068)) | Code: `MIT`<br>Compilation: `CC BY 4.0` | **v0.1.1 Released** |
| [`accounting-revisions-us`](https://github.com/automorphic-research/accounting-revisions-us) | **`automorphic-revisions`**: Heuristic US SEC XBRL comparative-change & filing red-flag ledger (`15,854` filtered CIKs, `17.7 MB` Parquet preview on Hugging Face — see README for documented preview caveats & ASC 205-20 negative controls) | Code: `MIT`<br>Compilation: `CC BY 4.0` | **v0.1.0-preview** |
| [Macro Clock US](https://github.com/automorphic-research/macro-clock-us) | Replay US payroll and retail vintages by timestamp. [Try the retail example](https://automorphic-research.github.io/daily-essence/004.html) | MIT code | Offline pilot |
| [Daily Essence](https://github.com/automorphic-research/daily-essence) | [Interactive research notes](https://automorphic-research.github.io/daily-essence/) · Reconstruct which sources were public at a given time. | MIT code | Public pilot |

Companion Parquet datasets on Hugging Face: [`huggingface.co/automorphic-research`](https://huggingface.co/automorphic-research) · Homepage: [`automorphic-research.github.io`](https://automorphic-research.github.io)

---

## Creator & Maintainer

**[`alex10change`](https://github.com/alex10change)** · **Founder, Automorphic Research（创始人 · 得一研究）**

Maintains Automorphic Research's open-source SEC EDGAR data verification tooling, provenance manifests, and reproducible methodology reports.  
**Collaboration focus**: Quantitative research & point-in-time data engineering — welcoming both institutional teams and independent researchers to exchange ideas, report verifiable data counterexamples, or collaborate on historical identifier mapping, filing lineage, and CI verification.
- Public counterexamples & bug reports: open a GitHub Issue in the relevant repository
- Research exchange & security disclosures: `automorphic.ops@gmail.com`

---

## Research Ethos

Named after **automorphic forms** — structures invariant under nonlinear symmetry transformations — and **cuspidal** forms that strip away trivial drift so only genuine orthogonal structure survives. We apply four invariants to quantitative data infrastructure:
1. **Point-in-Time Causality (`as_of` / `available_at`)**: Explicit UTC timestamps and configurable policy dissemination buffers rather than silent same-day look-ahead.
2. **Entity-Level Integrity**: Distinguish legal issuers (`CIK`) from recycled tickers (`BBBY`, `DELL`, `ARM`); fail closed (`ABSTAIN` exit `2`) on missing or ambiguous provenance.
3. **Clean-Room Reproducibility**: Public artifacts are built from official public sources with deterministic SHA-256 manifests and no proprietary exchange feed redistribution.
4. **Honest Boundaries**: Unknown dates are labeled `unknown`; preview caveats and negative controls are documented alongside code.

---

## Governance & Scope Boundary

- **Open-Source Research & Tooling Only**: Automorphic Research publishes open-source software, curated public regulatory metadata indices, and objective methodological research.
- **No Investment Advice / No Capital Solicitation**: Nothing in this organization constitutes investment advice, a securities recommendation, portfolio management, a fund rating, or an offer/solicitation to manage assets or raise capital in Hong Kong or any other jurisdiction.
- **Policies**: [`DATA_PROVENANCE.md`](../DATA_PROVENANCE.md) · [`FELLOWS.md`](../FELLOWS.md) · [`SECURITY.md`](../SECURITY.md)
