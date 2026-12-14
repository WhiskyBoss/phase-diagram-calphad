# CALPHAD 相圖計算 CALPHAD Phase Diagram

Schematic CALPHAD-style binary phase-diagram calculation for a hypothetical A–B system, in a single self-contained `index.html` (zero external dependencies, zh-Hant UI).

## Features
- Three phases (α A-rich solid, β B-rich solid, liquid L), each with a Gibbs energy curve G^φ(x,T): endmember terms + ideal mixing entropy RT[x ln x + (1−x) ln(1−x)] + Redlich–Kister excess term x(1−x)[L₀ + L₁(1−2x)]
- Equilibrium by global free-energy minimisation: lower convex hull of the sampled G curves = common-tangent construction; segment endpoints give equilibrium phase compositions, slope/intercept give chemical potentials μ_A, μ_B
- Lever-rule phase fractions, phase-fraction bar, equilibrium Gibbs energy
- T–x phase diagram computed point-by-point from the same model (one hull per temperature row), with current-state marker
- Sliders for temperature, overall composition x₀, liquid and solid interaction parameters L₀; preset state jumps (α+β, near-eutectic, all-liquid, α+L)
- `window.__app` exposes the pure core (`gibbs`, `gibbsDeriv`, `chemicalPotentials`, `lowerHull`, `equilibrium`, `leverRule`, `phaseDiagram`) for headless testing

## Disclaimer
示意熱力學模型／教學模型 (schematic thermodynamic teaching model). Non-profit educational use only. A–B is a hypothetical system with unassessed parameters; no pressure, magnetic, short-range-order, or sublattice models. Not for alloy design or process decisions.
