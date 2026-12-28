# 定理索引

[总览](../README.zh-CN.md) · [English](Theorems.md) · [共用数学模块](Shared.md)

按标题直接打开 Lean 定理。行号对应本次收录的公开版本，假设和符号以声明及其局部定义为准。

## AdS₄/CFT₃

[项目导读](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/docs/Reading-guide.md) · [定理检查](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/tree/main/Checks)

| 定理 | 适用条件与结论 |
|---|---|
| [Bethe 解的存在性](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/TwistedABJMActualSplitAllRankBetheExistence.lean#L68) | 正秩、正能级参数和满足求和条件的四个角，采用指定的配对构造。 |
| [大秩能量极限](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/TwistedABJMActualSplitPhysicalFullEnergyLimit.lean#L45) | 结论适用于选定解族的归一化能量。对所有真空的带符号求和还需另证。 |
| [双覆盖扇区](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/TwistedFlavorDoubleCoverFixedSum.lean#L82) | 用轨道对应和行列式比值计算指定中心作用下固定扇区的贡献。 |
| [真空切锥](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4MixedEveryVacuumCone.lean#L51) | Hessian 检验和占据块、空块条件共同刻画可延拓成可微真空路径的速度。 |
| [迹算符的正范数](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/M2ActualLocalizedTraceDiagonalRadical.lean#L45) | 能级参数为一且 FI 参数为零时，对角矩阵上的取值可辨认局域化扇区的非零范数。 |
| [吸收谱交叉](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HydroElectricRNSecondSignedMoment.lean#L76) | 固定温度、非零动量，满足给定参数条件时至少出现两次交叉。 |
| [阈值稳定性](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/ThermalHairSchwarzBFThresholdStability.lean#L75) | 在规定的视界条件、边界条件和谱不等式下排除指定增长扰动。 |
| [径向 Jacobi 响应](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/DiskQESCovariantRadialJacobiFeedbackClassical.lean#L38) | 量子态 Hessian 和有效矩的连续性作为输入。 |
| [Mellin 径向系数](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/MellinOddKKThirdRadialActualFormula.lean#L54) | 在指定外荷和归一化下提取第三层径向贡献。 |

## AdS₅/CFT₄

[项目导读](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/docs/Reading-guide.md) · [定理检查](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/tree/main/AdS5CFT4/Checks)

| 定理 | 适用条件与结论 |
|---|---|
| [光学边值问题](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/STUOpticalRealBVPComplete.lean#L34) | 在给定入射类和非零实频下，边界源确定外区状态及响应。 |
| [约化标量势](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Moduli/TenS5SL3Potential.lean#L74) | 在选定 SL₃ 扇区中，最终定理给出约化所需的迹恒等式。 |
| [色秩二恒等式](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/BKSRankTwoTwoLoopDegree.lean#L29) | 次数按三个二次迹变量计算。 |
| [色秩三对易子](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/BKSCommWitnessPhysical.lean#L18) | 指定求值给出 −3072。 |
| [两圈核包含](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/BKSActualTwoLoopKernel.lean#L35) | 双味多项式模型中任意色秩均成立。 |
| [BES 积分方程](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Perturbative/BESCuspAllCouplingHilbert.lean#L69) | 在指定函数空间内，对每个实耦合证明存在唯一性。 |
| [QSC 网格极限](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Perturbative/QSCOmegaFamilyFiniteSelection.lean#L16) | 在紧试探族上，假定存在两类残差均趋于零的近似序列，从中提取精确候选解。 |
| [Wilson 环](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/LaguerreWilson.lean#L97) | 按给定归一化把矩阵积分化为拉盖尔多项式有限和。 |
| [基态能量导数](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/CuspLadderFeynmanHellmann.lean#L83) | 针对正耦合、夹角在开区间内的标量梯形图模型。 |
| [相位可见的原初算符](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/CollinearPrimaryPhysicalHeadInverse.lean#L27) | 在块形状与可和性条件下，精确的反演样本可确定非零相位键上的聚合权重。 |
