# Automorphic Research (得一研究)

> **Open-source quantitative data verification lab.**  
> Strict point-in-time causality, entity identity integrity, cost realism, and reproducible falsification.

---

## Research Ethos

In modern mathematics, **automorphic forms** remain structurally invariant under nonlinear symmetry group transformations, bridging discrete arithmetic structures and continuous spectral decompositions—while **cuspidal** forms strip away trivial constant drift so only genuine orthogonal oscillations remain.

We apply that same discipline to quantitative research infrastructure:
1. **Point-in-Time Causality (`as_of` / `available_at`)**: Never leak future filings, restatements, or intraday dissemination lags into historical decisions.
2. **Entity-Level Integrity**: Distinguish legal issuers (`CIK`), securities, and recycled tickers; fail closed on ambiguity instead of silently stitching unrelated corporate histories.
3. **Clean-Room Reproducibility**: Every public dataset and audit check is rebuilt from scratch using publicly permitted primary sources with verifiable source citations and SHA-256 manifests.
4. **Honest Falsification**: Document negative findings and data failure modes as rigorously as positive hypotheses.

---

## Flagship Repositories

| Repository | Scope | License | Status |
|---|---|---|---|
| [`pit-spine-us`](https://github.com/automorphic-research/pit-spine-us) | **`automorphic-pit`**: US equity PIT & ticker-reuse auditor CLI/CI gate, clean-room SEC EDGAR evidence builder, read-only MCP server, and Report #001 (DOI: [`10.5281/zenodo.25014069`](https://doi.org/10.5281/zenodo.25014069)) | Code: `MIT`<br>Data: `CC BY 4.0` | **v0.1.0 Released** |
| [`accounting-revisions-us`](https://github.com/automorphic-research/accounting-revisions-us) | **`automorphic-revisions`**: Full-universe 15,854-issuer US SEC XBRL silent financial revision ("Little-r" vs. "Big-R") & 143,990 accounting red-flag bi-temporal ledger (`17.7 MB` Parquet on HF) | Code: `MIT`<br>Data: `CC BY 4.0` | **v0.1.0 Active** |

Companion Parquet datasets (DuckDB `hf://` ready): [`huggingface.co/automorphic-research`](https://huggingface.co/automorphic-research)

---

## Governance & Regulatory Boundary

- **Research & Open-Source Tooling Only**: Automorphic Research publishes open-source software, public-domain data provenance indices, and objective methodological research.
- **No Investment Advice / No Capital Solicitation**: Nothing in this organization constitutes investment advice, a securities recommendation, a fund rating, or an offer/solicitation to manage assets or raise capital in Hong Kong or any other jurisdiction.
- **Data Provenance Policy**: See [`DATA_PROVENANCE.md`](../DATA_PROVENANCE.md).
- **Research Fellows & Collaboration**: See [`FELLOWS.md`](../FELLOWS.md).
- **Security & Data-Error Disclosure**: See [`SECURITY.md`](../SECURITY.md) (`automorphic.ops@gmail.com`).
