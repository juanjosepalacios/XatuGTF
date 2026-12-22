# XATU.GTF

XATU.GTF is a provisional implementation of the Bethe–Salpeter equation (BSE) using Gaussian-type functions. It starts from a CRYSTAL electronic-structure calculation and computes exciton energies, wavefunctions, and linear optical spectra using Gaussian density fitting.

[Online documentation](https://juanjosepalacios.github.io/xatu-website/xatu-gtf-docs.html) · [Published examples](https://juanjosepalacios.github.io/xatu-website/xatu-gtf.html#calculations)

## Installation

The MPI build uses a C++17 MPI compiler wrapper, gfortran, OpenMP, Armadillo, and BLAS/LAPACK. The supplied [makefile](Makefile_MPI) uses a 64-bit BLAS integer interface with OpenBLAS. Match the Armadillo settings and linked libraries to the BLAS/LAPACK integer interface on your system.

```sh
git clone https://github.com/xatu-code/XatuGTF.git
cd XatuGTF
make -f Makefile_MPI build
```

Drivers are configured in their source files in [main/](main). Build each driver by passing its filename without the `.cpp` extension as the make target. Run commands from the repository root so the relative input and output paths resolve.

## Quick start with phosphorene

1. Start with the [CRYSTAL output](InputFiles/Pho_PBE0_1D_0f.outp), [Gaussian basis data](InputFiles/Bases_custom.txt), and [exciton configuration](InputFiles/Pho_88x66_alpha).
2. Set `exciton_file` to `InputFiles/Pho_88x66_alpha` in the BSE and excitonic absorption drivers. The bundled configuration has no filename extension. Use consistent `outp_file` and `ncells` settings across the drivers. The bundled phosphorene drivers use `ncells = 43`.
3. Generate the Gaussian integrals for the selected metric before constructing the BSE matrix. Match the output tag in the integral drivers to `intName` in the drivers that read them.
4. After the integrals are available, build and run the direct diagonal block. The default displacement list in this driver expands to four displacements, so use a multiple of four MPI ranks. Four ranks suffice for the example command.

```sh
make -f Makefile_MPI xatuGTF_diagW_MPI
mpirun -np 4 bin/xatuGTF_diagW_MPI
```

The configuration uses `nki` for the BSE k-point mesh and `nkipol` for the polarizability mesh. `bandList` selects bands relative to the gap, with 0 for the highest valence band and 1 for the lowest conduction band. You can use `nbands` to specify band counts. `alpha` is a nonnegative diagonal regularization of the two-center fitting metric before inversion. It is independent of `omega`, the Coulomb attenuation parameter. Use the same `omega` for the two- and three-center attenuated integral files.

## Workflow and outputs

| Stage | Drivers | Output |
| --- | --- | --- |
| Gaussian integrals | [Overlap metric](main/xatuGTF_computeOverlaps_MPI.cpp) or [attenuated Coulomb metric](main/xatuGTF_computeAttenuatedCoulomb_MPI.cpp), plus two runs of the [Ewald driver](main/xatuGTF_computeEwald2C_MPI.cpp): use `is_for_Dk=false` for the ordinary `.E2c` files (direct off-diagonal) and `is_for_Dk=true` for the displaced `.E2cDk` files (direct diagonal and exchange). Use the same output tag and choose supercells commensurate with the BSE mesh and small momentum displacements for their respective runs. Compute [dipole integrals](main/xatuGTF_computeDipoles_MPI.cpp) for optical calculations. | `Results/1-Integrals/` |
| BSE matrix at zero total momentum | [Direct diagonal](main/xatuGTF_diagW_MPI.cpp), [direct off-diagonal](main/xatuGTF_offdiagW_MPI.cpp), and [exchange](main/xatuGTF_X_MPI.cpp) when required. | `.diag`, `.offdiag`, and `.exch` in `Results/2-BSEHamiltonian/` |
| Exciton energies and eigenvectors | [Diagonalization](main/xatuGTF_diagonalizeBSE.cpp). Set the block-file stems and exchange option, then build and run `xatuGTF_diagonalizeBSE`. | `.energ` and `.eigvec` in `Results/3-Excitons/` |
| Linear optical spectra | [Excitonic absorption](main/xatuGTF_absorption_MPI.cpp) and [independent-particle absorption](main/xatuGTF_absorption_singleparticle_MPI.cpp). Use the diagonalization output stem as `excName` for the excitonic spectrum. | `.absor` and `.absorSP` in `Results/4-Absorption/` |

The published examples include polarization-dependent absorption in phosphorene and the excitonic optical spectrum of solid argon. The [supplemental material](https://journals.aps.org/prresearch/supplemental/10.1103/PhysRevResearch.7.013156/SM.pdf) includes CRYSTAL inputs and auxiliary basis sets.

## Citation

M. A. García-Blázquez and J. J. Palacios. [First-principles excitons in periodic systems with Gaussian density fitting and Ewald potential functions](https://doi.org/10.1103/PhysRevResearch.7.013156). *Physical Review Research* **7**, 013156 (2025).
