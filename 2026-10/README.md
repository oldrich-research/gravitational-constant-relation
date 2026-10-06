# Numerical supplement: gravity relation and conditional carrier tests

## Data and code availability

Paper, LaTeX source and this numerical supplement: DOI [10.5281/zenodo.23157146](https://doi.org/10.5281/zenodo.23157146). Licence: Creative Commons Attribution 4.0 International (CC BY 4.0).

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
| `registration_ledger.md` | Exact historical calendar statements, internal dates, preserved-record hashes and recoverable version-control evidence |
| `lookelsewhere-audit.tar.gz` | Formula-search population, random targets, replay and measurement-window sensitivity code/results; unpacked protocol README |
| `SHA256SUMS` | Checksums of the distributed supplement files; does not hash itself |

The six JSON files retain the factual source's bytes. SHA256SUMS does not hash itself. Independent manuscript verification data and a simple arithmetic reproduction script accompany the LaTeX source. The full original diagrammatic and solver software is not represented as deposited here.

## Conventions

Fields: Phi in (N,26), X in (1,26), under O(N) times F4. The F4-invariant tensor has unit bubble normalization and triangle coefficient -3/7. Cubic interactions use g1/2 and g2/6. The file couplings are loop-normalized: conventional vertices include mu^(epsilon/2) times the square root of (4 pi)^3. Cubic epsilon = 6-d; the general-counterterm paper instead uses d=6-2 epsilon. Add the canonical beta contribution -epsilon g_i/2 to the file's loop contributions.

Expressions use Python-style powers and symbolic zeta values. Exact polynomial coefficients remain exact expressions; long numerical strings represent working precision, not certified physical accuracy. In quartic expressions epsilon_prime=d-4. The algebraic root named alpha in `quartic_boundary_L4.json` is not the electromagnetic fine-structure constant.

Field dimensions add canonical dimensions to their anomalous terms. Stability eigenvalues derive from the fixed-point beta-function Jacobian. Quadratic singlets derive from the insertion matrix; they are not the coupling-direction dimensions. The physical-dimension reads are calibrated recipe bands, not Gaussian measurement errors. An out-of-range centre is diagnostic only. A broad in-range band can still be uninformative. Existence-boundary series remain formal expansions, not calibrated physical-dimension continuations.
