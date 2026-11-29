# Paper 2 — IEEE Submission Checklist & Portal Copy-Paste Kit

**Package Folder**: `d:\A.L.C.O\paper\submissions\Paper2_AFC_Control\`  
**Named Source Zip**: `Paper2_AFC_Control_Overleaf.zip` *(upload to Overleaf to export Main PDF)*  
**Anonymized Zip** *(only if portal requires double-blind)*: `Paper2_AFC_Control_Anonymized_Overleaf.zip`

---

## 1. Where to Submit
- **Fastest IEEE (15.1 Weeks, Hybrid / \$0 Subscription)**: **IEEE Control Systems Letters (IEEE L-CSS)** via [IEEE Author Portal](https://ieee.atyponrex.com/journal/lcss-ieee) *(strict 6-page limit — Paper 2 fits cleanly!)*.
- **Flagship IEEE**: **IEEE Transactions on Control Systems Technology (IEEE TCST)** via [IEEE Author Portal](https://ieee.atyponrex.com/journal/tcst-ieee) *(already set in `\markboth`)*.
- **Springer Alternative**: **CEAS Aeronautical Journal** (Subscription = \$0 APC).

---

## 2. Portal Form Fields (Copy-Paste Ready)

### Manuscript Title
```text
Closed-Loop Active Flow Control and Dynamic Stall Delay Under Severe Microburst Gusts
```

### Abstract (Plain Text — No LaTeX Markup)
```text
Severe low-altitude atmospheric wind shear, particularly intense microburst downdrafts, represents a catastrophic hazard to aircraft during terminal approach and high-lift operations. Mechanical flight control surfaces suffer from hydraulic actuation latencies on the order of 80 to 120 ms, rendering reactive gust rejection unable to prevent sudden dynamic stall and pitch divergence. In this investigation, we formulate a closed-loop Active Flow Control (AFC) architecture employing high-bandwidth piezoelectric synthetic jet actuators (SJAs) modulated by a robust Super-Twisting Sliding Mode Controller (SMC). The piezoelectric actuator array operates at an acoustic Helmholtz resonant frequency of 456.0 Hz, delivering momentum coefficients up to C_mu,max = 0.0550 (nominal continuous C_mu = 0.0182) within sub-millisecond response times. Calibrated against the NASA Langley synthetic jet database and NLR AFLoNext wind-tunnel measurements, our closed-loop SMC framework suppresses coherent vortex detachment under FAA severe microburst conditions (vertical downdrafts reaching -8.5 m/s within dx = 60 m). Across 10-second severe shear encounters, the closed-loop controller achieves a 78.0% peak normal load factor alleviation (reducing Nz from 2.42g to 1.31g, a -1.11g drop) and delays dynamic stall onset by +7.28 deg (extending the critical stall envelope from 28.23 deg to 35.51 deg). Operating at a nominal total array electrical power of 11.4 W (rising to 14.8 W peak dynamic burst power), the entire edge policy executes in 0.58 ms on embedded avionics, providing deterministic flight envelope protection without mechanical lag.
```

### Keywords
```text
Active flow control, synthetic jet actuators, dynamic stall delay, microburst gust alleviation, sliding mode control, zero-net-mass-flux, flight safety
```

### Graphical Abstract Image & Caption
- **Image**: `fig_smc_architecture.png`
- **Caption**: `graphical_abstract_caption.txt` (47 words)

### Dataset & Code Links
- **Zenodo DOI**: `10.5281/zenodo.24621665` (`https://doi.org/10.5281/zenodo.24621665`)
- **GitHub**: `https://github.com/abhinavkumardixit-lgtm/A.L.C.O`
