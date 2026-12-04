<img src="assets/banner_lab.png" alt="Isosurfaces of vorticity magnitude in a compressible Taylor-Green vortex, coloured by dilatation" width="100%">

The Bay–Yearick Lab is a two-PhD research group from the University of Illinois Urbana-Champaign. We develop high-order PDE discretizations for CFD and thermal-fluid problems, GPU-native sparse and matrix-free solvers in C++, Python and CUDA, and the mathematics of machine learning: scientific ML, scaling laws, and reinforcement learning for LLM reasoning.

### People

- **Yong Yi Bay, PhD.** PhD and MS in Computational Aerospace Engineering, University of Illinois Urbana-Champaign. [GitHub](https://github.com/yongyibay) · [LinkedIn](https://www.linkedin.com/in/yong-yi-bay) · yongyibay@gmail.com
- **Kallie Yearick, PhD.** PhD and MS in Quantitative Psychology, University of Illinois Urbana-Champaign. [GitHub](https://github.com/kyearick) · [LinkedIn](https://www.linkedin.com/in/kallie-yearick) · kallie.a.yearick@gmail.com

### Research

- **GPU-native sparse solvers.** Krylov solvers for cut-cell discretizations: polynomial-preserving aggregation keeps cut-cell conditioning within 3.7x (vs 1.8e11), so preconditioned CG converges in every stress case. 14 CUDA kernels.
- **Learned solvers with guarantees.** Machine learning inside the solver without giving up convergence: a learned algebraic multigrid preconditioner whose prolongator keeps an exact partition of unity and whose smoother is SPD for every network output; 45% fewer PCG iterations than same-sparsity smoothed aggregation on unseen cut-cell geometries, with NVIDIA Warp GPU kernels and JAX/PyTorch adjoints.
- **Structure-preserving discretizations.** Summation-by-parts operators on B-spline finite element spaces; mass, momentum and energy conserved to round-off; provably energy-stable wall closures.
- **Matrix-free methods.** Batched 1D line kernels instead of assembled 3D operators: 16.8M unknowns in 1.98 s with 6.14 KB of operator data.
- **Scientific ML and learning theory.** Conditioning of PINNs and DeepONets, Kolmogorov-optimal scaling laws for spline regression, and exact results for RL fine-tuning of LLMs: the GRPO standard-deviation identity, sampling ceilings of test-time scaling, and the pass@k single-crossing law.

### Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/learned-cutcell-amg"><img src="assets/card_learned_amg.gif" width="100%" alt="Two-level multigrid hierarchy on a cut-cell mesh with learned prolongation"></a><br>
<a href="https://github.com/bay-yearick-lab/learned-cutcell-amg"><b>learned-cutcell-amg</b></a><br>
Learned algebraic multigrid inside preconditioned CG, SPD by construction: 45% fewer iterations than same-sparsity smoothed aggregation on 25 unseen cut geometries, trained on 24&sup2; grids and run zero-shot at 224&sup2;. NVIDIA Warp GPU kernels, JAX and PyTorch adjoints.
</td>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes"><img src="assets/card_tgv.gif" width="100%" alt="Compressible Taylor-Green vortex, vorticity isosurfaces"></a><br>
<a href="https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes"><b>gpu-cutcell-navier-stokes</b></a><br>
Solves the small-cell problem in cut-cell CFD: preconditioned Krylov solvers converge in every sliver stress case on GPU; skew-symmetric compressible solver (Taylor-Green vortex, 96&sup3;).
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/high-order-turbulence-dns"><img src="assets/card_channel_volume.gif" width="100%" alt="Vortex cores over near-wall streaks in a compressible turbulent channel"></a><br>
<a href="https://github.com/bay-yearick-lab/high-order-turbulence-dns"><b>high-order-turbulence-dns</b></a><br>
High-order B-spline DNS of compressible turbulence (M = 1.5) with provably stable, boundary-consistent stabilization and automated per-step solver control (JCP 2020).
</td>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/energy-stable-sbp-closures"><img src="assets/card_wall_vortex.gif" width="100%" alt="Vortex-wall interaction"></a><br>
<a href="https://github.com/bay-yearick-lab/energy-stable-sbp-closures"><b>energy-stable-sbp-closures</b></a><br>
Provably energy-stable high-order wall closures with inf-sup-stable pressure; 1.6&times;10<sup>5</sup> lower error than the strongest published stable closure.
</td>
</tr>
</table>

Also: [high-order-periodic-bspline](https://github.com/bay-yearick-lab/high-order-periodic-bspline) (periodic B-spline operators, up to 43x more accurate than the spectral-like compact scheme), **[pinn-boundary-conditioning](https://github.com/bay-yearick-lab/pinn-boundary-conditioning)** (conditioning laws for PINNs and DeepONets; hard constraints 9x more accurate, theory within 0.36%), [no-3d-matrices](https://github.com/bay-yearick-lab/no-3d-matrices) (matrix-free batched line solvers), [petsc-bspline-compressible](https://github.com/bay-yearick-lab/petsc-bspline-compressible) (parallel PETSc, GMRES/CG, MPI), [energy-conserving-cutcell](https://github.com/bay-yearick-lab/energy-conserving-cutcell), [sharp-immersed-boundary-projection](https://github.com/bay-yearick-lab/sharp-immersed-boundary-projection), [sbp-closure-optimizer](https://github.com/bay-yearick-lab/sbp-closure-optimizer).

### Publications and software

- Y. Y. Bay et al. Boundary consistent B-spline filtering schemes and application to high fidelity simulations of turbulence. *Journal of Computational Physics* 419 (2020). [doi:10.1016/j.jcp.2020.109680](https://doi.org/10.1016/j.jcp.2020.109680) · [code](https://github.com/bay-yearick-lab/high-order-turbulence-dns)
- Y. Y. Bay, K. A. Yearick. No 3D Matrices: a unified tensor-product view of matrix-free Cartesian PDE solvers. [arXiv:2606.25148](https://arxiv.org/abs/2606.25148) (2026) · [code](https://github.com/bay-yearick-lab/no-3d-matrices)
- Y. Y. Bay, K. A. Yearick. Structure-preserving B-spline cut-cell flow solvers on the GPU. In preparation · [code](https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes)
- Y. Y. Bay, K. A. Yearick. Energy-stable summation-by-parts closures for clamped B-splines. In preparation · [code](https://github.com/bay-yearick-lab/energy-stable-sbp-closures)
- Y. Y. Bay, K. A. Yearick. Soft boundary conditions in physics-informed neural networks and DeepONets: a penalty-method analysis. In preparation · [code](https://github.com/bay-yearick-lab/pinn-boundary-conditioning)
- Y. Y. Bay, K. A. Yearick. High-order periodic exponential B-spline operators. In preparation · [code](https://github.com/bay-yearick-lab/high-order-periodic-bspline)
- Y. Y. Bay. Energy-conserving cut-cell method for the incompressible Navier-Stokes equations. In preparation · [code](https://github.com/bay-yearick-lab/energy-conserving-cutcell)
- Y. Y. Bay, K. A. Yearick. Solve for the hyperparameter, skip the search: Kolmogorov-optimal scaling laws for spline regression. [arXiv:2606.23575](https://arxiv.org/abs/2606.23575) (2026) · [code](https://github.com/bay-yearick-lab/kore)
- Y. Y. Bay, K. A. Yearick. Machine learning vs deep learning: the generalization problem. [arXiv:2403.01621](https://arxiv.org/abs/2403.01621) (2024)

Also: [learned cut-cell AMG](https://github.com/bay-yearick-lab/learned-cutcell-amg), [parallel PETSc Galerkin solver](https://github.com/bay-yearick-lab/petsc-bspline-compressible), [sharp immersed boundary projection](https://github.com/bay-yearick-lab/sharp-immersed-boundary-projection), [SBP closure optimizer](https://github.com/bay-yearick-lab/sbp-closure-optimizer). Full list on [ORCID](https://orcid.org/0009-0006-6464-5344).

### Patents

Y. Y. Bay, invented and patented in industry: 4 granted, 4 pending.

1. **Robustness evaluation for deployed models.** Statistical and practical significance tests separate real accuracy gaps from noise in speech recognition. [US 11,626,112](https://patents.google.com/patent/US11626112B1/en) (granted)
2. **Automated failure detection and retraining triggers.** A continuation of the first patent: when both tests fire, the system flags the model for retraining or replacement. [US 11,817,098](https://patents.google.com/patent/US11817098B1/en) (granted)
3. **Automated accuracy control.** Error-rate thresholds calibrated against expert rankings grade every transcription as it is produced. [US 11,922,943](https://patents.google.com/patent/US11922943B1/en) (granted)
4. **Learned accuracy categories.** A margin classifier learns category boundaries from limited expert labels. [US 12,308,030](https://patents.google.com/patent/US12308030B2/en) (granted)
5. **Automated model selection.** Diagnostics on each time series select an analytic or ML method, cutting the failure rate from 23% to 5%. [US 2025/0104103](https://patents.google.com/patent/US20250104103A1/en) (pending)
6. **Sequence-aware transfer learning.** Transfer learning from related time series gives accurate cold-start forecasts from 1 day of history. [US 2025/0390800](https://patents.google.com/patent/US20250390800A1/en) (pending)
7. **Hybrid analytic and machine learning models.** Closed-form analytic solutions generate the training data for the ML model. [US 2025/0390898](https://patents.google.com/patent/US20250390898A1/en) (pending)
8. **Automated correctness monitoring.** Continuous grading of model outputs with alerts when quality degrades. [US 2025/0273215](https://patents.google.com/patent/US20250273215A1/en) (pending)
