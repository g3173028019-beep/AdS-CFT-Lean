![AdS/CFT in Lean — Gauge theory, gravity and formal proofs](docs/cover.png)

<p align="center">
  <a href="README.zh-CN.md">中文</a>　 ·　 <a href="docs/Theorems.md">Theorem index</a>　 ·　 <a href="docs/Shared.md">Shared mathematics</a>　 ·　 <a href="#inspect-a-proof">Inspect a proof</a>
</p>

Two independent Lean 4 libraries explore the mathematics of holography. Start with a physical question, follow it to a precise statement, then ask Lean which assumptions the proof uses.

| [AdS₄/CFT₃ in Lean ↗](https://github.com/g3173028019-beep/AdS4-CFT3-Lean) | [AdS₅/CFT₄ in Lean ↗](https://github.com/g3173028019-beep/AdS5-CFT4-Lean) |
|:---|:---|
| **ABJM and four-dimensional gravity** | **𝒩 = 4 super Yang–Mills and five-dimensional gravity** |
| Bethe vacua, protected operators, charged response, extremal surfaces and Mellin amplitudes | Finite colour, integrability, Wilson lines, superconformal spectra and black hole response |
| 12,893 modules · 1,020,942 lines | 12,836 modules · 1,068,969 lines |
| [Reading guide](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/docs/Reading-guide.md)　 [Lean sources](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/tree/main/AdS4CFT3)　 [Checks](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/tree/main/Checks) | [Reading guide](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/docs/Reading-guide.md)　 [Lean sources](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/tree/main/AdS5CFT4/AdS5CFT4)　 [Checks](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/tree/main/AdS5CFT4/Checks) |

## One polynomial, two physical questions

In the AdS₄/CFT₃ library, a radial oscillator has a wavefunction proportional to $e^{-r^2/2}L_n(r^2)$. In the AdS₅/CFT₄ library, the same Laguerre polynomials occur in a finite-rank Wilson loop. In the second calculation, for positive rank $N$, the normalization used in the source gives

$$
W_N(t)=\frac{e^{t^2/2}}{N}\sum_{j=0}^{N-1}L_j(-t^2).
$$

[Define the polynomial](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSRadialLaguerre.lean#L19) → [Evaluate the matrix integral](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/LaguerreWilson.lean#L83) → [Read the Wilson loop theorem](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/LaguerreWilson.lean#L97)

The shared object is the polynomial. Each library derives its own physical application. The [dependency map](docs/Shared.md) traces every direct use of the shared modules.

## Explore by question

| Question | AdS₄/CFT₃ | AdS₅/CFT₄ |
|---|---|---|
| What changes at finite rank? | [Vacuum tangent directions](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4MixedEveryVacuumCone.lean#L51) | [Two-loop action at rank two](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/BKSRankTwoTwoLoopDegree.lean#L29) |
| What can a boundary measurement determine? | [Two crossings in the current spectrum](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HydroElectricRNSecondSignedMoment.lean#L76) | [Optical response at nonzero frequency](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/STUOpticalRealBVPComplete.lean#L34) |
| What can spectral data recover? | [Radial Mellin coefficients](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/MellinOddKKThirdRadialActualFormula.lean#L54) | [Phase-visible primary weights](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/CollinearPrimaryPhysicalHeadInverse.lean#L27) |

[Browse the theorem index and hypotheses →](docs/Theorems.md)

## Inspect a proof

Both libraries use **Lean 4.37.1** and **Mathlib v4.37.1**. Choose one repository. Each includes the local sources it needs.

<details>
<summary><strong>AdS₄/CFT₃</strong> · Why must the two spectra cross at least twice?</summary>

```sh
git clone --depth 1 https://github.com/g3173028019-beep/AdS4-CFT3-Lean.git
cd AdS4-CFT3-Lean
lake exe cache get
lake build +AdS4CFT3.HydroElectricRNSecondSignedMoment
lake env lean Checks/Response.lean
```

[Theorem statement](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HydroElectricRNSecondSignedMoment.lean#L76) · [Inspection file](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/Checks/Response.lean)
</details>

<details>
<summary><strong>AdS₅/CFT₄</strong> · How do the one-loop and two-loop actions relate at colour rank two?</summary>

```sh
git clone --depth 1 https://github.com/g3173028019-beep/AdS5-CFT4-Lean.git
cd AdS5-CFT4-Lean/AdS5CFT4
lake exe cache get
lake build +AdS5CFT4.Protected.BKSRankTwoTwoLoopDegree
lake env lean Checks/RankTwo.lean
```

[Theorem statement](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/BKSRankTwoTwoLoopDegree.lean#L29) · [Inspection file](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/Checks/RankTwo.lean)
</details>

## Scope and sources

These AI-assisted projects formalize selected mathematical statements. The full nonperturbative AdS/CFT correspondence remains open. The figures above count **25,729 physics modules and 2,089,911 lines** across the two public editions. They exclude root imports, check files and the second copy of 122 shared modules. They measure source coverage. Neither combined tree has been rebuilt in full for this index.

[AdS₄/CFT₃ scope](https://github.com/g3173028019-beep/AdS4-CFT3-Lean#using-the-library) · [AdS₅/CFT₄ scope](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/docs/Scope.md) · [4/3 credits](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/docs/ATTRIBUTION.md) · [5/4 credits](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/docs/ATTRIBUTION.md)
