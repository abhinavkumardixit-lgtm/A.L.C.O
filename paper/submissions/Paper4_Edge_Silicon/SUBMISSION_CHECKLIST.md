# Paper 4 — Submission Checklist & Portal Copy-Paste Kit (Rated 9/10 Accept)

**Package Folder**: `d:\A.L.C.O\paper\submissions\Paper4_Edge_Silicon\`  
**Named Source Zip**: `Paper4_Edge_Silicon_Overleaf.zip` *(upload to Overleaf to export Main PDF)*  
**Anonymized Zip** *(only if portal requires double-blind)*: `Paper4_Edge_Silicon_Anonymized_Overleaf.zip`

---

## 1. Where to Submit (All \$0 Subscription Options)
- **Selected Venue**: **Elsevier — *Integration* (`Integration, the VLSI Journal`)** via `https://www.editorialmanager.com/vlsi/` *(choose **Subscription** publishing for \$0 APC)*.
  - Upload the **Overleaf-compiled `.pdf`** under `Manuscript`.
  - Under `Optional / Supplementary`, select `LaTeX Source` / `Cover Letter` to upload `Paper4_Edge_Silicon_Overleaf.zip` and `cover_letter.pdf`.
- **Backup IEEE**: **IEEE TVLSI** (`https://ieee.atyponrex.com/journal/tvlsi-ieee`).

---

## 2. Portal Form Fields (Copy-Paste Ready)

### Manuscript Title
```text
Sub-Millisecond Quantized (INT8) Edge Inference and Resonant Piezoelectric Driver for Real-Time Fluid-Structure Control
```

### Abstract (Plain Text — No LaTeX Markup)
```text
Real-time closed-loop aerodynamic boundary layer and stall suppression requires sub-millisecond edge decision latencies alongside high-voltage (200 Vpp) dynamic actuator excitation. Conventional deep neural surrogates and floating-point GPU pipelines incur 7 to 25 ms latencies and dissipate 60 to 450 W, making them unsuitable for SWaP-constrained autonomous aerospace systems. Furthermore, hard-switched driving of capacitive piezoelectric actuator loads (45 nF per slot) results in severe reactive power dissipation. In this paper, we present an integrated hardware-software architecture for real-time fluid-structure control. First, we formulate a symmetric INT8 post-training quantization pipeline governed by layer-wise Hessian eigenspectrum analysis, compressing a 22.8M-parameter Fourier neural operator and a 0.42M-parameter control policy to achieve a deterministic 0.58 ms inference latency on an embedded NVIDIA Jetson Orin NX (20.0 W TDP, consuming 11.60 mJ per inference pass) with less than 0.08% L2 accuracy loss. Second, we design and validate a synthesizable 28nm systolic tensor accelerator executing the policy in 82 us at 1.25 W TDP (consuming 102.5 uJ). Third, we introduce a Class-D Zero-Voltage-Switching (ZVS) resonant power driver featuring an inductive energy-recycling tank (L = 0.338 H aggregate / 2.71 H per-slot) operating at 456.0 Hz resonance with 94.2% electrical efficiency. By recycling 94.2% of the reactive capacitive energy, total 8-actuator array electrical dissipation (including acoustic load and switching overhead) is contained to 11.4 W nominal (14.8 W peak burst power). The architecture guarantees deterministic worst-case execution time (WCET) without timing jitter.
```

### Keywords
```text
Edge AI, INT8 quantization, systolic arrays, piezoelectric actuators, zero-voltage switching, resonant power driver, worst-case execution time, active flow control
```

### Graphical Abstract & Dataset Links
- **Image**: `fig_monochrome_silicon_architecture.png`
- **Caption**: `graphical_abstract_caption.txt` (43 words)
- **Zenodo DOI**: `10.5281/zenodo.24621665` (`https://doi.org/10.5281/zenodo.24621665`)
- **GitHub**: `https://github.com/abhinavkumardixit-lgtm/A.L.C.O`
