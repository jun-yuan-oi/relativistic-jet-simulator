# Relativistic Jet & Doppler Beaming Simulator

## Project Goal
Build a Python simulation modeling twin relativistic astrophysical jets (such as from an active galactic nucleus) to explore **Doppler beaming** (brightness asymmetry between approaching and receding jets) and **apparent superluminal motion** across varying jet speeds and viewing angles.

## Timeline
- **Start Date:** November 30, 2026
- **Target Completion Date:** January 10, 2027

## Planned Modules & Outputs
- Core special relativity formulas (Lorentz factor, Doppler factor, apparent transverse speed)
- Parameter sweeps across jet speed and viewing angle
- Visualizations and summary comparisons

## Core Variables
- `β = v/c`: Jet speed as a fraction of the speed of light (for example, `0.9` means 90% of light speed).
- `γ = 1 / √(1 - β²)`: Lorentz factor, which measures how strongly special relativity affects high-speed motion.
- `θ`: Viewing angle (in degrees) between the approaching jet and the observer's line of sight (`180 - θ` for the receding jet).
- `δ = 1 / γ(1 - βcosθ)`: Relativistic Doppler factor, which controls frequency shift and relativistic beaming intensity.
- `βₐₚₚ = (βsinθ) / (1 - βcosθ)`: Apparent transverse speed across the sky in units of `c`.

## Progress So Far
- **Dec 1, 2026:** Completed Kaggle lessons on lists and loops, and tested a first Python function and loop for the Lorentz factor (`γ`).
- **Dec 5, 2026:** Implemented Python functions for the Doppler factor (`delta`) and apparent transverse speed (`βₐₚₚ`), modeled approaching vs. receding brightness ratios (`p = 2` and `p = 3`), and built `Matplotlib` & `NumPy` (`np.linspace`) visualizations comparing linear vs. logarithmic beaming scales and apparent speeds across multiple jet speeds (`β = 0.7, 0.9, 0.95`).
- **Dec 6, 2026:** Numerically located the peak apparent superluminal speed and angle across fine angular grids, verified results against the analytical expressions (cosθₘₐₓ = β, sinθₘₐₓ = 1/γ, and βₐₚₚ,ₘₐₓ = γβ), plotted the peak directly on the curve, and added a formatted summary table comparing apparent speed, approaching Doppler factor, and brightness ratios across viewing angles.
- **Dec 7, 2026:** Organized core relativity functions with boundary-angle checks (`0°`, `90°`, `180°`), and vectorized angle sweeps and peak detection using `NumPy` (`np.linspace` and `np.argmax`).
- **Dec 9, 2026:** Implemented vectorized NumPy functions (`doppler_factor_np`, `brightness_ratio_np`, `apparent_beta_np`), calculated superluminal viewing-angle windows across jet speeds (β = `0.7`, `0.85`, `0.95`), and plotted the shaded window curve.
- **Dec 10, 2026:** Modeled and plotted approaching vs. receding Doppler beaming factors `δ³ₐₚₚ` and `δ³ᵣₑ꜀` separately across viewing angles (`0° to 180°`) on a logarithmic scale, compared approaching jet beaming across multiple speeds (`β = 0.60, 0.85, 0.95` for `p = 3`), and documented the physical takeaway on forward beaming concentration and curve crossovers.
- **Dec 11, 2026:** Modeled and plotted approaching vs. receding beaming factors for exponents `p = 2` and `p = 3` side-by-side (at `β = 0.95`) with a comparison table and plain-language summary. A clean second notebook was also created, organized with section Markdown headings, removed redundant test cells, fixed hidden dependencies, and verified a top-to-bottom run.
  
## Key Takeaways
- **Peak Apparent Superluminal Motion:** Apparent transverse speed is not monotonic with viewing angle θ. It rises from zero at θ = 0°, reaches a maximum when cosθₘₐₓ = β (equivalently sinθₘₐₓ = 1/γ), and peaks at βₐₚₚ,ₘₐₓ = γβ. For β = 0.95, the numerical grid search (`18.23°`, `3.0424c`) closely matches the analytical peak (`18.19°`, `3.0424c`).
- **Strong Angular & Beaming Sensitivity:** At β = 0.95, smaller viewing angles produce much stronger relativistic beaming and brightness asymmetry between approaching and receding jets (e.g., at 10°, βₐₚₚ = 2.56c, δₐₚₚ = 4.85, and the p = 3 brightness ratio reaches `27108.6`, falling to `1.57c`, `0.59`, and `22.2` at 60°).

## Repository Structure & How to Run
* **`lorentz-factor-jet-setup.ipynb`**: Main Kaggle notebook containing the core special relativity functions, `NumPy` parameter sweeps, analytical peak verification, and `Matplotlib` visualizations.
* **Requirements**: Python 3 with `numpy` and `matplotlib` .Standard `math` library is also used.
* **How to Run**: Open the `.ipynb` file in Kaggle Notebooks/ Google Colab/ a local Jupyter environment and run the cells sequentially from top to bottom.
