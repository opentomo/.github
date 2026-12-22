<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/opentomo/tomo/main/docs/assets/tomo-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/opentomo/tomo/main/docs/assets/tomo-logo-light.svg" />
    <img alt="OpenTomo — Open Medical Imaging Lakehouse" src="https://raw.githubusercontent.com/opentomo/tomo/main/docs/assets/tomo-logo-light.svg" width="380" />
  </picture>

  <p><strong>Open-source medical imaging lakehouse infrastructure</strong> built on Rust, Lance v2.2 (Blob V2), DICOMweb/DIMSE, HL7 FHIR R4, and Cornerstone3D.</p>

  <p>
    <a href="https://github.com/opentomo/tomo"><strong>Repository</strong></a> ·
    <a href="https://opentomo.github.io/tomo/"><strong>Website &amp; Docs</strong></a> ·
    <a href="https://opentomo.github.io/tomo/docs/deployment/"><strong>Deployment</strong></a> ·
    <a href="https://opentomo.github.io/tomo/docs/benchmarks/"><strong>Benchmarks</strong></a> ·
    <a href="https://github.com/opentomo/tomo/discussions"><strong>Discussions</strong></a>
  </p>
</div>

---

### Flagship Project: [Tomo](https://github.com/opentomo/tomo)

A single CPU-only binary combining:
- **Open Lakehouse Storage** — Lance v2.2 `Blob V2` packed pixel sidecars, MVCC time-travel, Parquet & Arrow IPC exports
- **Clinical Interop** — DICOMweb (`STOW-RS`, `QIDO-RS`, `WADO-RS`, `WADO-URI`, `UPS-RS`), DIMSE/TLS, and HL7 FHIR R4
- **Hybrid Search & SQL** — BM25 + 768-d vector search, embedded DataFusion SQL (`tomo query`), DuckDB, Apache Doris, and PyTorch `pylance`
- **Clinical Workstation** — React 19 + Cornerstone3D v4 viewer (2D Stack, 2-Up Compare Prior, 3D MPR, Volume 3D, SEG/GSPS overlays)

### Quickstart

```bash
docker run --rm -p 8090:8090 -e SEED_ON_START=true ghcr.io/opentomo/tomo:latest
```

---

<sub>Licensed under the Apache License, Version 2.0. Research / Non-Diagnostic Use Only — not FDA-cleared, CE-marked, or intended for primary clinical diagnosis.</sub>
