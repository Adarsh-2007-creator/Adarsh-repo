# CFD & Compressible Flow Solvers

This repository contains Python/Jupyter Notebook implementations of fundamental Finite Volume Method (FVM), boundary layer, and compressible flow solvers written as part of my self-study in computational fluid dynamics.

## Contents

### 1. 1D Convection–Diffusion Schemes
* **`conv_diff_1D_CDS.ipynb`** — 1D steady convection–diffusion solver using the Central Differencing Scheme (CDS), examining Peclet number ($Pe$) stability limits.
* **`conv_diff_1D_02_UDS.ipynb`** — 1D steady convection–diffusion solver using the first-order Upwind Differencing Scheme (UDS) to compare against CDS.

### 2. 1D Heat Conduction (Finite Volume Method)
* **`1D_heat_conduction_no_heat_gen_FVM.ipynb`** — Steady-state 1D heat diffusion without volumetric heat generation discretized using FVM.
* **`1D_heat_conduction_heat_gen_FVM.ipynb`** — Steady-state 1D heat conduction with uniform internal heat generation.
* **`1_D_convective_BC_fin.ipynb`** — Heat transfer along a 1D fin with convective boundary conditions.

### 3. Laminar Boundary Layer Solver
* **`Laminar BL over flat plate.ipynb`** — Numerical solution of Prandtl's 2D steady incompressible laminar boundary layer equations over a flat plate on a non-uniform grid:
  * **Discretization:** 2nd-order CDS for both convective and viscous terms.
  * **Matrix Solver:** Tri-Diagonal Matrix Algorithm (TDMA).
  * **Validation:** Benchmarked against the similarity Blasius solution solved via the 4th-order Runge–Kutta (RK4) method.

### 4. Compressible Flow Relations
* **`Isentropic flow relations.ipynb`** — Quasi-1D isentropic gas dynamics relations for compressible nozzle flows across Mach number regimes.
* **`Oblique shock relations.ipynb`** — &theta;-&beta;-M relations and downstream property calculations across oblique shock waves.

## Tools & Libraries
* Python 3, NumPy, Matplotlib, Jupyter Notebook
