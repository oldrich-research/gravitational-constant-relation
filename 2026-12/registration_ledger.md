# Registration ledger

Version 1 of paper and supplement: DOI [10.5281/zenodo.23157146](https://doi.org/10.5281/zenodo.23157146). Newest version: DOI [10.5281/zenodo.23157145](https://doi.org/10.5281/zenodo.23157145).

Version 2 leaves every quotation, date and hash as it was. Its notes stand below the quotations, marked with a bar. Folder names of the internal records are left out; the file names stay.

This ledger covers the eight rows of the predictions calendar. Quotations below preserve the original wording; they are historical statements, not an endorsement of every original derivation, interpretation or obsolete forecast. The paper states the current premises, withdrawn claims and corrected values.

Evidence is internal and version-controlled, not independently verifiable today. A date written in a record is a stated registration date, not proof that a public audience could inspect it then. File names and line ranges identify the preserved records; whole-record SHA256 hashes bind their bytes. Git receipts below give the earliest recoverable introducing commit containing the distinctive search string, not an independently timestamped preregistration. The relation was public on May 11, 2026 (DOI 10.5281/zenodo.20120946); version 1 of this paper (October 6, 2026) reported the two-method criterion and the later calendar tests, including the heavier band and the fork. Version 2 adds the 82.2 meV prescription of June 28, the September wording for G and the rule of December 29, 2026.

## Fixed G / independent-method falsifier

- Stated internal date: July 1, 2026; relation public May 11, 2026.
- Date: section header, line 747.
- Preserved internal record: `predictions.md`, lines 764–765.
- Whole-record SHA256: `04252f647f3aee517fe991481b38199568390e2f1ee1ba685d1ae2897a08a669`.
- Earliest recoverable introducing commit: `326cb1c3eda6b06bba22c726166d9790aca673c7`, committer date `2026-07-06T08:30:40Z`.

```text
… CLEAN falsifiers (pre-reg): **G** — ≥2 independent-method
measurements converging at ≤10ppm ; a NIST-like low value confirmed at ≤10ppm = 6.6σ below G_pred = DEAD. …
```

> **Note of version 2, December 2026.** Four wordings of this test stand in our texts. The May paper names a 5σ exposure near 13.25 ppm for a later recommended value at NIST's centre. The quotation above, of July 1, asks for two independent methods, gives a 6.6σ example and no general threshold. The record `PROGRAM_LOCKS.md`, whose hash is given below, has on September 7: "Failure: a ≤10 ppm campaign landing >5σ away"; it names one campaign, not two methods, and is told first in version 2. The metrology study behind that discussion considered replication by two independent instruments within one method, each at ≤10 ppm and agreeing within 10 ppm; that need not satisfy the two-method test. Version 1 of the paper, October 6, asked for two methods "at discovery-level significance". None says how results are combined.
>
> On December 29, 2026, before we knew of any determination of G that would qualify, one rule was fixed. Its first wording of 11:37 UTC was replaced the same day by a simpler one, after readers had shown data on which it gave two answers or a wrong one; no result was in view. It stands in full in Sec. III B of the paper, with a program that carries it out. Rejected: at least two results of at most 10 ppm, pairwise independent as defined there, each lie more than three standard uncertainties away on the same side and their mean more than five, and no confirming group, defined there too, has an equally or more precise mean. Survives: there is a confirming group, and no result and no mean of independent results lies more than three away. Undecided: everything else. A single result more than five away is a warning. Where the older words would decide differently, or cannot decide, a report shows that too.
>
> The July record goes on to say that a small residual surviving at below 2 ppm would measure a further coefficient. Under hypothesis H1 of the paper that would be a new relation.

## Normal ordering

- Stated internal date: June/July 2026 bundle; exact original day not established.
- Preserved internal record: `predictions.md`, lines 117–118.
- Whole-record SHA256: `04252f647f3aee517fe991481b38199568390e2f1ee1ba685d1ae2897a08a669`.
- Earliest recoverable introducing commit: `326cb1c3eda6b06bba22c726166d9790aca673c7`, committer date `2026-07-06T08:30:40Z`.

```text
- **Mass ORDERING = NORMAL** (the cleanest kill switch). JUNO (~2026–2028) settles ordering at ~3σ. Inverted ⇒ the d=6
  picture is FALSE.
```

> **Note of version 2, December 2026.** A note dated June 28, 2026 already states normal ordering as a condition of rejection. The forecast in the quotation is superseded: the six-year programme of JUNO points to about 2031.

## CP-real target

- Stated internal date: Holdout audit July 1–2, 2026; exact original day not established.
- Date: section header, line 563 (cited only).
- Preserved internal record: `predictions.md`, lines 501–501.
- Whole-record SHA256: `04252f647f3aee517fe991481b38199568390e2f1ee1ba685d1ae2897a08a669`.
- Earliest recoverable introducing commit: `326cb1c3eda6b06bba22c726166d9790aca673c7`, committer date `2026-07-06T08:30:40Z`.

```text
## (3) LEPTONIC CP PHASE δ_CP = {0°, 180°} — PRE-REGISTERED EXACT TARGET / PRESSURE-WATCH
```
- Registered falsifier: same record, lines 573–575; same whole-record hash and introducing commit.

```text
**HONEST RISK / FALSIFIER:** under confirmed normal ordering, a robust DUNE/Hyper-K/equivalent global result excluding
both `0` and `180 deg` at discovery-level significance falsifies the real-geometry CP-channel claim; robust >=2σ
exclusion of both branches under NO is a major pressure/review gate. …
```

> **Note of version 2, December 2026.** A note dated June 28, 2026 already states both values. The quoted rule has two steps: exclusion of both values at discovery level rejects, an exclusion at 2σ or more under normal ordering calls for a review. The paper names the first only.

## Heavier mass-sum assignment

- Stated internal date: Band and criterion July 1, 2026; fork adjudication September 7, 2026.
- Date of band and criterion: section header, line 239 (cited only).
- Preserved internal record: `predictions.md`, lines 240–246.
- Whole-record SHA256: `04252f647f3aee517fe991481b38199568390e2f1ee1ba685d1ae2897a08a669`.
- Earliest recoverable introducing commit: `326cb1c3eda6b06bba22c726166d9790aca673c7`, committer date `2026-07-06T08:30:40Z`.

```text
… JUNO first data (`Delta m21^2=7.50e-5 eV^2`) leaves the registered band unchanged:
`Sigma=87.1060-88.3606 meV`. Strict flat-LambdaCDM DESI+CMB limits exclude that band (`DESI Y1 <0.072 eV`; `DESI DR2
<0.064 eV`) and must be logged as model-conditional exclusions, not harmless dataset variation. Survival currently rests
on real but narrowing model/prior dependence: DESI Y1 threshold prior `<0.113 eV`, Planck PR4+SN `<0.10-0.12 eV`, and
DESI DR2 `w0waCDM <0.16 eV` contain the band. Anti-caveat gate: two independent Stage-IV BAO/SN probes + CMB each below
`0.085 eV` at 95% under weak `Σ>0`, plus review consensus below `0.087 eV`, falsifies the d6 assignment; any single
Stage-IV+CMB bound below `0.080 eV` escalates to imminent falsification. …
```
- The same record, lines 765–766, gives the detection-based falsifier:

```text
… **Σm_ν** — a
model-robust σ(Σ)≤10meV detection (stable under w0wa/A_L/τ/r_s) ; central ~59meV at ≤10meV = ~3σ, ≤6meV = ~5σ = DEAD.
```
- Preserved internal record: `PROGRAM_LOCKS.md`, lines 33–35.
- Whole-record SHA256: `9cc4d522872442009f323708fcab910c8a5d83380ba5e8e24c522647961f6621`.
- Earliest recoverable introducing commit: `5edacfb5ddb6c0000a26a7e69212ccbc8e9a9bda`, committer date `2026-09-07T10:04:09Z`.

```text
… After N1 + C1 adjudication (2026-09-07) the
        assignment is narrowed to a two-branch fork, both branches sharp:
        d=6 ⇒ Σ ≈ 88 meV; d=7 ⇒ Σ ≈ 59 meV (both NO). …
```

> **Note of version 2, December 2026.** This was not our first value. The note of June 28, 2026 (SHA256 `bdc85eb1fd5b1c047810942b2be4f9759a1a5e3406c46af2ae1dc600564483a2`) put 16.39 meV on the second eigenvalue, took the third as √10 times the second and gave a sum of 82.2 meV. Its rule: "a confirmed `Σ < 0.06 eV` kills this NORMAL-ordering spectrum". It already discussed a limit of 72 meV in ΛCDM. A note of June 29 (SHA256 `5f8bc5e72a3b8fb97b33c929fc3f0f88f732686446efaf9d2bf96349c5078d43`) moved the mass to the lightest eigenvalue and used measured splittings: "Sigma m_nu ~ 87-88 meV".
>
> The warning of the quoted rule, one Stage-IV+CMB bound below 80 meV, is met in ΛCDM (64.2 meV) and, since the version of July 22, 2026 of arXiv:2601.16165, also in w0waCDM (77 meV, 78 meV with the CMB lensing auto-spectrum added). The latter analysis uses DESI data again and is no second independent probe. The rejection step, two independent probes below 85 meV and a consensus below 87 meV, is not met.
>
> Two further statements stand in our records of July 2026. One list of ways in which the framework can fail has: "DESI Σm_ν robustly < 80 meV across DE-models → kills Σ=88". One analysis now gives such limits in two models of dark energy, others in w0waCDM do not. And the same record of predictions reads dark energy as constant, w = −1 exactly, and says that w0waCDM is then no way out for the mass sum.

## Lighter mass-sum assignment

- Stated internal date: Fork adjudication September 7, 2026.
- Preserved internal record: `PROGRAM_LOCKS.md`, lines 33–35.
- Whole-record SHA256: `9cc4d522872442009f323708fcab910c8a5d83380ba5e8e24c522647961f6621`.
- Earliest recoverable introducing commit: `5edacfb5ddb6c0000a26a7e69212ccbc8e9a9bda`, committer date `2026-09-07T10:04:09Z`.

```text
… After N1 + C1 adjudication (2026-09-07) the
        assignment is narrowed to a two-branch fork, both branches sharp:
        d=6 ⇒ Σ ≈ 88 meV; d=7 ⇒ Σ ≈ 59 meV (both NO). …
```

> **Note of version 2, December 2026.** The fork names about 59 meV. The September selection left d = 6 and d = 7 possible. For an inconclusive selection including d = 6, the rule set before the selection retained the heavier assignment as a hypothesis with its band unchanged. The two-branch test was adopted in a subsequent assessment with the ΛCDM tension already known. A sufficiently precise and model-robust result near 59 meV can thus reject the heavier assignment without rejecting the later fork. The range 58.89–59.96 meV of the paper, for a lightest mass up to 1 meV, is an illustration of October 5, 2026, not an interval fixed in September. The further protection that this branch needs was also stated later than the fork.

## Majorana CP-parity points

- Stated internal date: July 2, 2026.
- Date: section header, line 299.
- Preserved internal record: `predictions.md`, lines 305–309.
- Whole-record SHA256: `04252f647f3aee517fe991481b38199568390e2f1ee1ba685d1ae2897a08a669`.
- Earliest recoverable introducing commit: `326cb1c3eda6b06bba22c726166d9790aca673c7`, committer date `2026-07-06T08:30:40Z`.

```text
- **LAYER 2 — DISCRETE POINTS (geometry-conditional): {4.43, 6.75, 15.62, 17.93} meV.** Obtained by ADDING the
  flavor-geometry layer: real-locus CP parities (δ_CP ∈ {0°,180°} exact) ⟹ Majorana phases LOCKED to {0,π} ⟹ the
  continuous envelope COLLAPSES to 2² sign choices. Phases do NOT smear the points (locked) ; each point carries only
  NME width (~10–20%). A value BETWEEN points (inside the envelope) kills THIS layer (discreteness/parities) while
  Layer 1 survives.
```

> **Note of version 2, December 2026.** The four points and the bands of the paper hold for the heavier assignment with normal ordering. The same record names an internal preference for 15.6 meV; a value at another of the four points would reject that preference and not the set. It also says that a null result which, converted with conservative matrix elements, excludes the lower end of the envelope, 3 to 4 meV, rejects the heavier assignment for light Majorana exchange in normal ordering. The nuclear matrix elements widen the conversion of a decay rate by more than the 10–20% named in the quotation: published ranges for one experiment span a factor of about four.

## Top-mass convergence bet

- Stated internal date: July 3, 2026, with existing measurements known.
- Preserved internal record: `SEVEN_DEEP.md`, lines 4541–4545.
- Whole-record SHA256: `547f3503fda672d8f5b505aeb6a868d070136c8d605e43f60e2600cabff4fa5d`.
- Earliest recoverable introducing commit: `326cb1c3eda6b06bba22c726166d9790aca673c7`, committer date `2026-07-06T08:30:40Z`.

```text
**PRE-REGISTERED (binding, 2026-07-03): λ(M_Pl) = 0 within the scheme band ; since the current central sits
slightly negative (≈ −0.01…−0.007) and m_t is the lever, the framework BETS: true m_t ≈ 171–171.5 GeV (the
stability-boundary value at m_H = 125.1), i.e. ~0.3–0.5 GeV BELOW current direct extractions (the known pole-vs-MC
ambiguity direction). FALSIFIER: future m_t+α_s pinning λ(M_Pl) outside 0 beyond the scheme band (firmly < −0.005
or > +0.005) kills the saturation reading.** …
```

> **Note of version 2, December 2026.** Against the direct combination used in the paper, 172.52 GeV, the interval lies 1.0 to 1.5 GeV lower, not 0.3 to 0.5 GeV. The quotation compares other quantities, whose relation to a pole mass is not settled. A vanishing quartic at the Planck scale and the boundary of stability are not the same condition; see the paper.

## Ultralight scalar point

- Stated internal date: Kill specification July 6, 2026; choice of the pure-anchor point August 28, 2026.

### Kill specification

- Preserved internal record: `predictions.md`, lines 496–497.
- Whole-record SHA256: `04252f647f3aee517fe991481b38199568390e2f1ee1ba685d1ae2897a08a669`.
- Earliest recoverable introducing commit: `a0531d03ebd1daa6d5df3b33e634bba6ce5f9cbe`, committer date `2026-07-06T15:22:21Z`.
- The specification sentence is unchanged since July 6; the threshold table above it was corrected later (record date August 28, 2026; commit `6c9363a6ae9d7871e8a39ac4c9f510a8a440f17d`, August 29, 2026).

```text
Growth rates at α_g ~ 1 are astrophysically fast for m ≤ 4 (years-kyr) ⟹ the operational kill spec: **a
2.5-2.7 M☉ BH with measured χ > 0.9 (or 3+ M☉ with χ > 0.98) of age ≳ kyr kills d=7.** …
```

> **Note of version 2, December 2026.** The cuts select candidates. In the rest-energy approximation the modes 3 and 4 open only below 3.4 and 4.5 solar masses at χ = 0.98 and below 2.6 and 3.5 solar masses at χ = 0.90. The quoted "3+" therefore has an upper end that depends on the mode, and each object needs an open mode that would have slowed it within its age.

### Pure-anchor point

- Preserved internal record: `predictions.md`, lines 632–634.
- Whole-record SHA256: `04252f647f3aee517fe991481b38199568390e2f1ee1ba685d1ae2897a08a669`.
- Earliest recoverable introducing commit: `df081c3422360d246d272e1e58a08a9e4b558fed`, committer date `2026-08-28T16:09:40Z`.

```text
… the d7 resident is an ultralight GAUGE-SINGLET
SCALAR (:393-394, relabeled 2026-07-06 — no F∧F/axion coupling is derived, so this is NOT a dark-photon falsifier) at
the PURE electron anchor `m = m_e·α^7.5 = 4.8102e-11 eV` (~11.63 kHz), tolerance ±1%. …
```

> **Note of version 2, December 2026.** The ladder of June 28, 2026 used 4.5467e-11 eV, normalized at d = 5; the July discussion of black-hole spins already used the pure value, about 4.8e-11 eV. On August 28, with the published limits known, the pure point was chosen, 5.8% above the former and outside ±1%. The same record adds a second test: a confirmed ultralight boson outside this value ±1% that fits no other rung.

## Corrections and scope

- The heavier historical band 87.106–88.361 meV used an atmospheric mass-splitting convention incorrectly. The paper corrects it to 87.76–89.02 meV on October 5, 2026; that corrected band was not registered before the already released cosmological data. Both original and corrected values remain visible.
- The lighter assignment additionally requires protected light eigenmodes; it is not a distinctive mass-sum prediction.
- The original CP derivation and protected maximal atmospheric mixing were withdrawn. The retained phase target needs real effective lepton mass couplings in the physical flavour frame.
- Four original Majorana points become four oscillation-input bands. Nuclear matrix elements affect an experimental conversion, not the mathematical mass in those bands.
- The registered top interval lies near one estimate of the stability boundary; a vanishing Planck-scale quartic is a different condition. The prospective commitment is extraction-method convergence.
- Original black-hole statements are read with the paper's growth-time, mode and interaction premises, not as a claim of existing universal exclusion.

- The August 28 record also called the point safe by a factor 1.26 against one published spin analysis and named a 2.5–3 M☉, χ ≳ 0.9 gate. The paper uses neither statement: it infers no existing exclusion of the point and prints the July 6 kill specification above.
- Within ΛCDM the heavier assignment met its own registered imminent-falsification trigger already at registration (DESI DR2 with CMB data, 64 meV); see the paper's mass-sum section.
