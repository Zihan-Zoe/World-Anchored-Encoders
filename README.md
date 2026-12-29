# World-Anchored Encoders (WAE)

### *World-Anchored Encoders for Unified Physical World Modeling*

[![Project Page](https://img.shields.io/badge/Project%20Page-Live-0F766E?style=for-the-badge)](https://zihan-zoe.github.io/World-Anchored-Encoders/)
[![Paper](https://img.shields.io/badge/Paper-alphaXiv%20Preprint-B31B1B?style=for-the-badge)](https://www.alphaxiv.org/abs/2612.world-anchored-physical-representation-learning)
[![Code](https://img.shields.io/badge/Code%20%26%20Checkpoints-Coming%20Soon-D97706?style=for-the-badge)](#status)

**Zihan Jin** · [GitHub (@Zihan-Zoe)](https://github.com/Zihan-Zoe)  
*University of Southern California*

---

> **Core Idea:** By anchoring directly to immutable real-world ground truth, JEPA models no longer collapse—requiring **zero SIGReg** ($\lambda_{\mathrm{reg}} \equiv 0$) and **zero observation decoder**. We show this single principle reaches far beyond embodied AI, transferring directly across **Classical Mechanics**, **Virtual Cells**, **Systems Neuroscience**, **Global Weather**, and **Turbulent Fluids**, and scaling to a single **5-in-1 Omni-WAE** foundation core.

<p align="center">
  <a href="https://zihan-zoe.github.io/World-Anchored-Encoders/">
    <img src="docs/assets/og_card.png" alt="World-Anchored Encoders Overview" width="100%">
  </a>
</p>

## Highlights

- **Zero Distributional Regularization ($\lambda_{\mathrm{reg}} \equiv 0$):** Anchoring representations to external interventions prevents collapse without isotropic Gaussian distortion (`SIGReg`), EMA teachers, or pixel reconstruction.
- **One Model, Four Scientific Queries:** Forward rollout & counterfactual intervention, stable backward hindcasting, spatiotemporal infilling, and one-pass inverse discovery inside one shared bidirectional masked Transformer.
- **Five Scientific Domains, Minute-Scale Single-GPU Training (15 s – 4.5 min):**
  1. **Classical Mechanics:** 0.07% cross-wall folding on raw-pixel TwoRoom, >90% top-2 phase-space recovery on Pendulum/Duffing, and emergent hidden-mass $F=ma$ (ID $R^2=+0.915$, $6.8\times$ internal latent intervention selectivity).
  2. **Virtual Cell (`Norman 2019` Perturb-seq):** Beats official `GEARS` ($37\times$ faster), `CPA`, and `Arc STATE`; lowest MSE (`0.0957`); unique one-pass inverse genetic target discovery (`54.6%` Recall@10).
  3. **Systems Neuroscience:** Beats official `CEBRA-Behavior` on Rat CA1, Macaque Area 2 ($+0.300$ Pos $R^2$), and Allen V1 2-Photon Calcium while adding bidirectional neural forecasting and artifact infilling.
  4. **Global Weather (`ERA5` 5.625°):** #1 global 2m surface temperature (`t2m`) vs. official `ClimaX` & `ClimODE`, stable $-24\text{h}$ hindcasting (vs. $6\times 10^5$ reversed-`ClimODE` explosion), and emergent land–ocean thermal inertia.
  5. **Turbulent Fluids (`2D Navier–Stokes`):** One bidirectional model ties two separate official `FNO`s, recovers unknown 2D forcing at $R^2=0.994$ (`0.082` RK4 solver replay), and charts the empirical Thermodynamic Arrow of Time.
- **Unified 5-in-1 `Omni-WAE`:** Single `15.8M` domain-agnostic core (`3.7×` smaller than 5 separate models, zero `domain_id` embeddings) with positive cross-domain transfer and frozen-core LODO transfer reaching up to `9.6×` the score of an equally frozen random core.

## Status

- [x] Project Page: **[https://zihan-zoe.github.io/World-Anchored-Encoders/](https://zihan-zoe.github.io/World-Anchored-Encoders/)**
- [x] Paper: **[alphaXiv preprint](https://www.alphaxiv.org/abs/2612.world-anchored-physical-representation-learning)**
- [ ] Training / evaluation code & pretrained checkpoints *(coming soon)*

## Citation

```bibtex
@misc{2612.world-anchored-physical-representation-learning,
  title={World-Anchored Encoders: Action-Anchored Physical Representation Learning from Raw Pixels},
  author={Zihan Jin},
  year={2026},
  publisher={alphaXiv},
  url={https://www.alphaxiv.org/abs/2612.world-anchored-physical-representation-learning},
}
```
