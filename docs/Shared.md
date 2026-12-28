# Shared mathematics · 共用数学模块

[Home](../README.md) · [中文首页](../README.zh-CN.md) · [Theorem index](Theorems.md) · [定理索引](Theorems.zh-CN.md)

The [5/4 project file](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/lakefile.toml) points to a [local copy](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/tree/main/AdS4CFT3/AdS4CFT3) of 122 supporting modules from 4/3. This lets each library build from its own checkout. The dependency runs from 5/4 to 4/3. Changes do not propagate automatically.

在 5/4 中，61 个模块直接导入 4/3 的 38 个模块。连同间接依赖，5/4 共收录 122 个共享模块，逐文件比对均与 4/3 原件相同。沿导入关系追踪，5/4 有 3,887 个物理模块可到达这一共享集合。可达性反映文件依赖，不能据此认定每条证明都调用了共享定理。

## Three paths across the libraries · 三条例子

| Object / 数学对象 | AdS₄/CFT₃ | AdS₅/CFT₄ |
|---|---|---|
| Laguerre polynomials / 拉盖尔多项式 | [Radial oscillator](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSRadialLaguerre.lean#L19) | [Finite-rank Wilson loop](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/LaguerreWilson.lean#L97) |
| Clifford rotors / Clifford 旋转 | [Four rotations on occupation states](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HopfClifford.lean#L105) | [Intertwining with the helicity action](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/SharedFock.lean#L51) |
| Fermion occupations / 费米子占据数 | [Finite Fermi sea](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSFermiSea.lean) | [Area of an LLM droplet](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/LLMFermionDroplet.lean#L30) |

## Direct imports · 全部直接引用

Each row links the importing source to the original definitions. Counts use [this 4/3 revision](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/tree/f1f7e4dcdcd2de44589bb4da95b9305475d888aa) and [this 5/4 revision](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/tree/d7784f86499204d7211d9452de273cab9ca6dc02). The two trees share mathematical ingredients. No equivalence between the two physical models is assumed.

### Gauge · 8

| AdS₅/CFT₄ | AdS₄/CFT₃ |
|---|---|
| [BFMutualGreen](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/BFMutualGreen.lean) | [DistantDiskFLMBulkExchange](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/DistantDiskFLMBulkExchange.lean) |
| [BulkSoundMetricLift](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/BulkSoundMetricLift.lean) | [ThermalHairPolarFiniteTransfer](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/ThermalHairPolarFiniteTransfer.lean) |
| [ChaosEFRow](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/ChaosEFRow.lean) | [HorizonEinstein](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HorizonEinstein.lean) |
| [ChaosWarpedRicci](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/ChaosWarpedRicci.lean) | [HorizonDifferential](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HorizonDifferential.lean) |
| [FreeWeylShear](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/FreeWeylShear.lean) | [HopfClifford](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HopfClifford.lean) |
| [KerrHopfFrame](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/KerrHopfFrame.lean) | [RoundThreeFrame](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundThreeFrame.lean) |
| [KerrHydroVorticity](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/KerrHydroVorticity.lean) | [RoundThreeFrame](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundThreeFrame.lean) |
| [ShearSpectralVacuum](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/ShearSpectralVacuum.lean) | [DistantDiskFLMDiracBesselRecurrence](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/DistantDiskFLMDiracBesselRecurrence.lean) · [DistantDiskFLMDiracBesselSchlafli](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/DistantDiskFLMDiracBesselSchlafli.lean) |

### Localization · 12

| AdS₅/CFT₄ | AdS₄/CFT₃ |
|---|---|
| [BPSTConnection](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/BPSTConnection.lean) | [RoundThreeFrame](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundThreeFrame.lean) |
| [D3OpenKK](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/D3OpenKK.lean) | [AngularCasimir](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AngularCasimir.lean) |
| [InstantonComplexSphere](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/InstantonComplexSphere.lean) | [SphereInvariance](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/SphereInvariance.lean) |
| [LaguerreWilson](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/LaguerreWilson.lean) | [D4FluxHalfBPSRadialLaguerre](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSRadialLaguerre.lean) |
| [MaximalGiantOneMode](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/MaximalGiantOneMode.lean) | [D4FluxActualBargmannProbabilityMeasure](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualBargmannProbabilityMeasure.lean) |
| [N1StarFuzzyMass](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/N1StarFuzzyMass.lean) | [AngularCasimir](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AngularCasimir.lean) |
| [OrientifoldCartanHilbert](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/OrientifoldCartanHilbert.lean) | [D4FluxHalfBPSFiniteRankTrace](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSFiniteRankTrace.lean) |
| [WallHyper](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/WallHyper.lean) | [HyperbolicCauchy](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HyperbolicCauchy.lean) · [SechFourier](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/SechFourier.lean) |
| [WallNode](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/WallNode.lean) | [M2FIRankTwoSechModes](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2FIRankTwoSechModes.lean) |
| [WilsonDisk](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/WilsonDisk.lean) | [AnnularRTAngularArea](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AnnularRTAngularArea.lean) · [AnnularRTDisconnectedCaps](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AnnularRTDisconnectedCaps.lean) |
| [WilsonOpenColorCore](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/WilsonOpenColorCore.lean) | [M2AllRankProtectedTraceGramCore](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2AllRankProtectedTraceGramCore.lean) |
| [WilsonOpenWick](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/WilsonOpenWick.lean) | [D4FluxActualFiniteTupleWeylOrbits](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualFiniteTupleWeylOrbits.lean) |

### Moduli · 12

| AdS₅/CFT₄ | AdS₄/CFT₃ |
|---|---|
| [D3AngularSeries](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/D3AngularSeries.lean) | [AngularCasimir](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AngularCasimir.lean) |
| [D3RoundFrame](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/D3RoundFrame.lean) | [RoundThreeFrame](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundThreeFrame.lean) |
| [D3SkewFrame](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/D3SkewFrame.lean) | [RoundThreeFrame](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundThreeFrame.lean) |
| [GlobalKGAngularRank](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/GlobalKGAngularRank.lean) | [AngularCasimir](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AngularCasimir.lean) |
| [GlobalKGPolynomial](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/GlobalKGPolynomial.lean) | [GlobalSpectrum](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/GlobalSpectrum.lean) |
| [LLMBargmannSea](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/LLMBargmannSea.lean) | [D4FluxActualBargmannProbabilityMeasure](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualBargmannProbabilityMeasure.lean) |
| [LLMFermionDroplet](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/LLMFermionDroplet.lean) | [D4FluxHalfBPSFermiSea](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSFermiSea.lean) |
| [LLMPeriodicYoung](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/LLMPeriodicYoung.lean) | [D4FluxHalfBPSFermiSea](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSFermiSea.lean) |
| [LLMProuhetMeasuredMoments](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/LLMProuhetMeasuredMoments.lean) | [D4FluxHalfBPSFermiSea](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSFermiSea.lean) |
| [LLMQuantumRingTomography](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/LLMQuantumRingTomography.lean) | [D4FluxHalfBPSFermiSea](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSFermiSea.lean) |
| [LLMTraceStates](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/LLMTraceStates.lean) | [D4FluxActualSchurCrossingParity](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualSchurCrossingParity.lean) |
| [SphereGeometricLetters](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/SphereGeometricLetters.lean) | [CurlIntertwiner](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/CurlIntertwiner.lean) |

### Perturbative · 3

| AdS₅/CFT₄ | AdS₄/CFT₃ |
|---|---|
| [BargmannTransport](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Perturbative/BargmannTransport.lean) | [D4FluxActualBargmannCreationAdjoint](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualBargmannCreationAdjoint.lean) |
| [TwoFlavorWick](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Perturbative/TwoFlavorWick.lean) | [M2AllRankProtectedCrossSewing](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2AllRankProtectedCrossSewing.lean) |
| [XXXHalfFilledCauchy](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Perturbative/XXXHalfFilledCauchy.lean) | [MellinContactDoubleFourier](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/MellinContactDoubleFourier.lean) |

### Protected · 17

| AdS₅/CFT₄ | AdS₄/CFT₃ |
|---|---|
| [AdjointGaussian](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/AdjointGaussian.lean) | [D4FluxActualBargmannProbabilityMeasure](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualBargmannProbabilityMeasure.lean) |
| [FlavorWickWords](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/FlavorWickWords.lean) | [D4FluxActualFiniteTupleWeylOrbits](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualFiniteTupleWeylOrbits.lean) |
| [GauginoThreeSpeciesTrace](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/GauginoThreeSpeciesTrace.lean) | [M2AllRankProtectedCrossSewing](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2AllRankProtectedCrossSewing.lean) |
| [GiantExtremal](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/GiantExtremal.lean) | [M2ActualProtectedDiagonalBlockProduct](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedDiagonalBlockProduct.lean) |
| [GiantWorldvolumeVectorMode](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/GiantWorldvolumeVectorMode.lean) | [RoundCoframe](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundCoframe.lean) |
| [GlobalTwoFormExterior](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/GlobalTwoFormExterior.lean) | [RoundCoframe](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundCoframe.lean) |
| [MeasuredWick](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/MeasuredWick.lean) | [M2ActualProtectedDiagonalBlockProduct](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedDiagonalBlockProduct.lean) |
| [PlanarSingleCycle](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/PlanarSingleCycle.lean) | [M2ActualProtectedDiagonalPowerTraces](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedDiagonalPowerTraces.lean) · [M2ActualProtectedTraceHermitianRestriction](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedTraceHermitianRestriction.lean) |
| [RepeatedWickMeasuredLite](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/RepeatedWickMeasuredLite.lean) | [D4FluxActualFiniteTupleWeylOrbits](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualFiniteTupleWeylOrbits.lean) |
| [S5HighestWeight](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/S5HighestWeight.lean) | [AngularCasimir](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AngularCasimir.lean) |
| [SPOYoungProbeStability](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/SPOYoungProbeStability.lean) | [D4FluxActualSchurGrading](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualSchurGrading.lean) |
| [SPOYoungZeroStability](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/SPOYoungZeroStability.lean) | [D4FluxActualSchurQuotient](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualSchurQuotient.lean) |
| [SingleParticleProbe](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/SingleParticleProbe.lean) | [M2ActualProtectedDiagonalBlockProduct](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedDiagonalBlockProduct.lean) |
| [SingleTraceGenerators](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/SingleTraceGenerators.lean) | [M2ActualProtectedDiagonalPowerTraces](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedDiagonalPowerTraces.lean) |
| [TenGreenZonalOrthogonality](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/TenGreenZonalOrthogonality.lean) | [SphereInvariance](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/SphereInvariance.lean) |
| [UnitaryTraceSector](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/UnitaryTraceSector.lean) | [D4FluxActualSingleFlavorHilbertSeries](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualSingleFlavorHilbertSeries.lean) · [M2ActualProtectedDiagonalSymmetricImage](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedDiagonalSymmetricImage.lean) · [M2ActualProtectedSchurRank](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualProtectedSchurRank.lean) |
| [WeylHermiteSlater](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/WeylHermiteSlater.lean) | [D4FluxActualSchurChamberBasis](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualSchurChamberBasis.lean) |

### SUSY · 9

| AdS₅/CFT₄ | AdS₄/CFT₃ |
|---|---|
| [BetaContourProfile](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/BetaContourProfile.lean) | [MellinContactDoubleFourier](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/MellinContactDoubleFourier.lean) |
| [CylinderClifford](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/CylinderClifford.lean) | [RoundThreeFrame](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundThreeFrame.lean) |
| [CylinderRightFrame](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/CylinderRightFrame.lean) | [RoundThreeFrame](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/RoundThreeFrame.lean) |
| [FullMixedStableGraph](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/FullMixedStableGraph.lean) | [D4FluxActualFiniteTupleWeylOrbits](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxActualFiniteTupleWeylOrbits.lean) |
| [HooftLineJacobi](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/HooftLineJacobi.lean) | [GlobalSpectrum](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/GlobalSpectrum.lean) |
| [IndexWeylHaar](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/IndexWeylHaar.lean) | [D4FluxIndexHaarProjection](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxIndexHaarProjection.lean) |
| [PositionCasimir](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/PositionCasimir.lean) | [AngularCasimir](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/AngularCasimir.lean) |
| [SharedFock](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/SharedFock.lean) | [HopfClifford](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HopfClifford.lean) |
| [ZaremboSpin](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/ZaremboSpin.lean) | [HopfClifford](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HopfClifford.lean) |
