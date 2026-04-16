# 🔬 Diamond Maser Designer | NV-Center Resonator at 2.87 GHz

[![DOI](https://img.shields.io/badge/DOI-10.1103/PhysRevA.111.053714-blue)](https://doi.org/10.1103/PhysRevA.111.053714)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2022b+-orange.svg)](https://www.mathworks.com/)

Interactive web-based parameter explorer for designing room-temperature diamond masers based on the quantum theory by **Zollitsch & Breeze (2025)**.

## 📖 About

This tool implements the theoretical framework from **Physical Review A 111, 053714 (2025)** - "Quantum theory of the diamond maser: Stimulated and superradiant emission". It allows researchers to:

- **Design split-ring/hairpin resonators** for NV-center diamond masers
- **Optimize critical coupling** (β ≈ 1) for maximum output power
- **Calculate key metrics**: Cooperativity (C), Purcell factor (F_m), Q-factor
- **Visualize magnetic field distribution** with 2.1mm x 2.1mm diamond sweet spot
- **Real-time parameter sweeps** showing how changes affect S-parameters

## 🎯 Key Features

| Feature | Description |
|---------|-------------|
| **Target Frequency** | 2.87 GHz (NV-center zero-field splitting) |
| **Substrate** | Sapphire (εᵣ = 9.4-10.0, tanδ = 4×10⁻⁵) |
| **Resonator Type** | Split-Ring / Hairpin (λ/2) |
| **Sweet Spot** | 2.1mm × 2.1mm for diamond placement |
| **Coupling** | Critical coupling (β≈1) for optimal power transfer |

## 🚀 Live Demo

Visit the live tool: **[https://yourusername.github.io/diamond-maser-designer](https://yourusername.github.io/diamond-maser-designer)**

## 📊 Parameters You Can Tune

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Target Frequency | 2.5-3.2 GHz | 2.87 GHz | NV-center resonance |
| Substrate εᵣ | 5-15 | 10.0 | Dielectric constant |
| Ring Radius | 3-8 mm | 5.0 mm | Resonator size |
| Coupling Gap | 0.05-0.5 mm | 0.15 mm | Feedline coupling |
| Q-factor (Loaded) | 500-20000 | 5000 | Cavity quality |
| Spin Concentration | 10¹⁵-10¹⁸ cm⁻³ | 5×10¹⁶ | NV-center density |
| Optical Pump Rate | 10-500 s⁻¹ | 200 s⁻¹ | Laser pumping |

## 📈 Output Metrics

The tool calculates in real-time:

- **Collective Cooperativity (C)** - Must be >1 for masing
- **Purcell Factor (F_m ∝ Q/V_m)** - Enhancement of emission
- **Unloaded Q (Q₀)** - Intrinsic cavity quality
- **Threshold Pump Rate (w_thr)** - Minimum pump for masing
- **Mode Volume (V_m)** - Magnetic field confinement

## 🔬 Theoretical Background

Based on the Tavis-Cummings Hamiltonian and master equation approach:
