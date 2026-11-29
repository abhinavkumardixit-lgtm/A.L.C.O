# Paper 5 — Submission Checklist & Portal Copy-Paste Kit (Rated 8/10 Accept)

**Package Folder**: `d:\A.L.C.O\paper\submissions\Paper5_Continuous_Benchmarking\`  
**Named Source Zip**: `Paper5_Continuous_Benchmarking_Overleaf.zip` *(upload to Overleaf to export Main PDF)*  
**Anonymized Zip** *(only if portal requires double-blind)*: `Paper5_Continuous_Benchmarking_Anonymized_Overleaf.zip`

---

## 1. Where to Submit (All \$0 Subscription / Open-Tooling Options)
- **Selected Venue**: **Elsevier — *Engineering Applications of Artificial Intelligence (EAAI)*** via `https://www.editorialmanager.com/eaai/` *(choose **Subscription** publishing for \$0 APC)*.
  - Upload the **Overleaf-compiled `.pdf`** (or `Paper5_Continuous_Validation_Drift_Benchmarking.pdf`) under `Manuscript`.
  - Upload `highlights.pdf`, `fig_11benchmarks_crossval.png` (Graphical Abstract), `Paper5_Continuous_Benchmarking_Overleaf.zip` (`LaTeX Source`), and `cover_letter.pdf`.
- **Backup IEEE**: **IEEE TEVC** (`https://ieee.atyponrex.com/journal/tevc-ieee`).

---

## 2. Portal Form Fields (Copy-Paste Ready)

### Manuscript Title
```text
Automated Multi-Dataset Continuous Validation and Drift-Aware Benchmarking for Multi-Physics Co-Design
```

### Abstract (Plain Text — No LaTeX Markup)
```text
Continuous evolutionary co-design of multi-physics systems requires constant expansion across heterogeneous physical regimes while preventing catastrophic forgetting, metric drift, and Pareto frontier degradation. In complex aerospace design spaces spanning compressible Navier-Stokes flows, radar cross-section (RCS) electromagnetics, infrared thermal signatures, and propulsion integration, incremental fine-tuning of neural surrogates routinely degrades accuracy on previously validated baseline datasets. In this investigation, we establish an automated, drift-aware continuous validation framework anchoring continuous evolutionary optimization across 11 authoritative physical and computational fluid benchmarks. The validation harness incorporates automated non-regression gating logic (epsilon_d <= 0.005) and Elastic Weight Consolidation (EWC) driven by the Fisher Information Matrix (FIM) spectrum (lambda_i ~ i^-1.85), mathematically protecting parameter subspaces critical to fundamental conservation laws. We demonstrate the framework across an extensive 40.63-hour co-design campaign exceeding 40,000 live telemetry cycles (Cycle 41,353+, Fitness 210.709). Statistical Process Control (SPC) Shewhart 3-sigma monitoring confirms zero regression, bounding Population Stability Index (PSI <= 0.041, well below the strict 0.05 drift threshold) and Kolmogorov-Smirnov test statistics (p >= 0.65). The automated pipeline guarantees that aerodynamic gains (L/D = 14.014, +31.21%) and stall delay margins (35.51 deg, +7.28 deg) are achieved with verifiable mathematical reproducibility and zero domain forgetting.
```

### Keywords (Semicolon-Separated, 6 Keywords)
```text
Continuous validation; drift-aware benchmarking; catastrophic forgetting; elastic weight consolidation; multi-physics co-design; statistical process control
```

### Graphical Abstract & Dataset Links
- **Image**: `fig_11benchmarks_crossval.png`
- **Caption**: `graphical_abstract_caption.txt` (37 words)
- **Zenodo DOI**: `https://doi.org/10.5281/zenodo.24621665`
- **GitHub**: `https://github.com/abhinavkumardixit-lgtm/A.L.C.O`
