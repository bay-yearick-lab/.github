<img src="assets/banner_lab.png" alt="Isosurfaces of vorticity magnitude in a compressible Taylor-Green vortex, coloured by dilatation" width="100%">

The Bay–Yearick Lab is a two-PhD research group from the University of Illinois Urbana-Champaign. We build numerical solvers that learn and run on GPUs: learned multigrid with exact guarantees, GPU-native sparse and matrix-free solvers, differentiable PDE solves, and structure-preserving discretizations for CFD and thermal-fluid problems. Our fixes ship upstream in PETSc and SciPy.

### Upstream contributions

<p>
<a href="https://gitlab.com/petsc/petsc/-/merge_requests/9911"><img src="https://img.shields.io/badge/PETSc-!9911%20merged-8250df?style=flat-square&logo=gitlab&logoColor=white" alt="PETSc merge request !9911 merged"></a>
<a href="https://github.com/scipy/scipy/pull/26900"><img src="https://img.shields.io/badge/SciPy-%2326900%20merged-8250df?style=flat-square&logo=scipy&logoColor=white" alt="SciPy pull request #26900 merged"></a>
</p>

- **[PETSc](https://petsc.org): single-precision GPU multigrid with NVIDIA AmgX** ([petsc/petsc!9911](https://gitlab.com/petsc/petsc/-/merge_requests/9911), merged into `main`). PETSc, the Argonne-led toolkit for scalable scientific computing, could not use its AmgX GPU algebraic multigrid preconditioner (`PCAMGX`) in single-precision builds. `PCAMGX` now picks the AmgX float mode from the precision of `PetscScalar`, configure rejects complex builds that used to fail at compile time, AmgX builds against the NVHPC math libraries with CMake 3.26, and the single-precision CUDA CI job now tests AmgX. Single precision converges in **the same CG iterations as double** on 1 and 2 MPI ranks (relative residual ≈1.5×10⁻⁷), tested on an RTX 5060 Ti (sm_120) with CUDA 12.9, GCC 14 and NVHPC 26.9. Closes [petsc/petsc#1802](https://gitlab.com/petsc/petsc/-/issues/1802).
- **[SciPy](https://scipy.org): complex boundary-value problems** ([scipy/scipy#26900](https://github.com/scipy/scipy/pull/26900), merged for SciPy 2.0.0). Fixed convergence of `scipy.integrate.solve_bvp` for complex-valued problems: the Newton line search measured complex steps with `np.dot` instead of the squared norm.

### Solvers

- **[learned-cutcell-amg](https://github.com/bay-yearick-lab/learned-cutcell-amg)**: AI-guided algebraic multigrid, SPD by construction and trained solver-in-the-loop. **45% fewer PCG iterations** than smoothed-aggregation AMG of equal sparsity on 25 unseen cut geometries. NVIDIA Warp, JAX, PyTorch.
- **[gpu-cutcell-navier-stokes](https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes)**: B-spline cut-cell Navier-Stokes in CUDA and C++17. Polynomial-preserving aggregation keeps mass conditioning **within 3.7×** per degree over 72 cut geometries (up to 1.8×10¹¹ without it). cuBLAS, cuFFT, CuPy.
- **[pinn-boundary-conditioning](https://github.com/bay-yearick-lab/pinn-boundary-conditioning)**: an *a priori* conditioning law for PINN and DeepONet boundary penalties; the hard-constrained fix it motivates is **9–25× more accurate**.
- **[petsc-bspline-compressible](https://github.com/bay-yearick-lab/petsc-bspline-compressible)**: a **12k-line** parallel Fortran + PETSc/MPI 3D compressible-flow solver built at NCSA (GMRES, CG, SuperLU_DIST, FFTW).
- **[no-3d-matrices](https://github.com/bay-yearick-lab/no-3d-matrices)** · **[high-order-turbulence-dns](https://github.com/bay-yearick-lab/high-order-turbulence-dns)**: matrix-free tensor-product solvers, a **16.8M-unknown** 3D Poisson solve in 2 s ([arXiv:2606.25148](https://arxiv.org/abs/2606.25148)); automated per-step solver control, stable where 9 of 10 schemes diverged ([JCP 2020](https://doi.org/10.1016/j.jcp.2020.109680)).

<table>
<tr>
<td width="33%"><a href="https://github.com/bay-yearick-lab/learned-cutcell-amg"><img src="assets/card_learned_amg.gif" width="100%" alt="Two-level multigrid hierarchy on a cut-cell mesh with learned prolongation"></a></td>
<td width="33%"><a href="https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes"><img src="assets/card_tgv.gif" width="100%" alt="Compressible Taylor-Green vortex, vorticity isosurfaces"></a></td>
<td width="33%"><a href="https://github.com/bay-yearick-lab/high-order-turbulence-dns"><img src="assets/card_channel_volume.gif" width="100%" alt="Vortex cores over near-wall streaks in a compressible turbulent channel"></a></td>
</tr>
</table>

Structure-preserving discretizations: [energy-stable-sbp-closures](https://github.com/bay-yearick-lab/energy-stable-sbp-closures) (provably energy-stable B-spline wall closures, 1.6×10⁵ more accurate than the strongest published stable closure), [sbp-closure-optimizer](https://github.com/bay-yearick-lab/sbp-closure-optimizer), [high-order-periodic-bspline](https://github.com/bay-yearick-lab/high-order-periodic-bspline), [energy-conserving-cutcell](https://github.com/bay-yearick-lab/energy-conserving-cutcell), [sharp-immersed-boundary-projection](https://github.com/bay-yearick-lab/sharp-immersed-boundary-projection).

Also: learning theory for RL fine-tuning and test-time scaling ([passk-single-crossing-law](https://github.com/bay-yearick-lab/passk-single-crossing-law), [sampling-ceilings](https://github.com/bay-yearick-lab/sampling-ceilings), [grpo-standard-deviation-identity](https://github.com/bay-yearick-lab/grpo-standard-deviation-identity)) and closed-form spline hyperparameters ([kore](https://github.com/bay-yearick-lab/kore)).

### People

- **Yong Yi Bay, PhD.** PhD and MS in Computational Aerospace Engineering, University of Illinois Urbana-Champaign. [GitHub](https://github.com/yongyibay) · [LinkedIn](https://www.linkedin.com/in/yong-yi-bay) · yongyibay@gmail.com
- **Kathleen A. Yearick, PhD.** PhD and MS in Quantitative Psychology, University of Illinois Urbana-Champaign. [GitHub](https://github.com/kyearick) · [LinkedIn](https://www.linkedin.com/in/kallie-yearick) · kallie.a.yearick@gmail.com

### Publications

- Y. Y. Bay, D. J. Bodony, J. B. Freund. Boundary-consistent B-spline filtering schemes and application to high-fidelity simulations of turbulence. *Journal of Computational Physics* 419 (2020). [doi:10.1016/j.jcp.2020.109680](https://doi.org/10.1016/j.jcp.2020.109680) · [open access](https://www.osti.gov/pages/biblio/1850304) · [code](https://github.com/bay-yearick-lab/high-order-turbulence-dns)
- Y. Y. Bay, K. A. Yearick. No 3D Matrices: a unified tensor-product view of matrix-free Cartesian PDE solvers. [arXiv:2606.25148](https://arxiv.org/abs/2606.25148) (2026) · [code](https://github.com/bay-yearick-lab/no-3d-matrices)
- Y. Y. Bay, K. A. Yearick. Solve for the hyperparameter, skip the search: Kolmogorov-optimal scaling laws for spline regression. [arXiv:2606.23575](https://arxiv.org/abs/2606.23575) (2026) · [code](https://github.com/bay-yearick-lab/kore)
- Y. Y. Bay, K. A. Yearick. When more sampling hurts: the modal ceiling and correlation ceiling of test-time scaling. [arXiv:2606.28661](https://arxiv.org/abs/2606.28661) (2026) · [code](https://github.com/bay-yearick-lab/sampling-ceilings)
- Y. Y. Bay, K. A. Yearick. GRPO, Dr. GRPO, and DAPO are three operations on one number: the group-standard-deviation identity. [arXiv:2607.00152](https://arxiv.org/abs/2607.00152) (2026) · [code](https://github.com/bay-yearick-lab/grpo-standard-deviation-identity)
- Y. Y. Bay, K. A. Yearick. Machine learning vs deep learning: the generalization problem. [arXiv:2403.01621](https://arxiv.org/abs/2403.01621) (2024)

In preparation, with code: [learned cut-cell AMG](https://github.com/bay-yearick-lab/learned-cutcell-amg), [GPU cut-cell flow solvers](https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes), [PINN/DeepONet boundary conditioning](https://github.com/bay-yearick-lab/pinn-boundary-conditioning), [energy-stable SBP closures](https://github.com/bay-yearick-lab/energy-stable-sbp-closures), [periodic exponential B-splines](https://github.com/bay-yearick-lab/high-order-periodic-bspline), [energy-conserving cut cells](https://github.com/bay-yearick-lab/energy-conserving-cutcell), [pass@k single-crossing law](https://github.com/bay-yearick-lab/passk-single-crossing-law). Full list on [ORCID](https://orcid.org/0009-0006-6464-5344).
