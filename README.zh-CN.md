![AdS/CFT in Lean · 规范理论、引力与形式化证明](docs/cover.png)

<p align="center">
  <a href="README.md">English</a>　 ·　 <a href="docs/Theorems.zh-CN.md">定理索引</a>　 ·　 <a href="docs/Shared.md">共用数学模块</a>　 ·　 <a href="#检查一个证明">检查一个证明</a>
</p>

两个独立的 Lean 4 工程共同研究全息对偶中的数学问题。从感兴趣的物理现象出发，可以直接打开相应的定理，检查它依赖的假设，并沿源码追溯证明。

| [AdS₄/CFT₃ ↗](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/README.zh-CN.md) | [AdS₅/CFT₄ ↗](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/README.zh-CN.md) |
|:---|:---|
| **ABJM 理论与四维引力** | **𝒩 = 4 超对称 Yang–Mills 理论与五维引力** |
| Bethe 真空、保护算符、荷流响应、极值面与 Mellin 振幅 | 有限色秩、可积系统、Wilson 线、超共形谱与黑洞响应 |
| 12,893 个模块 · 1,020,942 行 | 12,836 个模块 · 1,068,969 行 |
| [定理导读](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/docs/Reading-guide.md)　 [源码](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/tree/main/AdS4CFT3)　 [检查示例](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/tree/main/Checks) | [定理导读](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/docs/Reading-guide.md)　 [源码](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/tree/main/AdS5CFT4/AdS5CFT4)　 [检查示例](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/tree/main/AdS5CFT4/Checks) |

## 同一个多项式，两个物理问题

在 4/3 工程的径向振子中，波函数正比于 $e^{-r^2/2}L_n(r^2)$。到了 5/4 工程，同一组拉盖尔多项式出现在有限色秩 Wilson 环的计算里。采用源码中的归一化，对正整数 $N$ 有

$$
W_N(t)=\frac{e^{t^2/2}}{N}\sum_{j=0}^{N-1}L_j(-t^2).
$$

[多项式定义](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4FluxHalfBPSRadialLaguerre.lean#L19) → [轨道积分](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/LaguerreWilson.lean#L83) → [Wilson 环定理](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Localization/LaguerreWilson.lean#L97)

两个工程共用多项式的数学定义，各自推导它在不同物理模型中的作用。[依赖关系表](docs/Shared.md)列出了全部直接引用及其对应源码。

## 按物理问题阅读

| 问题 | AdS₄/CFT₃ | AdS₅/CFT₄ |
|---|---|---|
| 有限秩会改变什么？ | [真空的允许切向](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/D4MixedEveryVacuumCone.lean#L51) | [色秩二的两圈关系](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/BKSRankTwoTwoLoopDegree.lean#L29) |
| 边界测量能确定什么？ | [荷流谱至少两次交叉](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HydroElectricRNSecondSignedMoment.lean#L76) | [非零频率的光学响应](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Gauge/STUOpticalRealBVPComplete.lean#L34) |
| 怎样从谱数据恢复信息？ | [Mellin 径向系数](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/MellinOddKKThirdRadialActualFormula.lean#L54) | [相位可见的原初算符权重](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/SUSY/CollinearPrimaryPhysicalHeadInverse.lean#L27) |

[查看定理、适用条件与证明入口 →](docs/Theorems.zh-CN.md)

## 检查一个证明

两个项目都使用 **Lean 4.37.1 和 Mathlib v4.37.1**。任选一个仓库即可开始，对应的本地依赖已随仓库提供。

<details>
<summary><strong>AdS₄/CFT₃</strong> · 两条吸收谱为什么至少交叉两次？</summary>

```sh
git clone --depth 1 https://github.com/g3173028019-beep/AdS4-CFT3-Lean.git
cd AdS4-CFT3-Lean
lake exe cache get
lake build +AdS4CFT3.HydroElectricRNSecondSignedMoment
lake env lean Checks/Response.lean
```

[定理原文](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/AdS4CFT3/HydroElectricRNSecondSignedMoment.lean#L76) · [检查文件](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/Checks/Response.lean)
</details>

<details>
<summary><strong>AdS₅/CFT₄</strong> · 色秩二时，一圈和两圈算符有什么关系？</summary>

```sh
git clone --depth 1 https://github.com/g3173028019-beep/AdS5-CFT4-Lean.git
cd AdS5-CFT4-Lean/AdS5CFT4
lake exe cache get
lake build +AdS5CFT4.Protected.BKSRankTwoTwoLoopDegree
lake env lean Checks/RankTwo.lean
```

[定理原文](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/AdS5CFT4/Protected/BKSRankTwoTwoLoopDegree.lean#L29) · [检查文件](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/AdS5CFT4/Checks/RankTwo.lean)
</details>

## 收录范围

两个工程均采用 AI 辅助推导和编程，研究特定条件下的数学命题。完整的非微扰 AdS/CFT 对偶仍是开放问题。按两库公开版的物理源码统计，共 **25,729 个模块、2,089,911 行**，不计根导入文件、检查示例以及 122 个共享模块的重复副本。数量反映源码规模，本次整理没有对两库做全量联合编译。

[4/3 核验范围](https://github.com/g3173028019-beep/AdS4-CFT3-Lean#using-the-library) · [5/4 核验范围](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/docs/Scope.md) · [4/3 来源与许可](https://github.com/g3173028019-beep/AdS4-CFT3-Lean/blob/main/docs/ATTRIBUTION.md) · [5/4 来源与许可](https://github.com/g3173028019-beep/AdS5-CFT4-Lean/blob/main/docs/ATTRIBUTION.md)
