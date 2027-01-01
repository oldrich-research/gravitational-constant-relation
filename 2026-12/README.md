# Numerical supplement: gravity relation and conditional carrier tests

## Data and code availability

Version 2 of the paper, its LaTeX source and this supplement, December 2026. Newest version: DOI [10.5281/zenodo.23157145](https://doi.org/10.5281/zenodo.23157145); version 1: DOI [10.5281/zenodo.23157146](https://doi.org/10.5281/zenodo.23157146). Licence: Creative Commons Attribution 4.0 International (CC BY 4.0).

## Scope

Exact renormalization-group polynomials, original fixed-point series, frozen continuation outputs and existence-boundary expressions. Numerical data do not establish real or unitary existence of the carrier, confirm a rational singlet dimension, or enclose an uncomputed perturbative tail.

## Files

| File | Content |
|---|---|
| `carrier_rg_L1-L5.json` | Cubic beta functions, field anomalous dimensions and quadratic-singlet insertion matrices through five loops |
| `carrier_series_L5.json` | Original fixed-point expansions and canonical-baseline conventions |
| `frozen_read_L3-L5.json` | Full retained and rejected continuation recipes and calibrated output rows |
| `quartic_dual_rg_L2.json` | Quartic beta functions, anomalous dimensions and low-order boundary data |
| `quartic_boundary_L4.json` | Quartic-family collision-boundary algebraic/zeta expressions |
| `partner_birth_L5.json` | Sigma-extended partner boundary and ordinary orthogonal-model control |
| `registration_ledger.md` | Exact historical calendar statements, internal dates, preserved-record hashes and recoverable version-control evidence; notes of version 2 below the quotations |
| `lookelsewhere-audit.tar.gz` | Formula-search population, random targets, replay and measurement-window sensitivity code/results; new in version 2: the rounding residues and the hit counts of all variants, with their program; protocol README |
| `continuation.tar.gz` | New in version 2: the frozen continuation protocol, its eight controls and calibration, and a program that recovers the series and repeats Table IV |
| `SHA256SUMS` | Checksums of the distributed supplement files; does not hash itself |

The six JSON files are those of version 1, byte for byte. SHA256SUMS does not hash itself. Independent manuscript verification data and a simple arithmetic reproduction script accompany the LaTeX source. The full original diagrammatic and solver software is not deposited here.

To repeat the checks: unpack `continuation.tar.gz` beside the six JSON files and run `python continuation_check.py` inside `continuation/`; unpack `lookelsewhere-audit.tar.gz` and run its two programs inside `lookelsewhere/`; unpack `latex-source.tar.gz` and run `python3 code/decision_rule_G.py`, `python3 code/version2_numbers.py` and `python3 code/numerical_check.py`. Some frozen files carry short labels of steps of our work, for example in a first line; they are kept because digests bind the bytes, and they have no other meaning. Used versions: Python 3.13, NumPy 2.5, SciPy 1.18, mpmath 1.3, SymPy 1.14.

## Conventions

Fields: Phi in (N,26), X in (1,26), under O(N) times F4. The F4-invariant tensor has unit bubble normalization and triangle coefficient -3/7. Cubic interactions use g1/2 and g2/6. The file couplings are loop-normalized: conventional vertices include mu^(epsilon/2) times the square root of (4 pi)^3. Cubic epsilon = 6-d; the general-counterterm paper instead uses d=6-2 epsilon. Add the canonical beta contribution -epsilon g_i/2 to the file's loop contributions.

Expressions use Python-style powers and symbolic zeta values. Exact polynomial coefficients remain exact expressions; long numerical strings represent working precision, not certified physical accuracy. In quartic expressions epsilon_prime=d-4. The algebraic root named alpha in `quartic_boundary_L4.json` is not the electromagnetic fine-structure constant.

Field dimensions add canonical dimensions to their anomalous terms. Stability eigenvalues derive from the fixed-point beta-function Jacobian. Quadratic singlets derive from the insertion matrix; they are not the coupling-direction dimensions. The physical-dimension reads are calibrated recipe bands, not Gaussian measurement errors. An out-of-range centre is diagnostic only. A broad in-range band can still be uninformative. Existence-boundary series remain formal expansions, not calibrated physical-dimension continuations.
