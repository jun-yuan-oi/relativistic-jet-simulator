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
- `beta = v/c`: Jet speed as a fraction of the speed of light (for example, `0.9` means 90% of light speed).
- `gamma = 1 / sqrt(1 - beta^2)`: Lorentz factor, which measures how strongly special relativity affects high-speed motion.
- `theta`: Viewing angle (in degrees) between the approaching jet and the observer's line of sight (`180 - theta` for the receding jet).
- `delta = 1 / (gamma * (1 - beta * cos(theta)))`: Relativistic Doppler factor, which controls frequency shift and relativistic beaming intensity.
- `beta_app = (beta * sin(theta)) / (1 - beta * cos(theta))`: Apparent transverse speed across the sky in units of `c`.

## Progress So Far
- **Dec 1, 2026:** Completed Kaggle lessons on lists and loops, and tested a first Python function and loop for the Lorentz factor (`gamma`).
- **Dec 5, 2026:** Implemented Python functions for the Doppler factor (`delta`) and apparent transverse speed (`beta_app`), modeled approaching vs. receding brightness ratios (`p = 2` and `p = 3`), and built `Matplotlib` & `NumPy` (`np.linspace`) visualizations comparing linear vs. logarithmic beaming scales and apparent speeds across multiple jet speeds (`beta = 0.7, 0.9, 0.95`).
