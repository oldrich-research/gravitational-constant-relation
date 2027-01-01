# Newton's constant from the fine-structure constant — the G-DECODE papers

[![DOI October 2026, newest version](https://zenodo.org/badge/DOI/10.5281/zenodo.23157145.svg)](https://doi.org/10.5281/zenodo.23157145)
[![DOI May 2026](https://zenodo.org/badge/DOI/10.5281/zenodo.20120946.svg)](https://doi.org/10.5281/zenodo.20120946)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

A layman directing commercially available AI wrote down a formula for the strength of gravity — a number physicists have been
measuring for more than two centuries and no accepted theory can calculate. This repository holds the two papers on the formula (May and October 2026): they state it, test it, and
list the measurements that can kill it. The later paper *Shadow or law?* has [its own repository](https://github.com/oldrich-research/shadow-or-law);
everything published is listed on [research.oldrich.me/papers](https://research.oldrich.me/papers/).

**Latest: the October 2026 paper in version 2 of December 2026** — *The gravitational coupling of the electron as a power of the fine-structure constant: the relation
α_G = (4/3) α²¹ exp(−5α/2), its B₃ heat-kernel form, and falsifiable predictions* — DOI
[10.5281/zenodo.25793298](https://doi.org/10.5281/zenodo.25793298). Files in [`2026-12/`](2026-12/). The section "Changes since version 1" at the end
of the paper lists what was corrected; version 1 ([10.5281/zenodo.23157146](https://doi.org/10.5281/zenodo.23157146)) stays in [`2026-10/`](2026-10/).

Read it at three depths on **[research.oldrich.me](https://research.oldrich.me/)**:
[for everyone](https://research.oldrich.me/explained/) · [facts](https://research.oldrich.me/facts/) ·
[theory](https://research.oldrich.me/theory/) — also [in Czech](https://research.oldrich.me/cs/).

## The film

<a href="https://research.oldrich.me/#film"><img src="film/g-decode-film.jpg" width="300" alt="Film poster: a pencil-drawn apple under the words 'A layman with the same $200/month AI you use just wrote a formula that predicts the strength of gravity.'"></a>

A 2 min 20 s film for everyone: the formula, how closely it matches today's recommended value, why the match alone is weak
evidence, and which test could prove it wrong. The film does not say that Matt Kalinski
published the kernel of the formula in 2021. On-screen text in English; works without sound. One figure in the film is inaccurate:
Newton's law is almost 340 years old, but the first laboratory measurement was published in 1798.
[Watch it on research.oldrich.me](https://research.oldrich.me/#film) ·
[download the MP4 (16 MB)](https://github.com/oldrich-research/gravitational-constant-relation/releases/download/paper-2026-10/g-decode-film.mp4).

## In plain words

- Between two electrons, gravity is weaker than their electric repulsion by a factor of about 4 × 10⁴². Standard physics treats
  the three numbers behind that gap — Newton's constant `G`, the fine-structure constant `α ≈ 1/137` and the electron mass
  `m_e` — as independent. The question: does the strength of electromagnetism fix the strength of gravity?
- The formula has no adjustable parameter:

  ```
  α_G ≡ G m_e² / (ℏ c)  =  (4/3) · α²¹ · exp(−5α/2)
  ```

  The registered prediction, computed from CODATA 2022 inputs, is `G = 6.674312278 × 10⁻¹¹ m³ kg⁻¹ s⁻²`: 1.84 parts per million (0.08 standard deviations) above
  the CODATA 2022 value and 1.16 standard deviations above the 2026 NIST measurement. Its kernel `(4/3) · α²¹` was published in 2021
  by Matt Kalinski ([doi:10.4236/jhepgc.2021.72034](https://doi.org/10.4236/jhepgc.2021.72034)), with a fixed factor adjusted to the measured `G` where this formula has `exp(−5α/2)`.
- The honest grade: the power 21 is fixed by the size of the number, but the factors 4/3 and exp(−5α/2) were chosen with `G`
  already known. Our records do not show whether the match or its reading as rotations in seven dimensions came first. A later replay of an archived
  formula search, which is not the search that found the formula, matches 1.6% of random targets within the uncertainty of the recommended value of `G` (about 22 parts per million; the formula itself differs from that value by 1.8 parts per million), so the agreement
  alone is weak evidence (about one to two standard deviations).
  What makes the formula worth testing: if it is a law, `G` follows from `α` and `m_e` about six thousand times more precisely
  than `G` can be measured today — so the next measurements of `G` can kill it.
- I have no physics degree. The research is AI-generated under my direction, and nearly all of the work was verification:
  independent recomputation, adversarial review, and a replay of a formula search (paper, Section III C).

## What the October paper adds

1. **An exact form.** The right-hand side equals `(4/3)(7/4π)²¹` times the inverse square of the Spin(7) heat-kernel density
   at the identity at time `α/7`, with a relative remainder below 10⁻⁸⁰⁰⁰: `dim B₃ = 21` gives the power and `|ρ|² = 35/4` the
   exponent. The time and the prefactor are inputs — a target for a mechanism, not a mechanism.
2. **A five-loop computation.** For one proposed source, a five-dimensional conformal field theory of cubic O(7)×F₄ scalars,
   the renormalization group is assembled to five loops and agrees coefficient by coefficient with known limits; calibrated resummation
   gives `Δ_Φ = 1.576 ± 0.099` at d = 5, conditional on the fixed point existing. Under stated premises its real branch does not
   continue as a distinct one from below six down to four dimensions, and weakly coupled scalar compactification cannot carry its exponent to four dimensions.
3. **Neutrinos.** If the neutrino mass coefficients and the charged-lepton diagonalizer are real in the same basis, the observed mixing angles give a CP phase of 0° or 180° (no symmetry is yet known to enforce this); our first
   neutrino mass sum was 82.2 meV (28 June 2026), a changed prescription gave the registered band, and that is corrected to 87.76–89.02 meV (a splitting-convention error).
4. **Dated predictions and the data that decide them** (windows approximate; registration dates and falsifiers in the paper,
   Table VI, and in [`2026-12/registration_ledger.md`](2026-12/registration_ledger.md)):

   | Prediction (premises) | Deciding data; window |
   |---|---|
   | `G` as above (H1) | ≥ 2 independent 10-ppm methods; no date |
   | normal neutrino mass ordering (singlet mass above the pair, not derived) | JUNO high statistics, ~2031 |
   | leptonic CP phase 0° or 180° (H5) | Hyper-K (aim 2028), DUNE (beam by 2031) |
   | Σm_ν = 87.76–89.02 meV (H3, heavier assignment) | DESI, Euclid, CMB — see the note below: for three equal masses above the 95% limits within ΛCDM and above one within w₀w_aCDM; registered warning met, rejection rule not met |
   | m_ββ in 3.4–5.4, 5.8–7.8, 15.2–16.3 or 17.7–18.6 meV (heavier assignment, normal ordering, H5, light Majorana exchange) | tonne-scale neutrinoless double-beta searches |
   | scalar of mass 4.8102 × 10⁻¹¹ eV (H3, boson at d = 7) | low-mass black-hole spins and ages |

   *State of 27 December 2026, neutrino mass sum.* Within ΛCDM the target lies outside the limits of DESI with CMB data: 64.2 meV in the
   October paper, 59.2 meV in DESI's analysis of July 2026 ([arXiv:2607.27410](https://arxiv.org/abs/2607.27410)). The 2.8σ of the October paper
   count from a sum of zero; from the smallest sum that oscillations allow, about 58.7 meV, it is 1.9 to 2.0σ, and neither is a calibrated
   significance. Within w₀w_aCDM DESI's own limits (166 meV, 128 with supernovae) allow the target, and a reanalysis finds 77 meV and excludes it
   ([arXiv:2601.16165](https://arxiv.org/abs/2601.16165)). The registered warning, a limit below 80 meV, is thus met in both models. The registered rule rejects the assignment when two independent Stage-IV BAO or supernova probes, each combined with CMB data, give 95% upper limits below 85 meV under a weak positive-sum prior and reviews agree on a limit below 87 meV. It is not met: different analyses of DESI count as one probe. The warning line of 80 meV was already crossed when it was registered on 1 July.
   *Correction to the black-hole test of the scalar.* The condition "at least 3 solar masses with χ > 0.98" needs an upper mass: by Eq. (22) mode 3 closes
   above about 3.4 and mode 4 above about 4.5 solar masses, so the growth time must be given for each mode.
5. **What the programme refuted** in its own earlier claims (October paper, "What this programme refuted").

Not established: the physical source of 21, α/7 and 4/3; the five-dimensional theory itself; the neutrino assignment; a
symmetry forcing real lepton couplings.

## Publication status

Not peer-reviewed. arXiv declined the May paper (submission 7578736, May 2026); J. Physics Communications desk-rejected it
without review in July 2026. The Zenodo records are the citable archive.

## Repository contents

| Path | What |
|---|---|
| `2026-12/` | version 2 of the October paper, December 2026: paper, LaTeX source, numerical supplement with the new `continuation.tar.gz` (continuation protocol, its controls, program) |
| `2026-10/paper.pdf` | version 1, October 2026 (32 pages) |
| `2026-10/latex-source.tar.gz` | LaTeX source, figure scripts, arithmetic check |
| `2026-10/*.json` | numerical supplement: five-loop RG polynomials, fixed-point series, frozen calibrated read, quartic dual and boundaries |
| `2026-10/registration_ledger.md` | dated internal registrations behind the predictions |
| `2026-10/README.md`, `2026-10/SHA256SUMS` | deposit guide, checksums |
| `lookelsewhere-audit.tar.gz` (53 MB) | asset of the GitHub release `paper-2026-12` and of the Zenodo record; version 1 of it: release `paper-2026-10` |
| `paper.pdf`, `paper_source/`, `public_proof_package/` | May 2026 paper and its search package (its statistical reading is superseded by the October paper, section "Agreement is not a discovery significance") |
| `film/g-decode-film.jpg` | poster of the 2 min 20 s film; the film itself (`g-decode-film.mp4`, 16 MB) is an asset of the release `paper-2026-10` |
| `README-2026-05.md`, `FAQ-2026-05.md` | README and FAQ as written for the May paper, kept verbatim; superseded where the October paper differs (`FAQ.md` points there) |

## How to cite

```bibtex
@misc{dvorak2026october,
  author    = {Dvo{\v r}{\'a}k, Old{\v r}ich},
  title     = {The gravitational coupling of the electron as a power of the fine-structure constant: the relation $\alpha_G = (4/3)\alpha^{21}e^{-5\alpha/2}$, its $B_3$ heat-kernel form, and falsifiable predictions},
  note      = {Version 2, December 2026},
  year      = 2026,
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25793298},
  url       = {https://doi.org/10.5281/zenodo.25793298}
}
@misc{dvorak2026gnewton,
  author    = {Dvo{\v r}{\'a}k, Old{\v r}ich},
  title     = {A High-Precision Phenomenological Relation for Newton's Constant},
  year      = 2026,
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20120946},
  url       = {https://doi.org/10.5281/zenodo.20120946}
}
```

## Contact and license

Oldřich Dvořák — `research@oldrich.me`. Content: Creative Commons Attribution 4.0 International (CC BY 4.0).

This is the first result of the larger system I am building — the first one out, not the last.
