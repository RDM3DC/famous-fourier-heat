# Fourier Heat Equation

*Diffusion with Phase-Lift curvature-salience source*

**ID:** `famous-fourier-heat`  
**Tier:** famous  
**Units:** OK  
**Theory:** PASS  

## Equation

$$
\partial_t u=\alpha\nabla^2 u + \kappa(x,t)\,u,\quad \kappa=\lambda\,\mathcal K[\theta_R]
$$

## Description

Fourier's heat equation augmented with a curvature-salience source term. The coefficient κ is derived from the Phase-Lift curvature K[θ_R], making regions of high phase curvature act as local heat sources. This models phase-aware diffusion.

## Assumptions

- The curvature-salience coupling λ is small enough for perturbative treatment.
- θ_R is smooth enough for K[θ_R] to be computed.
- Standard boundary and initial conditions apply.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
