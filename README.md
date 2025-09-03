# Numerical Solutions of Elliptic and Parabolic PDEs (FDM & FEM)

## 📌 Project Overview
This project (ME685: Applied Numerical Methods, IIT Kanpur) presents a **comprehensive numerical study of elliptic and parabolic PDEs** using both the **Finite Difference Method (FDM)** and the **Galerkin Finite Element Method (FEM)**.  
The work spans classical 1D benchmark problems, higher-order beam equations, and 2D heat conduction, with detailed convergence studies and validation against analytical solutions.

## 🛠️ Problems Studied
- **1D Elliptic PDEs**
  - Plane Poiseuille flow (constant viscosity) using Galerkin FEM.
  - 1D Poisson equation with Dirichlet boundary conditions.
  - Variable-coefficient Poisson equation solved with quadratic (P2) elements.
  - Convection–diffusion–reaction equation with variable coefficients and mixed BCs.

- **Higher-Order BVPs**
  - Euler–Bernoulli beam bending under:
    - Point load (Gaussian approximation).  
    - Uniform distributed load.  
    - Linearly varying load.  
    - Buckling under axial load.  

- **2D Elliptic PDEs**
  - Steady-state Laplace equation solved using:
    - Jacobi iteration.  
    - Gauss–Seidel iteration.  
    - Successive Over-Relaxation (SOR).  

- **2D Parabolic PDEs**
  - Transient heat conduction using **FTCS scheme**.  
  - Comparison with steady-state FDM results.

## 📊 Key Results
- **FEM (Galerkin Method)**
  - Reproduced analytical velocity and temperature profiles with second-order convergence.  
  - Quadratic elements showed faster error decay for variable-coefficient problems.  
  - Correctly handled Dirichlet, Neumann, and Robin boundary conditions.  

- **Beam Problems**
  - Captured deflection and buckling shapes with Galerkin modal basis.  
  - Uniform load → rapid convergence.  
  - Point load → smoothing required; error plateau observed.  

- **FDM (Iterative Solvers)**
  - Jacobi: slowest convergence (>6000 iterations).  
  - Gauss–Seidel: ~2× faster.  
  - SOR: best convergence; optimal ω ≈ 1.8.  

- **2D Heat Conduction**
  - Non-uniform Dirichlet BCs produced asymmetric but physically consistent temperature fields.  
  - FTCS transient solutions smoothly converged to steady-state.  
