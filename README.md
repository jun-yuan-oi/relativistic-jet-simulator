# Relativistic Jet & Doppler Beaming Simulator

## Goal
Create a Python-based model to demonstrate the relativistic effects known as **Doppler beaming** and **apparent superluminal motion** for twin Astrophysical jets from sources such as active galactic nuclei (AGN). 

## Timeline
- **Project Start Date:** Nov 30, 2026
- **Planned Completion Date:** Jan 10, 2027

## Simulation Features & Outputs
- Core Equations (Lorentz Factor, Doppler Factor, Apparent Speed)
- Parameter sweeps across jet speed and viewing angle
- Graphical Comparisons

## Main Variables
- `β = v/c`: Velocity of the jet in units of c (e.g., `0.9` means 90% c).
- `γ = 1 / √(1 - β²)`: Lorentz factor (the magnitude of the effects of special relativity at high speeds).
- `θ`: Viewing angle of the approaching jet from the line of sight (in degrees). `180-θ` for the receding jet.
- `δ = 1 / γ(1 - βcosθ)`: Relativistic Doppler factor, controlling frequency and relativistic beaming.
- `βₐₚₚ = (βsinθ) / (1 - βcosθ)`: The apparent speed of the jet across the sky in units of `c`.

## What I've Done So Far
- **Dec 1, 2026:** Python loops and lists are covered in the Kaggle course. For my first try, I wrote a function for the Lorentz factor. It worked great.
- **Dec 5, 2026:** Added Doppler factor, brightness ratio functions for receding/approaching and apparent speed functions to the repository. The plotting tools for the visualizations use both Numpy and Matplotlib. There's a comparison of speed and angle vs speed of the jet using 3 different values.
- **Dec 6, 2026:** Used fine angular grids and verified that my numerical peak matches the analytical ones. It does (cos θₘₐₓ = β, sin θₘₐₓ = 1/γ and βₐₚₚ,ₘₐₓ = γβ). Added the peak directly to the curve and added a summary table that looks nice to compare Doppler factors and apparent speeds at various viewing angles.
- **Dec 7, 2026:** Core functions in the repository include boundary checks. I also implemented vectors for peak detection in both sweep directions.
- **Dec 9, 2026:** Wrote `doppler_factor_np`, `brightness_ratio_np`, and `apparent_beta_np` and added them to the repo. Calculated and plotted the range of superluminal jet viewing angles (superluminal viewing-angle windows) for three different jet speeds (β = `0.7`, `0.85`, and `0.95`) ,and shaded the superluminal window for the  β = `0.95` curve.
- **Dec 10, 2026:** Plotted approaching and receding jet Doppler beaming factors `δ³ₐₚₚ` and `δ³ᵣₑ꜀` as a function of the viewing angle (0°-180°), with a log scale. Made plots to compare the beaming of an approaching jet with different values of β, with a fixed p=3 (where β = 0.60, 0.85, 0.95). Added an analysis of the forward beaming of jets as the speed increases.
- **Dec 11, 2026:** Plotted side by side approaching vs. receding jet beaming factors with different values of p, for fixed speed β = 0.95. Made a table of values and a written explanation for non-expert users. Prepared a new second notebook to make sure it runs correctly and added structure and headings for ease of use. Deleted duplicate code and addressed broken references. Verified a linear run.
  
## Key Takeaways
- **Peak Apparent Superluminal Motion:** Viewing angle (θ) is not proportional to apparent transverse speed. Transverse speed is 0 at θ = 0, peaks at `βₐₚₚ,ₘₐₓ = γβ`, where `cosθₘₐₓ = β`. Our numerical simulations for β = `0.95` show a close approximation (`θ = 18.23°`) and (`βₐₚₚ,ₘₐₓ = 3.0424c`). These agree with the analytical solution.
- **Strong Angular & Beaming Sensitivity:** Small β values of relativistic jet speeds lead to dramatic jet asymmetry with strong relativistic beaming. With a smaller viewing angle (10°) at β = `0.95`, `βₐₚₚ=2.56`, `δₐₚₚ = 4.85`, and the brightness ratio with p = `3` becomes `27108.6`. As we increase the viewing angle to `60°`, `βₐₚₚ=1.57`, `δₐₚₚ = 0.59` and the brightness ratio decreases significantly to `22.2`.

## Repository Structure & How to Run
- `relativistic-jet-simulation.ipynb`: Overview, constraints, Markdown summary, and simulations with NumPy and Matplotlib that highlight the effects of changing parameters, superluminal viewing angle intervals, and comparison of various jet speed parameters.
- `relativistic-jet-simulation-draft-only.ipynb`: An exploratory notebook. This notebook keeps all early tests, including those where the jet speed parameter was varying and scalar calculations were used. 
- **Requirements:** Python 3, `numpy`, and `matplotlib` (including `math` module). 
- **How to Run:** To open the simulation in your notebook, just launch `relativistic-jet-simulation.ipynb` using Jupyter, Google Colab, or Kaggle Notebooks, and then simply hit "Run" in all of the cells.
