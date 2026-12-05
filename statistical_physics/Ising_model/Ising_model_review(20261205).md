**统计物理（Ising model）期末复习**

- 《统计物理的数学基础》（84760713）第二部分，2026 秋，Prof. Senya Shlosman

- 参考书：Sacha Friedli and Yvan Velenik, *Statistical Mechanics of Lattice Systems: A Concrete Mathematical
Introduction*. Cambridge University Press, 2017.

- 时间：20261130 ~ 20261204

目录：

- [1. 脉络总览](#1-脉络总览)
  - [（a）热力学和统计物理](#a热力学和统计物理)
  - [（b）自旋系统与 Ising 模型](#b自旋系统与-ising-模型)
- [2. 铁磁顺磁相变宏观唯象描述](#2-铁磁顺磁相变宏观唯象描述)
- [3. 有限体积 Gibbs 测度](#3-有限体积-gibbs-测度)
  - [（a）定义（是有限的、明确清楚且可计算的）](#a定义是有限的明确清楚且可计算的)
  - [（b）区域 Markov 性质](#b区域-markov-性质)
    - [设定与记号](#设定与记号)
    - [区域 Markov 性质（domain Markov property）](#区域-markov-性质domain-markov-property)
    - [Gibbs 核的一致性](#gibbs-核的一致性)
  - [（c）局部函数](#c局部函数)
  - [（d）GKS 不等式与关联不等式](#dgks-不等式与关联不等式)
    - [模型、记号与边界条件](#模型记号与边界条件)
    - [GKS 的条件与结论](#gks-的条件与结论)
    - [GKS I 的证明](#gks-i-的证明)
    - [GKS II 的证明思路](#gks-ii-的证明思路)
    - [Gibbs 期望求导与参数单调性](#gibbs-期望求导与参数单调性)
  - [（e）无外场全正（全负）边界条件有限体积和无限体积 Gibbs 测度](#e无外场全正全负边界条件有限体积和无限体积-gibbs-测度)
- [4. 无限体积 Gibbs 测度](#4-无限体积-gibbs-测度)
  - [（a）DLR 条件](#adlr-条件)
  - [（b）`$\mathcal{G}$` 上的序关系](#bmathcalg-上的序关系)
    - [构型偏序与测度的随机序](#构型偏序与测度的随机序)
    - [铁磁性与有限体积的边界条件单调性](#铁磁性与有限体积的边界条件单调性)
    - [正负边界极限 `$\mu^{+}$`，`$\mu^{-}$`；DLR 夹逼](#正负边界极限-mumu-dlr-夹逼)
    - [唯一性判据与边界记忆](#唯一性判据与边界记忆)
  - [（c）均匀最近邻铁磁相互作用及均匀外场 Ising 模型](#c均匀最近邻铁磁相互作用及均匀外场-ising-模型)
    - [纯态](#纯态)
    - [基本性质总结](#基本性质总结)
    - [纯态的个数](#纯态的个数)
  - [（d）均匀铁磁顺磁相变](#d均匀铁磁顺磁相变)
    - [定理 2.8：零外场下的铁磁顺磁相变](#定理-28零外场下的铁磁顺磁相变)
    - [一维不出现铁磁顺磁相变（无自发磁化）](#一维不出现铁磁顺磁相变无自发磁化)
    - [二维的轮廓权重表示（Contour representation of the Gibbs weight）](#二维的轮廓权重表示contour-representation-of-the-gibbs-weight)
    - [指定轮廓的 Peierls 上界（Peierls bound for a prescribed contour）](#指定轮廓的-peierls-上界peierls-bound-for-a-prescribed-contour)
    - [均匀自旋平衡态低温不唯一、高温唯一与共同临界点](#均匀自旋平衡态低温不唯一高温唯一与共同临界点)
- [5. 界面](#5-界面)
  - [（a）Dobrushin 边界条件、对偶界面与零温构型](#adobrushin-边界条件对偶界面与零温构型)
  - [（b）高度模型中的台阶与侧壁能量](#b高度模型中的台阶与侧壁能量)
  - [（c）二维界面为什么会游走](#c二维界面为什么会游走)
    - [随机游走桥的推导](#随机游走桥的推导)
    - [中点高度与整条界面碰到窗口](#中点高度与整条界面碰到窗口)
    - [体积极限里的正负相](#体积极限里的正负相)
  - [（d）三维及以上的低温界面刚性](#d三维及以上的低温界面刚性)
    - [定理 2.10 的磁化比较](#定理-210-的磁化比较)
- [6. 补充内容](#6-补充内容)
  - [（a）术语翻译](#a术语翻译)
  - [（b）一些其他的自旋模型简介](#b一些其他的自旋模型简介)
    - [SOS 模型](#sos-模型)
    - [XY 模型与 BKT 相变](#xy-模型与-bkt-相变)
    - [XYZ 模型（Heisenberg 模型）](#xyz-模型heisenberg-模型)
    - [Potts 模型](#potts-模型)
    - [反射正性（RP，reflection positivity）](#反射正性rpreflection-positivity)
    - [带周期性边界条件的 Ising 模型](#带周期性边界条件的-ising-模型)
- [7. 期末考试题目](#7-期末考试题目)
  - [整体设定](#整体设定)
  - [Problem 1](#problem-1)
  - [Problem 2 （圆柱上的 Ising 模型）](#problem-2-圆柱上的-ising-模型)
  - [Problem 3](#problem-3)
  - [Problem 4](#problem-4)
  - [Problem 5 （Peierls 估计）](#problem-5-peierls-估计)


# 1. 脉络总览


## （a）热力学和统计物理

- 热力学和统计物理二者的研究对象都是*大量微观粒子构成的宏观系统的性质*，但出发点不同：

||方法论|
|--|--|
|热力学|宏观唯象归纳|
|统计物理| 微观量子分析|

||推导方法|
|-|-|
|统计力学|经典力学规律 + 概率论|
|统计物理|量子力学规律 + 概率论|

- 统计物理基本假设：

|||
|---|---|
|出发点|假设系统的宏观物理量是相应的微观物理量的系综平均值|
|主要任务|确定系综的概率分布（即测度）；至于系综平均值是否与（真实）观测平均值相同，那是另一项任务，不一定由统计物理来处理（“统计物理的力学基础”）|
|系综|相空间（构型空间）所承载的概率空间|

- 量子力学基本假设：（和“表示论就是本体论”这一观点是否冲突？注意这里还要考虑时间的影响）

1. 人提出的每个物理量概念只是一个观测的接口，即物理量只能是观测所得到的。
2. 但由不确定性原理，我们无法在某确定的时刻同时准确观测到所有物理量，所以量子系统某时刻的状态并不等同于其在该时刻（所观测到的）物理量的“叠加”。
3. 我们认为量子系统并不具有任何内禀的物理量；系统就是系统本身，所有的物理量都是人赋予的（或人观测到的），或者说是系统状态的一种“表示”（表象）；就像“平面几何不先天就具有坐标系一样”。

## （b）自旋系统与 Ising 模型


注意要以量子力学的观点来理解微观统计物理。

- 我们考虑的自旋系统是一个量子系统，在固定时刻处于一个特定且确定的量子叠加态（构型叠加态，可以是纯态也可以是混合态，用密度矩阵刻画；但为简单起见，对经典 Ising 模型我们不妨假设自旋系统处于纯叠加态，因为经典 Ising 理论所研究的物理量只依赖不同构型的概率），每个构型对应相空间的一个量子态，而相空间上具有相应的“构型概率分布”（测度）。
- 在每个时刻系统不一定恰好处于某个构型对应的量子纯态（而是所有构型的叠加态），但如果人们去观测，则得到的某个准确的构型是系统坍缩之后的结果（就像偏振光的观测一样），当然是以不同概率观测到不同范围内的结果。

- Ising 模型相关内容梳理如下：

|||
|-|-|
|目标|研究铁磁相变与自旋系统热平衡态|
|相变序参量|磁化强度 $m$（磁化矢量）|
|系统的选择|宏观小微观大的介观体积元，然后从微观的角度来看简单等同于 $\Z^{d}$，每个格点处放一个 $\mathbb{S}^{n-1}$ 里的自旋矢量（$O(n)$ 模型；注意 Ising 模型就是 $O(1)$ 模型）；以下主要考虑 Ising 模型|
|磁化强度 $m$ 的计算|带边界条件 $\eta$ 的有限区域平均磁化为 $\|V\|^{-1}\sum_{x\in V}\langle\pi_x\rangle_{\beta,J,h;V}^{\eta}$；而单点磁化为 $\langle\pi_x\rangle = \mu(\pi_x = 1) - \mu(\pi_x = -1)$，其中 $\mu$ 是自旋系统热平衡态对应的一个无限体积 Gibbs 测度，而 $\pi_x$ 是点 $x$ 处取值为 $\pm 1$ 的随机变量|
|构型空间| $\Omega = \{-1,+1\}^{\Z^{d}}$ 取乘积拓扑（可度量化，且紧致），配备 Borel $\sigma$-代数|
|构型空间上的哈密顿量 $H$ |（形式表达式求和）$H(\sigma) = -\sum_{x\sim y}J_{xy}\sigma_x\sigma_y - \sum_{x}h_x\sigma_x$；其中 $J_{xy}\ge 0$ 代表最近邻模型的铁磁相互作用，而 $h_x$ 是逐点外磁场；$x\sim y$ 表示最近邻边|
|有限体积 Gibbs 测度|明确边界条件与边集；定义有限区域带边界条件的哈密顿量 $H$；进而得到有限体积 Gibbs 条件分布 $\sim \exp^{-\beta H}$，其中 $\beta$ 是逆温度；注意只要给定了 Ising 模型的参数（相互作用 $J$、外磁场 $h$、逆温度 $\beta$）以及有界区域和边界条件，那么有限体积 Gibbs 分布就唯一确定了（但无限体积 Gibbs 测度不一定唯一）|
|构型空间上的无限体积 Gibbs 测度| Borel 可测空间 $\Omega$ 上的所有满足 DLR 条件的概率测度称为**无限体积 Gibbs 测度**；某种意义上无限体积 Gibbs 测度可以通过固定边界条件的有限体积 Gibbs 测度取极限得到（$V_n \nearrow \Z^{d}$），当然要取收敛子列，但极限不一定唯一；所有无限体积 Gibbs 测度构成的集合记为 $\mathcal{G}$，是非空弱紧凸集，包含 $\mu^{+}$（对应全正边界条件） 和 $\mu^{-}$（对应全负边界条件）；有了测度就自然可以计算期望和磁化等|
|自旋系统热平衡态|我们认为：自旋系统的每个热平衡态由一个无限体积 Gibbs 测度表征；所以这门课的核心任务就是确定 Ising 模型（或其他模型）上所有无限体积 Gibbs 测度的性质，由此研究（自发）磁化、铁磁顺磁相变和温度的关系等|

- 补充说明：我们说 “给定一个 $\Z^d$ 上的自旋 Ising 模型”，指的是“给定最近邻铁磁相互作用 $J_{xy}\ge 0$，外磁场 $h_x\in\R$，以及逆温度 $\beta\in[0,\infty)$”。 如果 $J_{xy}\equiv J\ge 0$ 为常数，则称该最近邻铁磁相互作用是均匀的；如果 $h_x\equiv h\in\R$ 为常数，则称外磁场是均匀的。均匀 Ising 模型里注意某些无限体积 Gibbs 测度具有平移不变性。

# 2. 铁磁顺磁相变宏观唯象描述

- 自发磁化：无外磁场下磁化强度 $m$ 非零
- 铁磁：具有自发磁化
- 顺磁：不具有自发磁化
- 铁磁-顺磁相变：温度高于居里点为顺磁，温度低于居里点为铁磁（材料维数 $d\ge 2$）；相变过程有某种对称性破缺。
- 均匀 Ising 模型里（最大）磁化（magnetization）定义为 

$$m^{*}(\beta) = \langle\pi_0\rangle^{+} = \mu^{+}(\pi_0 = 1) - \mu^{+}(\pi_0= -1)\in[0,1].$$
零场高温时铁磁相互作用影响不大，各构型概率趋于一致，自发磁化为 $0$；而低温时，系统更倾向于能量最低的基态构型；若考虑 $+$ 边界条件，则零场低温时系统倾向于全是 $+$ 自旋的构型，此时自发磁化趋于 $1$。
- 对均匀 Ising 模型，当维数 $d\ge 2$ 且外磁场为零时，随温度 $T=\beta^{-1}$ 的增大（即 $\beta$ 减小），自发磁化 $m^{*}(\beta)$ 会从 $1$ 开始下降，当温度到达居里点时，$m^{*}(\beta)$ 会下降到 $0$，之后一直为 $0$。



# 3. 有限体积 Gibbs 测度

## （a）定义（是有限的、明确清楚且可计算的）

- 边界条件 $\eta\in\Omega=\{-1,+1\}^{\mathbb{Z}^{d}}$（或 $\eta\in\Omega_{V^c}$）；
- 有限构型空间 $\Omega_{V}^{\eta}$； 
- 边集 $E_{V}^{b}$；
- 有限区域 $V$ 带边界条件 $\eta$ 的哈密顿量 $H$ 及配分函数 $Z$；有限体积 Gibbs 条件分布；
- 注意：只要给定一个 Ising 模型（给定铁磁相互作用 $J_{xy}$、外磁场 $h_x$、逆温度 $\beta$），那么对固定边界条件的有限体积 Gibbs 条件分布是唯一确定的。

## （b）区域 Markov 性质
- Markov 性质：`Prob(future|past) = Prob(future|present)`
- 对有限区域 $V\subseteq W\subset \Z^d$，有 $\gamma_V\gamma_W=\gamma_W$，其中 $\gamma_{\bullet}$ 是有限区域 Gibbs 测度核



### 设定与记号

取 $d\ge1$，在 $\mathbb Z^d$ 上考虑最近邻 Ising 模型，固定有限耦合 $J_{xy}\ge0$、有限实外场 $h_x$ 和有限逆温度 $\beta\ge0$。下述性质也适用于一般情形 $J_{xy}\in\R$，因为证明只用到相互作用的局部性。

- 记全格构型空间为 $\Omega=\{-1,+1\}^{\mathbb Z^d}$，坐标映射为 $\pi_x(\sigma)=\Pi_x(\sigma)=\sigma_x$，而 $\Pi_A$ 表示有限区域 $A$ 上全部坐标的限制映射。

- 对有限区域 $V$，记 $V^c=\mathbb Z^d\setminus V$，令 $E_V^b$ 为至少有一个端点在 $V$ 内的无序最近邻边集。给定外部构型 $\eta_{V^c}$ 后，允许的完整构型组成 $\Omega_V^\eta=\{\sigma\in\Omega:\sigma_{V^c}=\eta_{V^c}\}$。有限体积能量和 Gibbs 测度为
$$
H_V^\eta(\sigma)=-\sum_{\{x,y\}\in E_V^b}J_{xy}\sigma_x\sigma_y-\sum_{x\in V}h_x\sigma_x,
\qquad
\mu_V^\eta(\{\sigma\})=\frac{e^{-\beta H_V^\eta(\sigma)}}{Z_V^\eta}
\quad(\sigma\in\Omega_V^\eta),
$$
其中 $Z_V^\eta$ 是该权重对所有允许构型的和。把 $\mu_V^\eta$ 视为 $\Omega$ 上的测度时，外部坐标始终固定为 $\eta_{V^c}$。

### 区域 Markov 性质（domain Markov property）

- 取有限区域 $V\subseteq W$ 和固定的 $W$ 外部构型 $\eta_{W^c}$。若 $s_0\in\{-1,+1\}^{W\setminus V}$ 指定了 $W\setminus V$ 上的自旋，将  $\eta_{W^c}$ 和 $s_0$  拼成一个 $V$ 外部构型 $(\eta\cup s_0)_{V^c}$。则区域 Markov 性质说的是：对任意 $s\in\{-1,+1\}^V$，
$$
\mu_W^\eta\bigl(\Pi_V=s\mid\Pi_{W\setminus V}=s_0\bigr)
=\mu_V^{\eta\cup s_0}(\Pi_V=s).
$$
所有允许构型的权重严格为正，因此这里的条件事件有正概率。

- 固定 $s_0$ 与 $\eta_{W^c}$ 后，$H_W^\eta$ 中随 $V$ 内自旋变化的部分恰是 $H_V^{\eta\cup s_0}$。其余能量项给每种 $V$ 内构型的权重乘上同一个因子，归一化时该因子约去。对最近邻模型，右侧分布只依赖外顶点边界 $\partial^{\mathrm{out}}V=\{y\notin V:\exists x\in V,\ y\sim x\}$ 上的自旋。

### Gibbs 核的一致性 

定义 $\gamma_V(\eta,\cdot)=\mu_V^\eta$，并记 $(\gamma_V f)(\eta)=\int_\Omega f(\sigma)\,\gamma_V(\eta,d\sigma)$，其中 $f$ 是有界可测函数。约定 $(\gamma_W\gamma_V)f=\gamma_W(\gamma_V f)$，即先按 $\gamma_W$ 抽样，再对得到的构型应用 $\gamma_V$。当 $V\subseteq W$ 时，
$$
\gamma_W\gamma_V=\gamma_W,\qquad \gamma_V\gamma_W=\gamma_W.
$$
第一个等式来自上面的条件分布公式与全期望公式。先抽取 $W$ 内自旋，再按刚抽到的外部自旋重抽 $V$，最终分布仍是 $\mu_W^\eta$。第二个等式成立是因为先重抽 $V$ 只改变 $W$ 内的坐标，而接下来重抽 $W$ 时只使用 $W^c$ 上的边界。

## （c）局部函数

- **定义：** 若存在有限集合 $S\subseteq\mathbb Z^d$，使得 $\sigma|_S=\tau|_S$ 时总有 $f(\sigma)=f(\tau)$，则称 $f:\Omega\to\mathbb R$ 为**局部函数**。能决定 $f$ 的取值的最小坐标集 $S$ 称为它的**支撑集**，记为 $\operatorname{supp}(f)$。例如，

  $$
  \operatorname{supp}(\pi_x)=\{x\},\qquad
  \operatorname{supp}(\pi_x\pi_y)=\{x,y\}\quad(x\ne y).
  $$

- **局部函数的 Fourier 展开：** 假设 $f\colon\Omega\rightarrow\R$ 是局部函数，记 $S=\operatorname{supp}(f)$，将 $f$ 视为 $\{-1,+1\}^S$ 上的函数。对 $A\subseteq S$，写 $\pi_A(\sigma)=\prod_{x\in A}\sigma_x$，其中 $\pi_\varnothing=1$。记 $\nu_S$ 为 $S$ 上独立且等概率取 $\pm1$ 的自旋乘积测度，则有如下展开式：

  $$
  f=\sum_{A\subseteq S}\widehat f_A\,\pi_A,
  $$
其中系数 $\widehat f_A$ 由下述表达式给出：
  $$
  \widehat f_A=\mathbb E_{\nu_S}[f\pi_A]
  =2^{-|S|}\sum_{\sigma\in\{-1,+1\}^S}f(\sigma)\pi_A(\sigma).
  $$

  注意当 $A=B$ 时，$\pi_A\pi_B=1$。当 $A\ne B$ 时，$\pi_A\pi_B=\pi_{A\triangle B}$ 在 $\nu_S$ 下的期望为零。因此这 $2^{|S|}$ 个乘积函数 $\{\pi_A\}_{A\subseteq S}$ 构成该有限函数空间的一组标准正交基，故 $f$ 的展开唯一。

## （d）GKS 不等式与关联不等式

GKS（Griffiths–Kelly–Sherman）不等式适用于任意维数 $d\ge1$ 的有限体积铁磁 Ising 模型，但需要边界条件和外场满足一定的要求（有效外场非负）。

### 模型、记号与边界条件


- 取有限区域 $V\subset\mathbb Z^d$，令 $E_V$ 为两端都在 $V$ 内的无序最近邻边集。给定外部构型 $\eta\in\{-1,+1\}^{V^c}$。用 $\sigma\in\{-1,+1\}^{V}$ 表示一个具体内部构型，用 $\pi_A$ 表示自旋乘积随机变量：（$A\subseteq V$）

$$
\pi_A(\sigma)=\prod_{x\in A}\sigma_x,\qquad
\pi_\varnothing=1,\qquad
\pi_x=\pi_{\{x\}},\qquad
\pi_{x,y}=\pi_{\{x,y\}}=\pi_x\pi_y\quad(x\ne y).
$$

由于 $\sigma_x^2=1$，故对任意 $A,B\subseteq V$ 都有 $\pi_A\pi_B=\pi_{A\triangle B}$，其中 $A\triangle B$ 是对称差集。

- 设 $J_{xy}$ 和 $h_x$ 分别是物理耦合与物理外场，$\beta\in[0,\infty)$ 是逆温度。对于跨界最近邻边 $\{x,y\}$，其中 $x\in V$、$y\notin V$，能量项 $-J_{xy}\sigma_x\eta_y$ 可以并入 $x$ 处的外场。因此对 $x\in V$，我们定义如下的**有效外场** $b_x^\eta$，并写出有限体积能量和有限体积条件 Gibbs 分布：

$$
\begin{aligned}
b_x^\eta&=h_x+\sum_{\substack{y\sim x\\y\notin V}}J_{xy}\eta_y,\\
H_V^\eta(\sigma)
&=-\sum_{\{x,y\}\in E_V}J_{xy}\sigma_x\sigma_y-\sum_{x\in V}b_x^\eta\sigma_x,\quad \sigma\in\{-1,+1\}^{V},  \\
\mu_{\beta,J,h;V}^\eta(\{\sigma\})
&=(Z^\eta)^{-1}\cdot e^{-\beta H_V^\eta(\sigma)},
\qquad Z^\eta=\sum_{\sigma\in\{-1,+1\}^V}e^{-\beta H_V^\eta(\sigma)}.
\end{aligned}
$$

下文用 $\langle F\rangle$ 表示随机变量 $F$ 在该有限体积 Gibbs 测度 $\mu_{\beta,J,h;V}^\eta$ 下的期望，用 $\operatorname{Cov}(F,G)=\langle FG\rangle-\langle F\rangle\langle G\rangle$ 表示两个随机变量 $F,G$ 在该分布下的协方差。若把 $\beta$ 吸收到指数系数中，就得到讲义 Theorem 2.3 使用的记号。但我们始终把 $\beta$ 显式写在 $e^{-\beta H}$ 里。

### GKS 的条件与结论

假设所有内部耦合 $J_{xy}\ge0$，且所有有效外场 $b_x^\eta\ge0$。那么对任意 $A,B\subseteq V$，及任意逆温度 $\beta\in[0,\infty)$， 有以下结论：

1. **GKS I（讲义式（2.20））**

   $$
   \langle\pi_A\rangle\ge0.
   $$

2. **GKS II（讲义式（2.21））**

   $$
   \langle\pi_A\pi_B\rangle\ge\langle\pi_A\rangle\langle\pi_B\rangle,
   \qquad \operatorname{Cov}(\pi_A,\pi_B)\ge0.
   $$

3. **参数单调性（讲义式（2.22））：** 固定同一个有限区域 $V$ ，允许两组不同逆温度 $\beta,\beta'\in[0,\infty)$ 和不同的边界条件 $\eta,\eta'$，两组铁磁相互作用耦合系数和外磁场也允许不同也不要求均匀。若 Gibbs 指数中的系数逐项满足 $\beta J_{xy}\ge\beta'J'_{xy}\ge0$（对每条内部边）和 $\beta b_x^\eta\ge\beta'b_x^{\prime,\eta'}\ge0$（对每个 $x\in V$），则

   $$
   \langle\pi_A\rangle_{\beta,J,h;V}^{\eta}
   \ge\langle\pi_A\rangle_{\beta',J',h';V}^{\eta'}.
   $$

> 例如，固定 $\beta$，取相同的非负内部耦合和零外场。全正边界产生非负有效外场（只考虑铁磁相互作用），而自由边界的有效外场为零，因此对任意 $A\subseteq V$，GKS 不等式给出
$$
\langle\pi_A\rangle_{\beta,J,0;V}^+\ge\langle\pi_A\rangle_{\beta,J,0;V}^{\mathrm{free}}.
$$

补充说明：
1. 对全正边界条件 $\eta = +$，若物理外场非负（跨界耦合自然非负，只考虑铁磁相互作用），则 $b_x^\eta\ge0$。对自由边界，删除跨界耦合，此时 $b_x=h_x$。对混合边界，应逐点检查有效外场，因为正、负外部自旋分别贡献 $+J_{xy}$ 和 $-J_{xy}$。比较两组带边界参数时，也要比较它们各自的有效外场。

2. **任意固定边界下的反例。（由此说明条件“有效外场 $b_x^\eta\ge 0$ 不能去掉”）** 对任意 $d\ge1$，取相邻两点 $V=\{x,y\}$，令所有最近邻耦合为 $J>0$，$h=0$，$\beta>0$，并取全负边界。两点的有效外场均为 $-(2d-1)J$。构型 $(-1,-1)$ 的权重大于 $(+1,+1)$，两个一正一负的构型等权，所以 $\langle\pi_x\rangle=\langle\pi_y\rangle=m<0$，违反 GKS I。令 $c=\langle\pi_x\pi_y\rangle$，有限温度下两个自旋有正概率不相等，所以 $c<1$。于是

$$
\operatorname{Cov}(\pi_x,\pi_x\pi_y)=m(1-c)<0,
$$

GKS II 也会失败。对成对铁磁模型，任意固定边界和任意实外场下仍有 FKG 正关联，即两个逐点递增函数的协方差非负。$\pi_x\pi_y$ 在逐点偏序下并非递增函数，因此这个反例与 FKG 相容。

### GKS I 的证明

对内部边 $e=\{x,y\}$ 以及 $V$ 上的构型 $\sigma$，将 $e^{\beta J_e\sigma_x\sigma_y}$ 展开成 Taylor 级数。对每个点 $x$，也展开 $e^{\beta b_x^\eta\sigma_x}$：

$$
e^{\beta J_e\sigma_x\sigma_y}
=\sum_{n_e\ge0}\frac{(\beta J_e)^{n_e}}{n_e!}\sigma_x^{n_e}\sigma_y^{n_e},
\qquad
e^{\beta b_x^\eta\sigma_x}
=\sum_{m_x\ge0}\frac{(\beta b_x^\eta)^{m_x}}{m_x!}\sigma_x^{m_x}.
$$

把各因子的展开相乘，再乘上 $\pi_A(\sigma)$。每项都是系数非负的自旋单项式，而 $\sigma_x$ 的幂次取遍

$$
s_x=\mathbf 1_{\{x\in A\}}+m_x+\sum_{\substack{e\in E_V\\ x\in e}}n_e,\quad 其中\ \  n_e, m_x=0,1,2,\cdots
$$

将给出同一组幂次 $\mathbf s=(s_x)_{x\in V}$ 的项合并，记其总系数为 $C_{\mathbf s}\ge0$。各级数绝对收敛，因为所有自旋的绝对值为 $1$，所以可以换序求和。对每个 $\mathbf s$，

$$
\sum_{\sigma\in\{-1,+1\}^V}\prod_{x\in V}\sigma_x^{s_x}
=\prod_{x\in V}\bigl(1+(-1)^{s_x}\bigr)
=\begin{cases}
0,&\text{至少一个 }s_x\text{ 为奇数},\\
2^{|V|},&\text{所有 }s_x\text{ 均为偶数}.
\end{cases}
$$

若某点的幂次为奇数，固定其余自旋后，该点取正和取负的两项恰好抵消。若所有幂次均为偶数，每个构型都贡献 $1$。因此 $\langle\pi_A\rangle=(2^{|V|}/Z^\eta)\sum_{\mathbf s:\,\forall x,\ s_x\text{ 为偶数}}C_{\mathbf s}\ge0$。

### GKS II 的证明思路

取两份独立的 Gibbs 构型，用 $\sigma,\tau$ 表示两份具体构型。协方差等于

$$
\operatorname{Cov}(\pi_A,\pi_B)
=\frac12\mathbb E_{\mu\otimes\mu}\!\left[
  \bigl(\pi_A(\sigma)-\pi_A(\tau)\bigr)
  \bigl(\pi_B(\sigma)-\pi_B(\tau)\bigr)
\right].
$$

令 $u_x=(\sigma_x+\tau_x)/2$、$v_x=(\sigma_x-\tau_x)/2$。每个 $(u_x,v_x)$ 的取值集合为 $\{(1,0),(-1,0),(0,1),(0,-1)\}$。两份样本的 Gibbs 指数之和为

$$
2\beta\sum_{\{x,y\}\in E_V}J_{xy}(u_xu_y+v_xv_y)
+2\beta\sum_{x\in V}b_x^\eta u_x.
$$

两个差值中的每一个都有形如 $\prod_{x\in A}(u_x+v_x)-\prod_{x\in A}(u_x-v_x)$ 的展开。含偶数个 $v$ 因子的项抵消，含奇数个 $v$ 因子的项保留且系数为 $2$。将这两个差值与 Gibbs 指数的 Taylor 展开相乘，得到系数均非负的单项式。对四个允许的 $(u_x,v_x)$ 值逐点求和，任一幂次为奇数的项因符号对称而抵消，两个幂次均为偶数的项逐项非负。由此协方差非负。

### Gibbs 期望求导与参数单调性

以下是有限体积 Gibbs 测度的一些一般性的讨论：
1. 固定 $\beta$ 和边界条件，令能量 $H_t(\sigma)$ 光滑依赖实参数 $t$，并取与 $t$ 无关的可观测量 $F$。写

$$
Z_t=\sum_{\sigma\in \Omega_V} e^{-\beta H_t(\sigma)},\qquad
\mu_t(\{\sigma\})=\frac{e^{-\beta H_t(\sigma)}}{Z_t},\qquad
\langle F\rangle_t=\sum_{\sigma\in\Omega_V} F(\sigma)\mu_t(\{\sigma\}).
$$

（有限和可以逐项求导。）指数的导数带下来 $-\beta\,\partial_t H_t(\sigma)$，而配分函数的对数导数为 $\partial_t Z_t/Z_t=-\beta\langle\partial_t H_t\rangle_t$。于是商法则给出

$$
\partial_t\mu_t(\{\sigma\})=-\beta\,\mu_t(\{\sigma\})
 \bigl(\partial_t H_t(\sigma)-\langle\partial_t H_t\rangle_t\bigr).
$$

括号内减去的平均值来自归一化。对 $\beta>0$，当 $t$ 略微增加时，能量变化率低于平均值的构型会获得更多概率，高于平均值的构型会失去概率。将上式乘上 $F(\sigma)$ 并对构型求和，得到

$$
\partial_t\langle F\rangle_t
=-\beta\bigl(\langle F\,\partial_t H_t\rangle_t
-\langle F\rangle_t\langle\partial_t H_t\rangle_t\bigr)
=\beta\,\operatorname{Cov}_{\mu_t}(F,-\partial_t H_t).
$$

2. 一个基本的应用是取 $F=\pi_A$，而参数 $t$ 可取内部耦合 $J_{xy}$ （$\{x,y\}\in E_V$）或 $h_x$（$x\in V$），此时 $F$ 是与 $t$ 无关的可观测量。对内部边耦合，$\partial_{J_{xy}}H=-\pi_x\pi_y$。对物理外场，$\partial_{h_x}H=-\pi_x$。因此

$$
\frac{\partial}{\partial J_{xy}}\langle\pi_A\rangle
=\beta\,\operatorname{Cov}(\pi_A,\pi_{x}\pi_{y}),
\qquad
\frac{\partial}{\partial h_x}\langle\pi_A\rangle
=\beta\,\operatorname{Cov}(\pi_A,\pi_x).
$$

若求导的是跨界边的耦合，其中 $x\in V$、$y\notin V$，则外部自旋固定为 $\eta_y$，所以

$$
\frac{\partial}{\partial J_{xy}}\langle\pi_A\rangle
=\beta\eta_y\,\operatorname{Cov}(\pi_A,\pi_x).
$$

这些偏导恒等式对任意固定边界和任意实外场成立。若对物理参数求导，式中带有 $\beta$。把 Gibbs 指数中的系数 $\beta J_{xy}$ 和 $\beta b_x$ 当作独立变量时，相应偏导就是协方差本身。

- 在 GKS 的条件下，GKS II 保证对 Gibbs 指数中各系数的偏导均非负。把这些系数从 $(\beta'J',\beta'b')$ 线性插值到 $(\beta J,\beta b)$，沿途每个系数都非负且非减。对沿途的期望导数积分，即得第 3 条。

- 特别的，**固定非负的内部耦合和非负有效外场时，$\langle\pi_A\rangle$ 随逆温度 $\beta$ 增大而单调不减**，因此在正温度下随物理温度 $T=1/\beta$（取 $k_B=1$）增大而单调不增。跨界边连到负自旋时，单独增加该边的耦合会降低有效外场，在 GKS 的适用范围内，对应的偏导非正。

## （e）无外场全正（全负）边界条件有限体积和无限体积 Gibbs 测度

- 取外场 $h=0$，考虑全正边界条件 $+$，利用 GKS 不等式知：对任意有限区域 $A\subseteq V\subseteq W\subset \Z^{d}$，我们有
$$
\langle\pi_{A}\rangle_{\beta,J,0;V}^{+}\ge \langle\pi_{A}\rangle_{\beta,J,0;W}^{+}.
$$

> 证明：
>
> 固定 $d\ge1$、有限逆温度 $\beta\ge0$、非负最近邻耦合与零外场。以下用 $\langle\cdot\rangle_W^+$ 简记大区域 $W$ 中全正边界下的期望。令区域 $S=W\setminus V$，并设事件 $F=\{\pi_x=+1\text{ 对所有 }x\in S\}$。有限参数下所有内部构型的 Gibbs 权重均为正，故 $\mathbb P_W^+(F)>0$。
>
> 给定事件 $F$ 后，$W\setminus V$ 的自旋全为正，而 $W$ 外的自旋原本就全为正。由区域 Markov 性质，$V$ 内的条件分布恰好是 $V$ 上的全正边界 Gibbs 分布。由于 $A\subseteq V$，有
>
> $$
> \langle\pi_A\rangle_{\beta,0;V}^{+}
> =\frac{\langle\pi_A\mathbf 1_F\rangle_W^+}{\langle\mathbf 1_F\rangle_W^+}.
> $$
>
> 将全正事件的指示函数展开为自旋乘积的非负线性组合，
>
> $$
> \mathbf 1_F=\prod_{x\in S}\frac{1+\pi_x}{2}
> =2^{-|S|}\sum_{B\subseteq S}\pi_B.
> $$
>
> 大区域 $W$ 的内部耦合非负，零外场加全正边界产生的有效外场也非负。因此可对每一项应用 GKS II，得到
>
> $$
> \langle\pi_A\mathbf 1_F\rangle_W^+
> =2^{-|S|}\sum_{B\subseteq S}\langle\pi_A\pi_B\rangle_W^+
> \ge \langle\pi_A\rangle_W^+\,2^{-|S|}\sum_{B\subseteq S}\langle\pi_B\rangle_W^+
> =\langle\pi_A\rangle_W^+\langle\mathbf 1_F\rangle_W^+.
> $$
>
> 两边除以 $\langle\mathbf 1_F\rangle_W^+>0$，即得 $\langle\pi_A\rangle_{\beta,0;V}^{+}\ge\langle\pi_A\rangle_{\beta,0;W}^{+}$。证毕。



- 故对 $V_{n}=[-n,n]^d$，当 $n$ 增大时，$\langle\pi_0\rangle_{\beta,J,0;V_n}^{+}\ge 0$ 会减小（逆温度 $\beta$ 固定）；特别的，单调递减极限
$$
m^{*}(\beta)=\langle\pi_0\rangle^{+}=\lim_{n\rightarrow\infty}\langle\pi_0\rangle_{\beta,J,0;V_n}^{+}\ge 0
$$
存在，称为该自旋的 Ising 模型（给定铁磁相互作用 $J$ 和零外场 $h=0$）在原点处的自发磁化强度。若外场为零且铁磁相互作用均匀，则 Ising 模型在不同点处的自发磁化相同，称为该自旋 Ising 模型的自发磁化强度。

- 注意到，对全负边界条件 $-$，我们有：
$$
\langle\pi_0\rangle^{-}=\lim_{n\rightarrow\infty}\langle\pi_0\rangle_{\beta,J,0;V_n}^{-}=-\lim_{n\rightarrow\infty}\langle\pi_0\rangle_{\beta,J,0;V_n}^{+}=-m^{*}(\beta)\leq 0.
$$
特别的，此时 “$\langle\pi_0\rangle^{+}=\langle\pi_0\rangle^{-}$” 等价于 “$m^{*}(\beta)=0$”，即（均匀）自旋系统无自发磁化，为顺磁态。

# 4. 无限体积 Gibbs 测度

给定铁磁相互作用 $J$、外场 $h$ 以及逆温度 $\beta$，构型空间 $\Omega=\{-1,1\}^{\Z^d}$ 上的所有满足 DLR 条件的 Borel 概率测度称为**无限体积 Gibbs 测度**。

- 每个无限体积 Gibbs 测度对应于该自旋 Ising 模型的一个热平衡态（这是 Ising 模型的基本假设和出发点）；
- 所有无限体积 Gibbs 测度构成的集合记为 $\mathcal{G}$ 或 $\mathcal{G}_{\beta,J,h}$。

## （a）DLR 条件

  DLR 是 **Dobrushin–Lanford–Ruelle** 的缩写，英文全称为 **Dobrushin–Lanford–Ruelle equations**。它要求无限体积测度在给定有限区域外的自旋后，区域内的条件分布与使用该外部构型作为边界条件的有限体积 Gibbs 分布一致。

  - 具体来说，固定 $d\ge1$、有限逆温度 $0\le\beta<\infty$、有限的最近邻耦合 $J_{xy}\ge0$ 和物理外场 $h_x\in\mathbb R$。记 $\Omega=\{-1,+1\}^{\mathbb Z^d}$，$\Pi_U(\sigma)=(\sigma_x)_{x\in U}$ 为到坐标顶点集 $U$ 的投影，$\mathcal F_U=\sigma(\Pi_U)$ 为这些坐标生成的 $\sigma$ 代数。全格的 Borel $\sigma$ 代数是 $\mathcal F=\mathcal F_{\mathbb Z^d}$。

  - 对有限区域 $V\subset\mathbb Z^d$，令 $V^c=\mathbb Z^d\setminus V$。给定外部自旋 $\Pi_{V^c}(\eta)$ 后，对每个内部构型 $s\in\{-1,+1\}^V$，将 $s$ 和 $\Pi_{V^c}(\eta)$ 拼接成完整构型 $\widetilde\sigma$。记 $E_V^b$ 为至少有一个端点在 $V$ 内的无序最近邻边集。有限体积 Gibbs 概率为

  $$
  \begin{aligned}
  H_V^\eta(s)&=-\sum_{\{x,y\}\in E_V^b}J_{xy}\widetilde\sigma_x\widetilde\sigma_y
  -\sum_{x\in V}h_xs_x,\\
  \mu_V^\eta(\Pi_V=s)&=\frac{e^{-\beta H_V^\eta(s)}}{Z_V^\eta},
  \qquad
  Z_V^\eta=\sum_{t\in\{-1,+1\}^{V}}e^{-\beta H_V^\eta(t)}.
  \end{aligned}
  $$

  - 概率测度 $\mu$ 满足 **DLR 条件**，当且仅当对每个有限区域 $V$ 和每个 $s\in\{-1,+1\}^V$，

  $$
  \mu\bigl(\Pi_V=s\mid\mathcal F_{V^c}\bigr)(\eta)
  =\mu_V^\eta(\Pi_V=s)
  \qquad\text{对 }\mu\text{-几乎处处的 }\eta\in\Omega.
  $$

  左侧是给定全部外部自旋后的条件概率。
  
  >注：DLR 条件也可以用积分来定义：对每个由外部自旋决定的事件 $B\in\mathcal F_{V^c}$，有
  >$$
  >\mu\bigl(B\cap\{\Pi_V=s\}\bigr)
  >=\int_B\mu_V^\eta(\Pi_V=s)\,\mu(d\eta).
  >$$
  >若用前文的 Gibbs 核 $\gamma_V(\eta,\cdot)=\mu_V^\eta$，其中 $\mu_V^\eta$ 视为外部坐标固定的全格测度，则等价地可写成对每个有限 $V$ 都有 $\mu\gamma_V=\mu$。即对每个有界 Borel 可测函数 $f:\Omega\to\mathbb R$，
  >$$
  >\int_\Omega(\gamma_V f)(\eta)\,\mu(d\eta)=\int_\Omega f(\sigma)\,\mu(d\sigma),
  >\qquad
  >(\gamma_V f)(\eta)=\int_\Omega f(\sigma)\,\gamma_V(\eta,d\sigma).
  >$$
  >这个等式表示先从 $\mu$ 抽一份完整构型，再保留 $V^c$ 上的自旋，并按相应的有限体积 Gibbs 分布重抽 $V$ 内的自旋，所得完整构型仍服从 $\mu$。

## （b）`$\mathcal{G}$` 上的序关系

本节考虑 $\mathbb Z^d$ 上的最近邻铁磁 Ising 模型，其中 $d\ge1$，$0\le\beta<\infty$，每条边的物理耦合 $J_{xy}\ge0$ 且有限，每个点的物理外场 $h_x\in\mathbb R$。

- 除特别说明，比较的测度都对应同一组 $(\beta,J,h)$。
- 有限体积 Gibbs 权重为 $e^{-\beta H}$。
- 具体构型记为 $\sigma$，坐标随机变量记为 $\pi_x(\sigma)=\sigma_x$，自旋乘积记为 $\pi_A(\sigma)=\prod_{x\in A}\sigma_x$。
- 测度对可观测量的期望简写为 $\mu(f)=\langle f\rangle^{\mu}=\int_{\Omega} f\ d\mu$。

### 构型偏序与测度的随机序

1. 对 $\Omega=\{-1,+1\}^{\mathbb Z^d}$ 中的构型，定义逐点偏序

$$
\sigma\le\tau
\quad\Longleftrightarrow\quad
\sigma_x\le\tau_x\quad\text{对每个 }x\in\mathbb Z^d.
$$

有限区域上的定义相同，但只比较区域内的坐标点。

2. 若 $\sigma\le\tau$ 蕴含 $f(\sigma)\le f(\tau)$，就称 $f$ 为**递增函数**。
3. 若随机变量 $f$ 只依赖有限个格点，就称它为**局部函数**。例如，有限集合 $A$ 中的正自旋数 $\sum_{x\in A}\mathbf 1_{\{\pi_x=+1\}}$，以及事件 $\{\pi_x=+1,\ \forall x\in A\}$ 的示性函数，都是递增局部函数。含两个或更多格点的自旋乘积 $\pi_A$ 一般并非递增函数。

4. 对 $\Omega$ 上的两个概率测度 $\mu,\nu$，定义**随机序（stochastic order）**

$$
\mu\preceq\nu
\quad\Longleftrightarrow\quad
\mu(f)\le\nu(f)\quad 对每个有界递增局部函数\  f.
$$

等价地，可以把 $\mu$ 和 $\nu$ 实现为同一概率空间上的两个随机构型 $X\sim\mu$、$Y\sim\nu$，使 $\mathbb P(X_x\le Y_x,\ \forall x)=1$。这种联合分布称为**有序耦合**。从有序耦合取期望可直接得到随机序。反过来，随机序给出每个有限窗口上的随机序，由 Strassen 定理可在窗口内构造有序耦合。将其延拓为具有原边缘 $\mu,\nu$ 的全格耦合，再沿穷尽窗口取弱子列极限。构型对空间紧致，每个坐标上的有序事件是闭集，所以极限在每个坐标几乎必然有序。格点可数，于是同时在所有坐标有序。

5. 在有序耦合下，一点上发生分歧时，只有 $(X_x,Y_x)=(-1,+1)$ 这种可能（注意另一种情况 $(X_x,Y_x)=(+1,-1)$ 的概率为 $0$），且此时 $Y_x-X_x=2$，因此

$$
\mathbb P(X_x\ne Y_x)
=\frac12\mathbb E[Y_x-X_x]
=\frac12\bigl(\nu(\pi_x)-\mu(\pi_x)\bigr).
$$

特别地，如果 $\mu\preceq\nu$ 且它们在每个点 $x\in\Z^d$ 的磁化相等，那么两个随机构型在所有坐标上几乎必然相等，故 $\mu=\nu$。这也给出了随机序的反对称性。自反性和传递性由期望定义直接得到。

### 铁磁性与有限体积的边界条件单调性

- 设 $V\subset \Z^d$ 是有限区域。在给定完整外部以及其余内部自旋 （共同记为）$\omega$ 后，单点 $x\in V$ 取**正自旋**的条件概率为

$$
p_x(\omega)
=\frac{1+\tanh\!\left(\beta\left[h_x+\sum_{y\sim x}J_{xy}\omega_y\right]\right)}2.
$$

> （注意 $\tanh t=(e^t-e^{-t})/(e^t+e^{-t})$，$\forall t\in\R$.）

这是因为固定其他自旋后，与 $\sigma_x$ 有关的哈密顿量（能量）为 $H=-\sigma_x(h_x+\sum_{y\sim x}J_{xy}\omega_y)$，概率分布 $\sim e^{-\beta H}$，而 $\sigma_x$ 只有 $1,-1$ 两种取值。由于 $J_{xy}\ge0$、$\beta\ge0$，$p_x$ 随每个邻居的自旋单调不减，对 $h_x$ 的符号没有要求。

- 若 $\eta\le\xi$ 在 $V^c$ 上成立，则有限体积 Gibbs 测度满足

$$
\mu_V^\eta\preceq\mu_V^\xi.
$$

证明可用共同随机数进行单点更新。给两套内部构型选取逐点有序的初值，每一步独立地从 $V$ 中均匀抽取一个格点 $x$，两条链共同更新该点，并共享一个与选点独立的均匀随机数 $U\in[0,1]$，各自按 $U\le p_x$ 更新为 $+1$，否则更新为 $-1$。下方构型的 $p_x$ 不大于上方构型的 $p_x$，所以更新保持逐点序。每个格点以概率 $1/|V|>0$ 被选中。有限参数保证被选中的自旋取正和取负的条件概率都严格为正。因此，对每条链，依次选取各格点并把自旋更新为目标值，就能以正概率从任意构型到达任意目标构型，故链不可约。一次更新也能以正概率保留当前自旋，因此每个构型都有正概率一步回到自身，故链非周期。各自的 Gibbs 分布由单点条件重抽保持不变。令更新步数趋于无穷，并取联合分布的收敛子列，就得到 Gibbs 分布的有序耦合。相同的论证也表明，固定耦合和边界而逐点增加外场时，测度按随机序增大。

这个比较不同于上一节的 GKS 自旋乘积单调性。随机序直接比较的是递增函数。边界单调性允许任意实外场和任意固定边界，不要求有效外场非负。

### 正负边界极限 `$\mu^{+}$`，`$\mu^{-}$`；DLR 夹逼

- 全负 $-$ 和全正 $+$ 边界条件对应的构型分别是最小与最大的构型。对任意固定边界 $\eta$ 和有限区域 $V\subset \Z^d$，都有

$$
\mu_V^-\preceq\mu_V^\eta\preceq\mu_V^+.
$$

比较不同有限区域时，将有限体积测度视为 $\Omega$ 上的测度，区域外的自旋固定为对应边界。

- 若 $V\subseteq W$，在 $\mu_W^+$ 下给定 $V^c$，区域 Markov 性质给出的 $V$ 内条件分布至多等于全正边界分布，已固定的外部构型也逐点不超过全正构型。对外部取平均，得到 $\mu_W^+\preceq\mu_V^+$。同理 $\mu_V^-\preceq\mu_W^-$。因此

$$
\mu_V^-\preceq\mu_W^-\preceq\mu_W^+\preceq\mu_V^+.
$$

沿任意递增穷尽 $V_n\uparrow\mathbb Z^d$，**正边界的递增局部函数期望单调下降**，**负边界的对应期望单调上升**。对有限 $A$，事件 $\{\pi_x=+1,\ \forall x\in A\}$ 的指示函数递增。这类事件的概率由容斥公式确定每个有限窗口内的全部构型概率，所以这些单调极限确定唯一的弱极限 $\mu^+$、$\mu^-$。极限与穷尽方式无关，因为每个有限区域最终都包含于任意给定的穷尽序列中。有限范围保证 Gibbs 核作用在连续局部函数上仍得到连续局部函数，因此有限体积的条件分布恒等式可以传到极限，得到 $\mu^+,\mu^-\in\mathcal G$。

- 对任意 $\mu\in\mathcal G$，DLR 条件给出

$$
\mu(f)=\int_\Omega (\gamma_V f)(\omega)\,\mu(d\omega),
\qquad
(\gamma_V f)(\omega)=\int_\Omega f(\sigma)\,\mu_V^\omega(d\sigma).
$$

若 $f$ 为支撑在 $V$ 内的递增局部函数，边界单调性使每个 $(\gamma_V f)(\omega)$ 都夹在 $\mu_V^-(f)$ 与 $\mu_V^+(f)$ 之间。对 $\omega$ 积分，再令 $V$ 穷尽全格，便得到

$$
\boxed{\quad \mu^-\preceq\mu\preceq\mu^+\qquad(\mu\in\mathcal G).\quad}
$$

所以 $\mu^-$、$\mu^+$ 分别是 $\mathcal G$ 的最小元和最大元。它们也是 $\mathcal G$ 的极端点。以 $\mu^+$ 为例，若它是两个 Gibbs 测度的非平凡凸组合，那么两者的递增局部函数期望都不超过 $\mu^+$。凸组合取到这一上界，意味着两者在每个递增局部函数上的期望都等于 $\mu^+$，于是两个测度都等于 $\mu^+$。对 $\mu^-$ 同理。

### 唯一性判据与边界记忆

- 对任意 $d\ge1$，铁磁边界条件 $J_{xy}\ge 0$，外场 $h_x\in\R$，夹逼关系和有序耦合给出：

$$
\begin{aligned}
\mathcal G\text{ 是单点集}
\quad &\Longleftrightarrow\quad \mu^+=\mu^-\\
&\Longleftrightarrow\quad
\mu^+(\pi_x)=\mu^-(\pi_x)\quad\text{对每个 }x\in\mathbb Z^d.
\end{aligned}
$$

第一个等价关系来自 $\mu^+,\mu^-\in\mathcal G$ 与 DLR 夹逼。第二个等价关系来自有序耦合中的分歧概率公式。若所有点的磁化差都为零，则每个点发生分歧的概率都为零，取可数并即可证明两个完整构型几乎必然相等（注意有自然的序关系 $\mu^{-}\preceq \mu^{+}$）。

- 在**均匀最近邻耦合和均匀外场**下（即 $J_{xy}$ 是常数，而 $h_x$ 也是常数），$\mu^+,\mu^-$ 都**平移不变**。平移有限区域及其边界，只会将原来的穷尽序列换成平移后的穷尽序列，因此极限不变。这时各点的磁化差都等于原点的磁化差，所以在均匀 Ising 模型里，为了判断 $\mu^+$ 与 $\mu^-$ 是否相等，只需检验 $\mu^+(\pi_0)$ 是否等于 $\mu^-(\pi_0)$ 即可。这就是讲义 Theorem 2.6 中（ii）与（iii）的等价性，对任意 $d\ge1$ 和同一个均匀实外场 $h$ 成立。耦合或外场随位置变化时，应使用上面的逐点判据。

- 还可以直接控制任意边界对一个固定有限窗口 $S\subseteq V$ 的影响。将全负边界、$\eta$、$\xi$、全正边界下的四条更新链用相同的更新位置与随机数耦合。两套中间构型始终逐点夹在极端构型之间，即使 $\eta$ 与 $\xi$ 本身不可比。取联合分布的极限后，窗口内两套中间构型在某点不同，只能发生在两个极端构型也不同的点。由耦合不等式和并集界，

$$
\sup_{\eta,\xi}\bigl\|\mu_V^\eta|_S-\mu_V^\xi|_S\bigr\|_{\rm TV}
\le \frac12\sum_{x\in S}
\bigl(\mu_V^+(\pi_x)-\mu_V^-(\pi_x)\bigr).
$$

这里 $\mu_V^\eta|_S$ 表示在 $S$ 上的边缘分布，$\|\rho-\lambda\|_{\rm TV}=\sup_D|\rho(D)-\lambda(D)|$。因此，若 $\mu^+=\mu^-$，则每个固定窗口都一致地忘记边界，允许边界条件随体积改变。反过来，若每个固定窗口上的边界差异都趋零，取正、负边界比较就得到 $\mu^+=\mu^-$。任意边界下的有限体积弱子列极限满足 DLR，所以 Gibbs 唯一时，所有这样的有限体积序列也收敛到同一个极限。

- 在**零场条件**下（不需要是均匀铁磁相互作用），全局自旋翻转交换 $\mu^+$ 与 $\mu^-$。若 $\mu^+$ 与 $\mu^-$ 不相同，则此时出现了铁磁态相对于顺磁态（$\mu^+ = \mu^-$）的对称性破缺。

- 在零场条件下，记 $m^*(\beta)=\mu^+(\pi_0)$，则 $\mu^-(\pi_0)=-m^*(\beta)$。若同时假设均匀铁磁相互作用，则此时无限体积 Gibbs 测度的唯一性（即 $\mathcal{G}$ 是单点集）等价于 $m^*(\beta)=0$。若 $m^*(\beta)>0$，两种正负极限给事件 $\{\pi_0=+1\}$ 的概率之差恰为 $m^*(\beta)$，这是原点保留边界记忆的一个定量表达。对 $d\ge2$ 的均匀零场最近邻模型，这发生在 $\beta>\beta_c(d,J)$ 时。对 $d=1$ 的均匀零场最近邻模型，每个有限 $\beta$ 下无限体积 Gibbs 测度均唯一。一般外场下，自旋翻转同时把 $h$ 变为 $-h$，因此适用的是同场正负磁化相等的判据。

## （c）均匀最近邻铁磁相互作用及均匀外场 Ising 模型

### 纯态
这里我们假定 $J_{xy}\equiv J\ge 0$ 是常数，而 $h_x\equiv h\in\R$ 也是常数。

- 在 $\Z^d$ 上的均匀最近邻铁磁 Ising 模型中，$d=1$ 时纯态只有一个， $d=2$ 时纯态至多两个，而 $d\ge3$ 时，零外场下充分低温就有无限多个纯态。

- 这里的纯态指无穷体积 Gibbs 测度集合 $\mathcal G_{\beta,J,h}$ 的极端点。也就是说，如果 $\mu$ 是纯态，且 $\mu=t\nu+(1-t)\lambda$，其中 $0<t<1$ 且 $\nu,\lambda\in\mathcal G_{\beta,J,h}$，那么必有 $\nu=\lambda=\mu$。

### 基本性质总结

记所有无穷体积 Gibbs 测度构成的集合为 $\mathcal G$，则：
1. $\mathcal G$ 非空、弱紧、凸集；
2. 全正全负边界条件对应的 $\mu^+,\mu^-\in\mathcal{G}$；
3. 对任意 $\mu\in\mathcal{G}$，有 $\mu^-\preceq \mu\preceq\mu^+$；
4. 特别的，$|\mathcal{G}|=1$ 等价于 $\mu^-=\mu^+$。


### 纯态的个数
以下都取有限逆温度 $\beta\in [0,\infty)$，且只考虑均匀铁磁相互作用 $J>0$、均匀外场 $h$：（注意 $\beta_c(d,J)=\beta_c(d,1)/J$）

| 维数 | 参数条件 | $\mathcal G_{\beta,J,h}$ 的性质 |
|---|---|---|
| $d\ge1$ | $h\ne0$，任意有限 $\beta$ | **单点**。当 $\beta>0$ 时 Lee–Yang 定理给出压强关于非零外场的解析性，由此得到唯一性。 |
| $d=1$ | $h=0$，任意有限 $\beta$ | **单点**。一维最近邻模型没有有限温度相变。 |
| $d\ge2$ | $h=0,\ \beta \leq \beta_c(d,J)$ | **单点**。正负边界给出相同极限，均匀最近邻模型在临界点的自发磁化为零。|
| $d=2$ | $h=0,\ \beta >\beta_c(2,J)$ | **恰好是一条线段** $\operatorname{conv}\{\mu^+,\mu^-\}$。Aizenman–Higuchi 定理给出完整分类。 |
| $d\ge3$ | $h=0,\ \beta >\beta_c(d,J)$ | **包含线段** $\operatorname{conv}\{\mu^+,\mu^-\}$。在充分低温时，还有线段之外的界面纯相，例如 Dobrushin 态。 |

| 条件 | 纯态的个数 |
|---|---|
| $d\ge1$，均匀外场 $h\ne0$ | **一个**，因为无限体积 Gibbs 测度唯一 |
| $d=1$，$h=0$ | **一个**，对每个有限 $\beta$ 都唯一 |
| $d\ge2$，$h=0$，$\beta\le\beta_c(d,J)$ | **一个**，包括临界点 |
| $d=2$，$h=0$，$\beta>\beta_c(2,J)$ | **恰好两个**，即 $\mu^+$ 和 $\mu^-$。Aizenman–Higuchi 定理说明其余 Gibbs 测度都是两者的混合 |
| $d\ge3$，$h=0$，$\beta$ 充分大 | **至少可数无限多个**，包括不同高度的 Dobrushin 界面纯态 |

## （d）均匀铁磁顺磁相变

- （高温）顺磁：paramagnetism
- （低温）铁磁：ferromagnetism
- 相变临界温度：居里点（居里温度）

### 定理 2.8：零外场下的铁磁顺磁相变

讲义第 6 页定理 2.8 考虑 $\mathbb Z^d$ 上的均匀最近邻铁磁 Ising 模型，其中 $d\ge2$，外场 $h=0$，逆温度 $0\le\beta<\infty$。沿用本文的记号，物理耦合为常数 $J>0$，Gibbs 权重为 $e^{-\beta H}$。讲义取单位耦合 $J=1$。若采用其他 $J>0$，分布只依赖于 $\beta J$，所以临界逆温度满足 $\beta_c(d,J)=\beta_c(d,1)/J$。

- **定理：** 对每个 $d\ge2$ 和 $J>0$，存在临界逆温度 $\beta_c(d,J)\in(0,\infty)$，使得

$$
\begin{aligned}
0\le\beta<\beta_c(d,J)
&\quad\Longrightarrow\quad
|\mathcal G_{\beta,J,0}|=1,\quad 即高温时系统为顺磁;\\
\beta>\beta_c(d,J)
&\quad\Longrightarrow\quad
|\mathcal G_{\beta,J,0}|>1,\quad 即低温时系统为铁磁.
\end{aligned}
$$

定理原文只比较临界点两侧。上一小节表中 $\beta=\beta_c(d,J)$ 时的唯一性使用了临界自发磁化消失这一额外结果。定理的低温结论断言**至少两个** Gibbs 测度。二维低温下整个 $\mathcal G_{\beta,J,0}$ 是正负纯态之间的线段，这一分类还需要 Aizenman–Higuchi 定理。

- **物理意义：** 取 $k_B=1$，则 $T=1/\beta$，高温对应小 $\beta$。当 $T>T_c=1/\beta_c(d,J)$ 时，零场无限体积 Gibbs 测度唯一，全局自旋翻转保持模型不变，所以唯一态的磁化为零，系统处在顺磁态。而当 $T<T_c$ 时，有

$$
m^*(\beta)=\mu^+_{\beta,J,0}(\pi_0)>0,
\qquad
\mu^-_{\beta,J,0}(\pi_0)=-m^*(\beta).
$$

正负边界被移到无穷远后，仍出现两个自发磁化相反的自旋平衡态。这是零场自发磁化和自旋翻转对称性破缺的表现。两个纯态的等权混合 $\frac{1}{2}(\mu^+ + \mu^-)$ 仍是无限体积 Gibbs 测度且磁化为零，因此判断某自旋系统是否存在有自发磁化的自旋平衡态，应看正边界极限的 $m^*(\beta)$ 是否 $>0$。

- **适用范围。** 一维最近邻均匀铁磁 Ising 模型在任意有限逆温度下均唯一，没有这里的有限温度相变。在每个 $d\ge1$ 的均匀最近邻铁磁模型中，均匀非零外场下的唯一性由 Lee–Yang 定理结合上一小节的唯一性判据得到。

### 一维不出现铁磁顺磁相变（无自发磁化）

- **定理：** 考虑 $d=1$，即 $\mathbb Z$ 上的均匀最近邻铁磁 Ising 模型。设物理耦合为常数 $0<J<\infty$、外场 $h=0$，Gibbs 权重为 $e^{-\beta H}$。则对每个有限逆温度 $0\le\beta<\infty$，自发磁化
$m^*(\beta)=\mu^+_{\beta,J,0}(\pi_0)$ 等于零，并且无穷体积 Gibbs 测度唯一。因此一维均匀最近邻模型在正温度下没有零外场铁磁顺磁相变。

> 证明：
> 1. 取 $V_n=[-n,n]\cap\mathbb Z$，记 $L=n+1$，在两端的外部格点 $-L,L$ 固定 $\sigma_{-L}=\sigma_L=+1$。零场下，与内部自旋有关的能量为
> $$
> H^+_{V_n}(\sigma)=-J\sum_{i=-L}^{L-1}\sigma_i\sigma_{i+1}.
> $$
> 2. 对 $s,s'\in\{-1,+1\}$，定义转移矩阵
> $$
> T_{ss'}=e^{\beta Jss'},\qquad
> P_{ss'}=\frac{T_{ss'}}{2\cosh(\beta J)}
> =\frac{1+ss'\,t}{2},\qquad t=\tanh(\beta J)\in[0,1).
> $$
> $P$ 是随机矩阵，因为每一行的和为 $1$。把一条自旋序列沿链的各边权重相乘，就得到它的 Gibbs 权重。用 $P$ 代替 $T$ 只会让每条序列乘上同一个因子 $(2\cosh(\beta J))^{-2L}$。因此，有限体积正边界分布等于从 $-L$ 处的正自旋出发，按 $P$ 演化并条件化于 $L$ 处仍为正自旋得到的链分布。
>
> 3. 矩阵 $P$ 的两个特征值为 $1$ 和 $t$，对应常数方向和正负反对称方向，所以
> $$
> (P^k)_{ss'}=\frac{1+ss'\,t^k}{2}\qquad(k\ge1).
> $$
> 给定原点的自旋为 $s$，原点到左右端点各有 $L$ 条边。分别对左右两段的中间自旋求和，再除以两端均为正的归一化因子，得到
> $$
> \mu^+_{\beta,J,0;V_n}(\pi_0=s)
> =\frac{(P^L)_{+,s}(P^L)_{s,+}}{(P^{2L})_{+,+}}
> =\frac{(1+s\,t^L)^2}{2(1+t^{2L})}.
> $$
> 正、负自旋的概率相减，便有
> $$
> \langle\pi_0\rangle^+_{\beta,J,0;V_n}
> =\frac{2t^L}{1+t^{2L}}\xrightarrow[n\to\infty]{}0.
> $$
> 这里先固定有限 $\beta$，再令 $n\to\infty$。由于 $t<1$，正端点造成的原点磁化至多为 $2t^{n+1}$。根据正边界极限的定义，$m^*(\beta)=0$。全局自旋翻转给出 $\mu^-_{\beta,J,0}(\pi_0)=-m^*(\beta)=0$。由前面证明的零场唯一性判据，$\mu^+_{\beta,J,0}=\mu^-_{\beta,J,0}$，因此 $\mathcal G_{\beta,J,0}$ 只有一个元素。
>
> 当 $\beta\to\infty$ 时，$t\uparrow1$。若先固定盒子再取这个零温极限，上式的正边界磁化趋于 $1$。两种取极限顺序给出不同结果。

### 二维的轮廓权重表示（Contour representation of the Gibbs weight）

对应讲义第 7 页式（2.38）。

- 取 $d=2$、零外场、均匀铁磁相互作用 $J>0$。
- 取有限方盒 $V=[-L,L]^2\cap\mathbb Z^2$，盒子外的自旋一律固定为 $+1$。记 $E_V^b$ 为至少有一个端点在 $V$ 中的无序最近邻边集，每条边只计一次。对一个具体构型 $\sigma$，若原格边 $\{x,y\}$ 满足 $\sigma_x\ne\sigma_y$，便在对偶格 $\mathbb Z^2+(\tfrac12,\tfrac12)$ 上画出横穿该边的对偶边。记所得缺陷对偶边集为 $D(\sigma)$。

- 沿任何一个原格单位方格绕行一圈，自旋翻转的次数必为偶数，因此 $D(\sigma)$ 在每个对偶顶点的度数都是偶数。盒外全正保证 $D(\sigma)$ 有限，于是其边可分解为若干条边不重叠的简单闭回路。若四条边在一个顶点汇合，可约定一个确定的分解规则。记回路族为 $\Sigma(\sigma)$，每条回路 $\gamma$ 的长度 $|\gamma|$ 是其对偶边数。从盒外的正自旋出发，沿原格路径每跨过一条缺陷边就翻转一次，可由 $D(\sigma)$ 唯一恢复自旋构型。

令 $M=|E_V^b|$。原构型每条一致边的能量为 $-J$，每条不一致边的能量为 $+J$，故

$$
H_V^+(\sigma)=-JM+2J|D(\sigma)|,
\qquad
|D(\sigma)|=\sum_{\gamma\in\Sigma(\sigma)}|\gamma|.
$$

令 $\mathcal D_V$ 为所有可由允许构型实现的缺陷边集，$D$ 表示在 Gibbs 分布下得到的随机缺陷边集。由上式和编码的唯一性，

$$
\mathbb P(D=D_0)=
\frac{e^{-2\beta J|D_0|}}
{\displaystyle\sum_{D'\in\mathcal D_V}e^{-2\beta J|D'|}}
\qquad(D_0\in\mathcal D_V).
$$

因此，按确定的规则编码后，相容轮廓族的联合 Gibbs 权重正比于 $e^{-2\beta J\sum_{\gamma\in\Sigma}|\gamma|}$。轮廓必须组成可由自旋构型实现的边集，这一相容性约束会使不同轮廓相互依赖。正边界的跨界边也应计入能量。讲义式（2.38）的中间式应采用上述完整边集。

### 指定轮廓的 Peierls 上界（Peierls bound for a prescribed contour）

对应讲义第 7 页式（2.39）。

- 保持上述 $d=2$、零场、有限方盒、全正边界和均匀耦合 $J>0$ 的条件。固定一条简单闭合对偶回路 $\gamma$，设 $E_\gamma$ 是它的边集。只要 $0\le\beta<\infty$，就有

$$
\mathbb P(E_\gamma\subseteq D)\le e^{-2\beta J|\gamma|}.
$$

因此，指定闭回路 $\gamma$ 被选入轮廓分解的概率也至多为 $e^{-2\beta J|\gamma|}$。该事件要求回路的所有边都是缺陷边。

- **推导：** 若 $E_\gamma\subseteq D(\sigma)$，由于考虑的是全正边界条件，则 $\gamma$ 内部没有盒外格点。翻转 $\gamma$ 内部的所有原格点自旋，这个翻转保持正边界条件，翻转后，回路跨过的 $|\gamma|$ 条不一致边全部变为一致，其他边的两端同时翻转或同时保持原状。于是

$$
H_V^+(\sigma)-H_V^+(F_\gamma\sigma)=2J|\gamma|,
$$

其中 $F_\gamma$ 是内部翻转。对固定 $\gamma$，再翻一次便恢复原构型，所以 $F_\gamma$ 是单射。将事件内每个构型的 Gibbs 权重写成翻转后权重乘以 $e^{-2\beta J|\gamma|}$，再用总配分函数控制所有像构型的权重和，就得到上界。这一证明直接使用缺陷边集，因此不依赖删除轮廓后是否改变其他回路的配对。

### 均匀自旋平衡态低温不唯一、高温唯一与共同临界点

1. **低温不唯一：** 在二维正边界的有限方盒中，若 $\pi_0=-1$，沿原格路径从盒外走到原点时，必然穿过奇数条缺陷边，所以至少有一条闭回路围住原点。设 $N_\ell$ 是长度为 $\ell$ 且围住原点的简单对偶回路数。这样的回路必须与原点出发的水平正射线相交，而且交点离原点至多为 $\ell$ 的量级。选定一条相交边后，沿回路继续走，每一步至多有三个非回退方向。由此可取与盒子大小无关的粗界 $N_\ell\le C\ell\,3^\ell$。将指定轮廓的上界对所有可能回路求和，得到

$$
\mu^+_{\beta,J,0;V}(\pi_0=-1)
\le\sum_{\ell\ge4}N_\ell e^{-2\beta J\ell}
\le C\sum_{\ell\ge4}\ell(3e^{-2\beta J})^\ell.
$$

讲义式（2.40）–（2.41）从指定轮廓过渡到长度求和时，需要计入每个长度的轮廓数。上式给出与体积无关的估计，右侧在 $\beta J\to\infty$ 时趋于零。取无穷体积极限并用 $m^*(\beta)=1-2\mu^+_{\beta,J,0}(\pi_0=-1)$，得到二维充分低温（$\beta\rightarrow\infty$）时 $m^*(\beta)\rightarrow1>0$，所以 $\mu^+\ne\mu^-$。

下面考虑高维情形：对每个 $d>2$，在正边界盒子中先保留穿过原点的坐标二维平面内的耦合，包括平面内的跨界边，把其余边的耦合设为零。此时原点所在分系统是二维正边界模型。恢复其余非负耦合时，GKS 参数单调性保证原点磁化不会下降。取体积极限得到 $m_d^*(\beta)\ge m_2^*(\beta)$，所以充分低温的不唯一性推广到每个 $d\ge2$。

2. **高温唯一：** 对任意 $d\ge1$，改变一个邻居的自旋，某个格点取正的条件概率变化至多为 $\tanh(\beta J)$。这可由单点条件概率
$p_x(\omega)=(1+\tanh(\beta J\sum_{y\sim x}\omega_y))/2$
得到。若用共同随机数更新两套边界下的自旋，更新后的单点分歧概率就是两个条件概率之差的绝对值。对不同邻居逐个翻转可将该差值控制为 $\tanh(\beta J)$ 乘以分歧邻居数。在有限盒子中取联合更新链的不变分布，所得单点分歧概率 $u(x)$ 满足

$$
u(x)\le\tanh(\beta J)\sum_{y\sim x}u(y).
$$

边界上的分歧概率至多为 $1$。若 $\alpha=2d\tanh(\beta J)<1$，逐层迭代得到 $u(x)\le\alpha^{\operatorname{dist}(x,V^c)}$。因此任意固定有限窗口内的边界影响随盒子扩大而消失，Gibbs 测度唯一。$\alpha<1$ 是一个充分条件，用来保证确实存在一段正长度的高温唯一性区间。

   > **注：与讲义及作业练习中 $\sum_{i=1}^{2d} k_i<1$ 的关系**
   >
   > - 这里和讲义式（2.56）–（2.62）使用的是同一个 Dobrushin 收缩判据。记 $k_i$ 为仅翻转第 $i$ 个最近邻时，中心自旋取 $+1$ 的条件概率的最大变化。逐个比较不同的邻居，得到
   >
   > $$
   > u(x)\le \sum_{i=1}^{2d}k_i\,u(x+e_i)
   > \le \tanh(\beta J)\sum_{i=1}^{2d}u(x+e_i),
   > $$
   >
   > 其中 $e_i$ 枚举最近邻方向，$u(x)$ 是两套自旋在 $x$ 处分歧的概率。第二个不等号用了统一上界 $k_i\le\tanh(\beta J)$（见下面的推导），所以正文的 $\alpha=2d\tanh(\beta J)$ 是精确收缩系数 $\sum_i k_i$ 的上界。直接使用精确系数时，只要 $\sum_i k_i<1$，就能用同样的逐层迭代证明边界影响衰减。
   >
   > - 此次我们来具体证明一下统一上界估计 “$k_i\le\tanh(\beta J)$”：令 $t=\beta J\ge0$，记 $a=\beta J\sum_{j\ne i}\omega_{x+e_j}$ 为其余邻居对中心点贡献的无量纲场。把第 $i$ 个邻居从 $-1$ 翻成 $+1$，中心点取正的条件概率从 $(1+\tanh(a-t))/2$ 变为 $(1+\tanh(a+t))/2$，增量为
   >
   > $$
   > \frac{\tanh(a+t)-\tanh(a-t)}{2}
   > =\frac{\sinh(2t)}{\cosh(2a)+\cosh(2t)}
   > \le\frac{\sinh(2t)}{1+\cosh(2t)}
   > =\tanh t.
   > $$
   >
   > 不等式来自 $\cosh(2a)\ge1$。反向翻转时概率差的绝对值相同，对所有邻居构型取最大值便得到 $k_i\le\tanh(\beta J)$。当 $t>0$ 时，只有 $a=0$ 才能取等号。
   >
   > - 在作业练习的二维零场模型中，固定另外三个邻居，其自旋和 $s$ 只能取 $-3,-1,1,3$。将第 $i$ 个邻居从 $-1$ 翻到 $+1$，中心自旋取正的条件概率增加
   >
   > $$
   > \frac{\tanh(\beta J(s+1))-\tanh(\beta J(s-1))}{2}.
   > $$
   >
   > 由对称性只需比较 $s=1,3$。令 $t=\tanh(2\beta J)$，两种增量分别为 $t/2$ 和 $t(1-t^2)/(2(1+t^2))$，所以精确值为 $k_i=\tfrac12\tanh(2\beta J)$。上界 $\tanh(\beta J)$ 对应其余邻居的总和为零时的变化，而三个自旋的和只能是奇数。
   >
   > | 二维零场、单位耦合 $J=1$ | 保证无边界记忆的逆温度区间 |
   > |---|---|
   > | 统一上界 $4\tanh\beta<1$ | $0\le\beta<\operatorname{arctanh}(1/4)\approx0.255413$ |
   > | 精确系数 $\sum_i k_i=2\tanh(2\beta)<1$ | $0\le\beta<\tfrac14\log 3\approx0.274653$ |
   >
   > 因此，从第一个端点（含）到第二个端点（不含），精确系数仍能证明唯一性。两个端点都是各自充分条件给出的真实临界逆温度下界。精确系数达到或超过 $1$ 后，这个收缩判据对是否存在边界记忆不作判断。

3. **共同临界点：** 固定 $J>0$、$h=0$ 和 $d\ge2$，GKS 第 3 条保证正边界磁化 $m^*(\beta)$ 随 $\beta$ 单调不减。增加 $\beta$ 时，内部边和正边界产生的有效外场在 Gibbs 指数中的系数都非减，有限体积的单调性传到体积极限。由高温唯一性、低温正磁化和 Theorem 2.6 的零场判据，可取

$$
\beta_c(d,J)=\inf\{\beta\ge0:m^*(\beta)>0\}\in(0,\infty).
$$

由单调性，$\beta<\beta_c(d,J)$ 时 $m^*(\beta)=0$，$\beta>\beta_c(d,J)$ 时 $m^*(\beta)>0$。再用零场唯一性判据，就得到定理 2.8 的两项结论。

# 5. 界面

## （a）Dobrushin 边界条件、对偶界面与零温构型

考虑 $\mathbb Z^d$ 上的均匀最近邻铁磁 Ising 模型，取 $d\ge2$、物理耦合为常数 $J>0$、零外场 $h=0$。在讨论正负两相之间的界面时，先取 $\beta>\beta_c(d,J)$（低温铁磁），再考察盒子扩大的极限。

- 写格点为 $x=(u,z)$，其中 $u\in\mathbb Z^{d-1}$，$z=x_d$。对有限柱形盒子 $V=B\times[-L,L-1]$（区间只取整数点），记 $V^c=\mathbb Z^d\setminus V$。在盒外固定边界构型 $\eta^\pm\in\{-1,+1\}^{V^c}$，其取值为

$$
\eta^{\pm}_{(u,z)}=
\begin{cases}
+1,&z\ge0,\\
-1,&z\le-1.
\end{cases}
$$

这叫 **Dobrushin 边界条件**。记对应的 Gibbs 测度为 $\mu_{\beta,J,0;V}^{\pm}$，权重为 $e^{-\beta H_V^{\pm}}$。上、下两块边界分别偏好正相和负相，侧面上的自旋符号在高度 $-\tfrac12$ 处切换。关于这个高度的反射 $(u,z)\mapsto(u,-1-z)$ 加全局自旋翻转，保持该盒子及其 Gibbs 分布。

- **怎样从构型画出界面？** 对具体构型 $\sigma$，每当最近邻边 $\{x,y\}$ 满足 $\sigma_x\ne\sigma_y$，就在它的中点画一块与该边垂直的单位对偶面片。$d=2$ 时面片是一条对偶边，$d=3$ 时是一个正方形，$d\ge4$ 时是一个 $(d-1)$ 维单位面片。边界强迫的宏观分隔与热涨落产生的闭合气泡都由这类面片组成。二维可以在四价对偶顶点约定局部配对，得到一条连接左右边界分隔点的开放轮廓 $\Gamma$ 和若干闭合轮廓。三维及以上则用与边界分隔线或分隔面相接的宏观对偶曲面描述界面。曲面可以有悬垂，同一列可能穿过它多次。

- **为什么平面是零温基态参考构型？** 记 $E_V^b$ 为至少有一个端点在 $V$ 内的无序最近邻边集，每条边计一次。记 $N_{\mathrm{dis}}(\sigma)$ 为其中不一致的边数，则

$$
H_V^\pm(\sigma)=-J|E_V^b|+2J N_{\mathrm{dis}}(\sigma).
$$

对底面上的每个 $u\in B$，沿竖直列从盒外的负端走到正端，至少经过一次符号改变。因此 $N_{\mathrm{dis}}\ge |B|$。把整个构型取为 $\eta^\pm$ 时，每列只在 $z=-1$ 和 $z=0$ 之间换号，所有横向边的两端自旋一致，故恰好达到该下界。零温界面于是可以取为平面 $z=-\tfrac12$。每增加一块对偶缺陷面片，能量增加 $2J$。

## （b）高度模型中的台阶与侧壁能量

先限制到每列只换号一次的构型。令 $H(u)$ 为第一个正自旋的高度，即该列在 $z\ge H(u)$ 时为正，在 $z<H(u)$ 时为负。对偶界面在该列的参考高度为 $H(u)-\tfrac12$，盒外底面取 $H(u)=0$。在允许的盒子高度范围内，每一列仍只贡献一条竖直不一致边。相邻列 $u,v$ 在两者换号高度之间恰有 $|H(u)-H(v)|$ 个格点层自旋相反。因此相对平面构型的额外能量为

$$
\Delta E(H)=2J\sum_{\langle u,v\rangle}|H(u)-H(v)|,
$$

其中求和包含底面上的跨界边。这个能量公式在单次换号的构型类中是精确的。把平面上一个有限区域 $A$ 整块抬高 $k$ 层，即取 $H=k\mathbf1_A$，则

$$
\Delta E=2J|k|\,|\partial_{\rm e}A|,
$$

这里 $\partial_{\rm e}A$ 是底面上跨过 $A$ 边界的边集。抬高一层时，各维数的能量变化如下。

| 空间维数 | 抬高的底面区域 | 额外能量 |
|---|---|---|
| $d=2$ | 含 $R$ 列的一段区间 | $4J$，仅由两端的两个台阶贡献 |
| $d=3$ | 边长为 $R$ 的方块 | $8JR$，由四周侧壁贡献 |
| $d\ge4$ | 边长为 $R$ 的 $(d-1)$ 维立方块 | $4J(d-1)R^{d-2}$ |

在二维，同样两个台阶可以隔得很远而保持相同能量。在三维及以上，抬高一大片区域需要沿周界形成越来越大的侧壁。这一能量差异解释了为什么两种情形要用不同的涨落图像。

## （c）二维界面为什么会游走

### 随机游走桥的推导

在 $d=2$ 的高度玩具模型中，把左右两端钉在同一高度，记 $H_0=H_N=0$，其中 $N$ 是横向步数。相邻列间的高度增量为 $\Delta_i=H_i-H_{i-1}$。在忽略盒子顶底对高度的限制后，路径权重为

$$
e^{-2\beta J\sum_{i=1}^N|\Delta_i|},
\qquad \sum_{i=1}^N\Delta_i=0.
$$

取 $q=e^{-2\beta J}\in(0,1)$。若先独立抽取增量，令

$$
\mathbb P(\Delta_i=k)=\frac{1-q}{1+q}\,q^{|k|},
\qquad k\in\mathbb Z,
$$

再条件化总增量为零，所得路径恰好具有上面的高度模型权重。这就是从 $0$ 到 $0$ 的**随机游走桥**。独立性说的是条件化之前。给定总和为零后，向上走的步子必须由其余步子的向下位移补偿。

由对称性和几何级数求和，未条件化的增量均值为零，方差为 $v=2q/(1-q)^2>0$。桥的不变性原理给出经线性插值后的缩放极限

$$
\left(\frac{H_{\lfloor Nt\rfloor}}{\sqrt N}\right)_{0\le t\le1}
\Longrightarrow
\left(\sqrt v\,b(t)\right)_{0\le t\le1},
$$

其中 $b(t)$ 是标准布朗桥，可以写成 $b(t)=W(t)-tW(1)$，$W$ 为标准布朗运动。因此 $\operatorname{Var}(b(t))=t(1-t)$，中点的缩放极限是方差为 $v/4$ 的正态分布。即使两端高度固定，中间的典型偏移仍随 $\sqrt N$ 增长。

还可以用每步只取 $\pm1$ 的简单桥检查这一尺度。设 $N$ 为偶数，条件化后各步可交换，而且总和恒为零。因此每步方差为 $1$，任意两步的协方差由 $0=\operatorname{Var}(\sum_i\Delta_i)$ 算出是 $-1/(N-1)$。于是

$$
\operatorname{Var}(H_k\mid H_N=0)
=k-\frac{k(k-1)}{N-1}
=\frac{k(N-k)}{N-1}.
$$

取 $k=N/2$ 得到中点标准差 $N/(2\sqrt{N-1})\sim\sqrt N/2$，和布朗桥在中点的方差相符。这个显式方差公式针对简单桥，前面的 Gibbs 高度模型对应几何尾增量。

### 中点高度与整条界面碰到窗口

讲义第 2.1 节（xi）讨论的是二维零场模型。固定有限逆温度 $\beta>\beta_c(2,J)$，例如取整数盒子 $V_L=[-L,L]\times[-L,L-1]\cap\mathbb Z^2$，使横向长度 $N=2L+1$ 和竖向高度 $2L$ 同阶。水平 Dobrushin 边界将宏观开放轮廓 $\Gamma_N$ 的两端钉在左右侧边界的换号处，参考高度均为 $-\tfrac12$。对大小和位置都固定的有限窗口 $K$，有 $\mathbb P(\Gamma_N\cap K\ne\varnothing)\to0$，其中 $N\to\infty$。

在高度图的玩具模型中，可以直接看出为什么需要整条路径的涨落。若 $K$ 覆盖中央列 $k_0=\lfloor N/2\rfloor$ 附近固定的横向范围 $R$ 和高度范围 $[-M,M]$，相交意味着

$$
\frac{|H_{k_0}|}{\sqrt N}
\le \frac{M}{\sqrt N}
+\sup_{|k-k_0|\le R+1}
\frac{|H_k-H_{k_0}|}{\sqrt N}.
$$

这里可用线性插值处理相邻列之间的线段，因而把横向范围放宽一列。布朗桥极限是连续过程，宽度为 $O(1/N)$ 的缩放横向区间上的高度振荡依概率趋零。因此相交要求缩放后的中点高度趋近于零。布朗桥中点分布在零处没有原子，故相交概率趋零。单点事件 $\{|H_{k_0}|\le M\}$ 只比较中点，推到整条路径与窗口相交时需要上式中的局部振荡控制。

对上述二维 Ising 开放轮廓，把水平方向按 $N$ 缩放，并把相对参考高度 $-\tfrac12$ 的竖直位移按 $\sqrt N$ 缩放，可得到乘以温度相关常数的布朗桥极限。严格结论来自对整条开放轮廓的分析，还要控制回折和偏离有效高度轨迹的部分。实际的涨落系数由模型的界面张力决定，玩具模型的 $v$ 只用于上面的推导。

### 体积极限里的正负相

对关于 $z=-\tfrac12$ 对称的二维方盒，任意弱子列极限都满足零场 DLR 条件。Aizenman–Higuchi 定理指出，当 $\beta>\beta_c(2,J)$ 时，每个二维 Gibbs 态都形如 $\lambda\mu^++(1-\lambda)\mu^-$。反射加自旋翻转交换这两个态，同时保持有限盒子分布，因此子列极限必须取 $\lambda=1/2$。由紧致性，整个序列都收敛到

$$
\mu_{\beta,J,0;V}^{\pm}\Longrightarrow\tfrac12\mu^++\tfrac12\mu^-.
$$

这是对称混合边界的局部极限。在二维有序区，正边界和负边界依然会选出不同的纯相。混合边界迫使有限盒子里出现界面，而开放轮廓游走到远处以后，固定窗口看到的是正相或负相。对称性使两种选择等权。

## （d）三维及以上的低温界面刚性

对 $d\ge3$ 的零场最近邻铁磁模型，当 $\beta J$ 充分大时，水平 Dobrushin 边界可以维持局部化界面。三维的界面是一张带有小台阶、凸起和凹陷的随机曲面。高维中对应的是 $(d-1)$ 维曲面。在固定横向位置观察时，界面偏离参考平面的涨落保持在有限尺度上。盒子继续扩大，局部仍能分辨上下两相。

**Peierls 型估计。** 低温证明把偏离平面的部分组织成侧壁。在适当的侧壁编码中，用 $a$ 表示侧壁的额外面积。移去指定侧壁的能量收益与 $Ja$ 成正比，能影响指定位置、额外面积为 $a$ 的侧壁数可用指数级数控制。因此相关概率上界具有下列形式，其中常数与维数有关，

$$
\sum_{a\ge1} C_d^a e^{-c_d\beta J a},\qquad c_d>0.
$$

当 $\beta J$ 充分大时，能量代价压过侧壁数的增长。这是获得对盒子大小一致的局部估计的原因。严格证明还要定义侧壁并控制移去侧壁后产生的构型。

**怎样读讲义定理 2.9 和式（2.63）？** 低温极限应读作 $\beta\to+\infty$。盒子尺寸和空间维数分别用 $L$ 和 $d$ 表示。在本节坐标下，位于 $u$ 处的参考面片是

$$
p_u=\bigl(u+[-\tfrac12,\tfrac12]^{d-1}\bigr)\times\{-\tfrac12\}.
$$

定理表达的是局部刚性。在 $d\ge3$ 且 $\beta J$ 充分大时，指定参考面片属于宏观界面的概率至少为 $1-c(\beta J)$，其中误差界对盒子大小一致，且 $c(\beta J)\to0$ 当 $\beta J\to\infty$。这是固定位置的估计。每个位置都可能出现的少量缺陷可以遍布很大的界面。

刚性使混合边界在无限体积极限中选出 **Dobrushin Gibbs 态**。其局部磁化 $\mu^{\pm}(\pi_{(u,z)})$ 形成一个竖直剖面，高处接近 $+m^*(\beta)$，低处接近 $-m^*(\beta)$。正负均匀纯相的任意混合都有常数磁化剖面，含界面的 Gibbs 态则沿竖直方向不平移不变。竖直平移参考平面可得到不同高度的界面态。体相共存的条件是 $\beta>\beta_c(d,J)$，这里的刚性论证要求充分低温。三维界面可能随升温发生的粗糙化是额外的几何问题。

### 定理 2.10 的磁化比较

讲义式（2.64）在零场的均匀最近邻模型中比较两个有限盒子。记 $V_L(k)=[-L,L]^k\cap\mathbb Z^k$。在 $d$ 维盒子取上述混合边界，在 $d-1$ 维盒子取全正边界，对底面格点 $u$ 有

$$
\langle\pi_{(u,0)}\rangle_{\beta,J,0;V_L(d)}^{\pm}
\ge \langle\pi_u\rangle_{\beta,J,0;V_L(d-1)}^{+}.
$$

证明思路是在关于 $z=0$ 对称的 $d$ 维盒子里，把高度 $z$ 和 $-z$ 的自旋配对，同时取一份独立的 $d-1$ 维正边界构型，与零层自旋配对。对每一对自旋 $s,t$ 使用和差变量 $(a,b)=((s+t)/2,(s-t)/2)$。这样，左、右自旋之差成为零层的 $2b$。将两个模型的 Gibbs 指数相加后，反射配对使耦合项可以写成和差变量中系数非负的项。再像 GKS 证明那样展开指数并对每对变量求和，奇次幂项抵消，剩余项非负，因而得到磁化下界。

对 $d=3$，右端的体积极限是二维的 $m_2^*(\beta)$。所以只要 $\beta>\beta_c(2,J)$，任何这样的弱子列极限在正侧第一层的磁化就至少为 $m_2^*(\beta)>0$。反射 $z\mapsto-1-z$ 并翻转自旋给出相应的负侧比较，同时把盒子映到反射后的盒子。若使用本节开头关于 $z=-\tfrac12$ 对称的盒子，可先从 $[-L,L]$ 盒子去掉最上方一层，相当于把该层固定为正自旋。边界单调性保证零层的磁化下界仍成立，再用反射和变号比较同一盒子的两个相邻层。这个结论直接控制的是单点磁化。定理 2.9 还控制局部宏观界面所在的位置。

# 6. 补充内容

## （a）术语翻译

| 中文 | English |
|---|---|
| 伊辛模型 | Ising model |
| 格点 | lattice site |
| 自旋构型 | spin configuration |
| 构型空间 | configuration space |
| 铁磁相互作用 | ferromagnetic interaction |
| 最近邻耦合 | nearest-neighbor coupling |
| 外磁场 | external magnetic field |
| 逆温度 | inverse temperature |
| 哈密顿量 | Hamiltonian |
| 配分函数 | partition function |
| 有限体积 Gibbs 测度 | finite-volume Gibbs measure |
| 无限体积 Gibbs 测度 | infinite-volume Gibbs measure |
| 热力学极限 | thermodynamic limit |
| 局部函数 | local function |
| 全正边界条件 | all-plus boundary condition |
| 全负边界条件 | all-minus boundary condition |
| 自由边界条件 | free boundary condition |
| 区域 Markov 性质 | domain Markov property |
| DLR 条件 | Dobrushin–Lanford–Ruelle (DLR) equations |
| DLR 夹逼 | stochastic bounds by the plus and minus Gibbs measures, obtained from the DLR equations |
| 随机序 | stochastic order |
| 有序耦合 | monotone coupling |
| 磁化 | magnetization |
| 局部磁化 | local magnetization |
| 自发磁化 | spontaneous magnetization |
| 自旋翻转对称性 | spin-flip symmetry |
| 自发对称性破缺 | spontaneous symmetry breaking |
| 临界逆温度 | critical inverse temperature |
| 相变 | phase transition |
| 纯相 | pure phase |
| 边界记忆 | memory of the boundary condition |
| GKS 不等式 | Griffiths–Kelly–Sherman (GKS) inequalities |
| 对偶格 | dual lattice |
| 轮廓 | contour |
| Peierls 估计 | Peierls bound |
| Dobrushin 边界条件 | Dobrushin boundary condition |
| 界面 | interface |
| 界面刚性 | interface rigidity |
| 随机游走桥 | random walk bridge |
| 分歧概率 | disagreement probability |

>（例）英文作答考试时，可以这样表述 **DLR 夹逼**：
> By the DLR equations and monotonicity in the boundary condition, every infinite-volume Gibbs measure is stochastically bounded below by the minus Gibbs measure and above by the plus Gibbs measure. In symbols, $\mu^-\preceq\mu\preceq\mu^+$ for every $\mu\in\mathcal G$.

> （例）在 Ising 模型的耦合证明里，「分歧概率」可以写成 **disagreement probability**。英文答题时，这样定义很自然：
> Let $u(x)=\mathbb P(X_x\ne Y_x)$ be the probability that the two coupled spins disagree at site $x$.
> 后文简写为 **the disagreement probability at site $x$** 即可。

## （b）一些其他的自旋模型简介

- ground state configuration
- memory of boundary conditions
- phase transition
- broken of symmetry & symmetry group; discrete symmetry & continuous symmetry
- rigidity
- ......

### SOS 模型

### XY 模型与 BKT 相变

### XYZ 模型（Heisenberg 模型）

### Potts 模型

### 反射正性（RP，reflection positivity）

### 带周期性边界条件的 Ising 模型
（Ising model on $\mathbb{T}^n$）

# 7. 期末考试题目

## 整体设定

- 本次考试中，我们考虑有限简单无向图 $G=(V,E)$ 上的 Ising 模型（格点自旋为 $1$ 或 $-1$），取自由边界条件，铁磁相互作用 $J\equiv 1$，无量纲外磁场 $h_x\in\R$（$\forall x\in V$），逆温度 $\beta\ge 0$。

- 有限图 $G$ 上的 Gibbs 分布记为
$$
\mu_{G,\beta,h}(\sigma)=\frac{\exp\bigg({\beta\sum_{\{x,y\}\in E}}\sigma_x\sigma_y+\sum_{x\in V}h_x\sigma_x\bigg)}{Z_{G,\beta,h}},\quad\forall\ \sigma\in \Omega_V=\{-1,1\}^{V},
$$
其中 $Z_{G,\beta,h}$ 是配分函数。关于该 Gibbs 分布 $\mu_{G,\beta,h}$ 的期望用 $\mathbb{E}$ 或 $\langle\cdot\rangle$ 表示。

## Problem 1
1. 取定 $z\in V$，计算：
  $$
  \mathbb{E}[\sigma_z\mid(\sigma_y)_{y\neq z}].
  $$

2. 取定 $z\in V$，固定 $\beta\ge 0$ 和所有 $h_x\in\R$（$x\neq z$），计算：
  $$
  \lim_{h_z\rightarrow\infty}\langle \sigma_z\rangle_{G,\beta,h}.
  $$

> 解答：
> 
> **（1）条件期望计算：** 固定 $z$ 以外的自旋为 $a=(a_y)_{y\in V\setminus\{z\}}$。
> 
> 记 $N(z)=\{y\in V:\{z,y\}\in E\}$ 为 $z$ 的相邻顶点集合，并令 
> $$
> K_z(a)=h_z+\beta\sum_{y\in N(z)}a_y.
> $$
> 当 $\sigma_z=s\in\{-1,+1\}$ 时，Gibbs 指数中与 $s$ 有关的项之和是 $sK_z(a)$。每条与 $z$ 相接的边贡献 $\beta s a_y$，$z$ 处的外场贡献 $h_zs$。其余项在归一化条件概率时作为公因子约去，因此
>
> $$
> \mathbb P(\sigma_z=s\mid(\sigma_y)_{y\ne z}=a)
> =\frac{e^{sK_z(a)}}{e^{K_z(a)}+e^{-K_z(a)}}.
> $$
>
> 每个构型的 Gibbs 权重都为正，所以对每个 $a$，条件事件都有正概率。用取 $+1$ 的条件概率减去取 $-1$ 的条件概率，得到
>
> $$
> \boxed{\mathbb E[\sigma_z\mid(\sigma_y)_{y\ne z}]
> =\tanh\!\left(h_z+\beta\sum_{y\in N(z)}\sigma_y\right).}
> $$
>
> **（2）当 $h_z\to+\infty$ 时的极限：** 记 $d_z=|N(z)|$。
> 
> 任意构型下，$z$ 的相邻顶点的自旋之和都至少为 $-d_z$。由于 $\beta\ge0$，且 $\tanh$ 单调递增，由第（1）问得到
>
> $$
> \tanh(h_z-\beta d_z)
> \le \mathbb E[\sigma_z\mid(\sigma_y)_{y\ne z}]
> \le 1.
> $$
>
> 对上式取期望，再用全期望公式，得到
>
> $$
> \tanh(h_z-\beta d_z)\le \langle\sigma_z\rangle_{G,\beta,h}\le1.
> $$
>
> 这个下界对其余自旋的每一种取值都成立，即使它们的分布随 $h_z$ 改变。固定 $G$、$\beta$ 和其余外场，令 $h_z\to+\infty$，下界趋于 $1$。由夹逼定理可得
>
> $$
> \boxed{\lim_{h_z\to+\infty}\langle\sigma_z\rangle_{G,\beta,h}=1.}
> $$


## Problem 2 （圆柱上的 Ising 模型）

- 固定正整数 $n\ge 3$，记 $Z_n$ 是 $n$ 阶循环图（即 $n$ 个顶点的圈）。考虑有限图 $C_{N}=Z_n\times [-N,N]$ （第二个坐标只取整数），在 $C_N$ 的两端取全正边界条件，假设铁磁相互作用 $J=1$，外场 $h=0$。取定顶点 $z\in Z_n$ 和逆温度 $\beta$，计算
$$
\lim_{N\rightarrow\infty}\langle\sigma_{(z,0)}\rangle_{C_N,\beta,0}^{+}.
$$


> 解答：
> 
> 1. **记号与结论：** 将 $C_N$ 理解为循环图和整数路径的笛卡尔积，横向周期相接，纵向在第 $-N-1$ 层和第 $N+1$ 层固定全正自旋。整体设定要求简单图，通常的循环图取 $n\ge3$。若要保留 $n=1,2$，可以约定横截面分别为单点图和单边图。下面的证明适用于这两种情形。固定横截面的大小 $n$ 和有限逆温度 $0\le\beta<\infty$，所求极限为 $0$。
>
> 2. **把一整层当作一个状态：** 设 $S=\{-1,+1\}^{V(Z_n)}$，用 $s=(s_x)_{x\in V(Z_n)}\in S$ 表示一层的构型。定义层内和相邻两层之间的自旋和
>
> $$
> A(s)=\sum_{\{x,y\}\in E(Z_n)}s_xs_y,
> \qquad B(s,t)=\sum_{x\in V(Z_n)}s_xt_x.
> $$
>
> 定义转移矩阵
>
> $$
> T_{s,t}=\exp\!\left(\beta\left[\tfrac12 A(s)+B(s,t)+\tfrac12 A(t)\right]\right),
> \qquad s,t\in S.
> $$
>
> 将层内权重各分一半给左右两次转移，沿纵向乘起来后，每个内部层的 $A(s)$ 都被计入一次，每对相邻层的 $B(s,t)$ 也被计入一次。两个固定端层多出的半层因子与内部构型无关，会在归一化时约去。
> 
> 具体来说，若把全正层记作 $+$，令 $L=N+1$，则固定中间层为 $s$ 后，左右两段分别对各自的中间层求和，得到
>
> $$
> \mathbb P_{C_N,\beta,0}^{+}(\text{第 }0\text{ 层为 }s)
> =\frac{(T^L)_{+,s}(T^L)_{s,+}}{(T^{2L})_{+,+}}.
> $$
>
> 3. **取纵向极限：** 因为 $n$ 固定且 $\beta$ 有限，$T$ 是有限维、对称且每个元素都严格为正的矩阵。由 Perron–Frobenius 定理，其最大特征值 $\lambda>0$ 是单特征值，其余特征值的绝对值严格小于 $\lambda$。取相应的正特征向量 $v$，归一化为 $\sum_{s\in S}v(s)^2=1$。由对称矩阵的谱分解，
>
> $$
> \lambda^{-L}(T^L)_{s,t}\longrightarrow v(s)v(t).
> $$
>
> 将这个极限代入中间层的概率公式，并用 $v(+)>0$ 约去公因子，可得该层的极限分布为 $v(s)^2$。
>
> 4. **用零场对称性计算磁化：** 因为 $A(-s)=A(s)$ 且 $B(-s,-t)=B(s,t)$，矩阵 $T$ 与整层自旋翻转交换。因此 $s\mapsto v(-s)$ 也是对应于 $\lambda$ 的归一化正特征向量。由唯一性，$v(-s)=v(s)$。在中间层的极限分布中，$s$ 和 $-s$ 的概率相同，而 $z$ 处的自旋符号相反，所以
>
> $$
> \boxed{\lim_{N\to\infty}\langle\sigma_{(z,0)}\rangle_{C_N,\beta,0}^{+}
> =\sum_{s\in S}s_z\,v(s)^2=0.}
> $$
>
> 固定宽度的圆柱可以看成以整层为单点状态的一维链。转移矩阵的谱隙使两端全正边界对中间层的影响随 $N$ 衰减。这里的极限始终固定 $n$ 和 $\beta$。

## Problem 3

- 假设图 $G$ 是一维 $N$ 个顶点的简单链，外场 $h=0$，（自由边界条件）哈密顿量为
$$
\beta H(\sigma)=-\beta\sum_{i=1}^{N-1}\sigma_i\sigma_{i+1},\quad\forall\ \sigma\in\{-1,1\}^{N}.
$$

证明对任意 $1\leq i<j\leq N$，我们有：
$$
\langle\sigma_i\sigma_j\rangle_{G,\beta,0}=(\tanh\beta)^{j-i},
$$
并判断对哪些逆温度 $\beta$，上述关联期望 $\langle\sigma_i\sigma_j\rangle_{G,\beta,0}$ 关于距离值 $|j-i|$ 指数衰减。

> 解答：
> 
> **（1）计算两点关联：** 由整体设定，链的两端取自由边界，零场下构型 $\sigma$ 的 Gibbs 权重是 $\exp(\beta\sum_{k=1}^{N-1}\sigma_k\sigma_{k+1})$。
> 
> - 令 $\tau_k=\sigma_k\sigma_{k+1}$，其中 $1\le k\le N-1$。给定 $\sigma_1$ 和所有 $\tau_k$ 后，可由 $\sigma_{k+1}=\sigma_k\tau_k$ 依次恢复每颗自旋。因此 $\sigma\mapsto(\sigma_1,\tau_1,\ldots,\tau_{N-1})$ 是双射。
>
> - Gibbs 权重在新变量下分解为 $\prod_{k=1}^{N-1}e^{\beta\tau_k}$，且与 $\sigma_1$ 无关。对 $\sigma_1=\pm1$ 及每个 $\tau_k=\pm1$ 分别求和，得到配分函数 $Z=2(2\cosh\beta)^{N-1}$。所以
>
> $$
> \mathbb P(\tau_1=t_1,\ldots,\tau_{N-1}=t_{N-1})
> =\prod_{k=1}^{N-1}\frac{e^{\beta t_k}}{2\cosh\beta},
> \qquad t_k\in\{-1,+1\}.
> $$
>
> 这说明各边变量相互独立，且 
> $$
> \mathbb E[\tau_k]=(e^\beta-e^{-\beta})/(e^\beta+e^{-\beta})=\tanh\beta.
> $$
> 
> - 下面对 $i<j$，将两点之间的边变量 $\tau_k$ 相乘，每个中间自旋恰好出现两次，平方为 $1$，即
>
> $$
> \prod_{k=i}^{j-1}\tau_k
> =\prod_{k=i}^{j-1}(\sigma_k\sigma_{k+1})
> =\sigma_i\sigma_j\prod_{k=i+1}^{j-1}\sigma_k^2
> =\sigma_i\sigma_j.
> $$
>
> 进而由边变量的独立性，得到
>
> $$
> \boxed{\langle\sigma_i\sigma_j\rangle_{G,\beta,0}
> =\prod_{k=i}^{j-1}\mathbb E[\tau_k]
> =(\tanh\beta)^{j-i}.}
> $$
>
> **（2）判断指数衰减：** 记 $r=|j-i|$。对每个固定的 $0<\beta<\infty$，有 $0<\tanh\beta<1$，因此
>
> $$
> \langle\sigma_i\sigma_j\rangle_{G,\beta,0}
> =e^{-r/\xi(\beta)},\qquad
> \xi(\beta)=\frac{1}{-\log(\tanh\beta)}>0,
> $$
>
> 其中 $\xi(\beta)$ 是相关长度。
> 
> - 有限链上 $r\le N-1$，而该公式对任意链长都成立，所以取更长的链时，指数衰减率仍由同一个 $\beta$ 决定。$\beta=0$ 时，不同点之间的关联恒为 $0$，也满足指数衰减上界。若额外考虑零温极限 $\beta\to+\infty$，则固定距离 $r$ 时关联趋于 $1$，相关长度 $\xi(\beta)$ 发散。

## Problem 4

- 假设图 $G$ 中存在一条长度为 $\ell$ 的简单道路连接两不同顶点 $x,y\in V$。若 $h_z\ge 0$（$\forall z\in V$），利用 GKS 不等式证明：
$$
\langle \sigma_x\sigma_y\rangle_{G,\beta,h}\ge (\tanh\beta)^{\ell}.
$$

> 解答：
>
> **第一步：** 设题中的简单道路为 $P\colon x=x_0,x_1,\ldots,x_\ell=y$，记其边集为 $E_P=\{\{x_{i-1},x_i\}:1\le i\le\ell\}$。在同一个顶点集 $V$ 上，保留道路边在 Gibbs 指数中的系数 $\beta$，把其余边的系数和所有外场都改为零。记所得分布的期望为 $\langle\cdot\rangle_{P,0}$。由于 $\beta\ge0$ 且 $h_z\ge0$，从这个模型恢复到原模型时，每个指数系数都保持非负且只会增大。对自旋乘积 $\sigma_x\sigma_y$ 应用 GKS 参数单调性，得到
>
> $$
> \langle\sigma_x\sigma_y\rangle_{G,\beta,h}
> \ge \langle\sigma_{x_0}\sigma_{x_\ell}\rangle_{P,0}.
> $$
>
> 道路之外的顶点现在都是零场下的孤立点。对它们求和产生的因子在归一化时约去，所以右侧只需在长度为 $\ell$ 的零场自由链上计算。
> 
> **第二步：** （与 Problem 3 方法一致）令 $\tau_i=\sigma_{x_{i-1}}\sigma_{x_i}$。给定 $\sigma_{x_0}$ 和 $(\tau_1,\ldots,\tau_\ell)$ 后，可以用 $\sigma_{x_i}=\sigma_{x_{i-1}}\tau_i$ 逐个恢复整条链，因此这是一个一一对应。Gibbs 权重在新变量下分解为
>
> $$
> \exp\!\left(\beta\sum_{i=1}^{\ell}\sigma_{x_{i-1}}\sigma_{x_i}\right)
> =\prod_{i=1}^{\ell}e^{\beta\tau_i}.
> $$
>
> 注意到 $\tau_1,\ldots,\tau_\ell$ 相互独立，各自的分布为 
> $$
> \mathbb P(\tau_i=s)=e^{\beta s}/(2\cosh\beta)
> $$
> 其中 $s=\pm1$，故 $\mathbb E[\tau_i]=\tanh\beta$。
> 
> 又因为每个内点自旋在 $\prod_{i=1}^\ell\tau_i$ 中恰出现两次，且自旋平方为 $1$，所以
>
> $$
> \langle\sigma_{x_0}\sigma_{x_\ell}\rangle_{P,0}
> =\mathbb E\!\left[\prod_{i=1}^{\ell}\tau_i\right]
> =\prod_{i=1}^{\ell}\mathbb E[\tau_i]
> =(\tanh\beta)^\ell.
> $$
>
> 代回 GKS 给出的比较式，即得 $\boxed{\langle\sigma_x\sigma_y\rangle_{G,\beta,h}\ge(\tanh\beta)^\ell}$。


## Problem 5 （Peierls 估计）

设 $0\in\Lambda\subset \Z^2$ 是一个方形盒子，取全正边界条件，铁磁相互作用 $J= 1$，外场 $h=0$。

1. 对 $\Lambda$ 上的构型 $\sigma$，记相应的对偶环路表示为 $\Sigma$。若 $\gamma$ 是 $\Lambda$ 的对偶格点上的一条长度为 $\ell$ 的简单回路，证明
$$
\mu_{\Lambda,\beta,0}^{+}(\gamma\in\Sigma)\leq e^{-2\beta \ell}.
$$

2. 证明
$$
\mu_{\Lambda,\beta,0}^{+}(\sigma_0=-1)\leq \sum_{\ell\ge 4}4\ell\cdot  3^{\ell-1}\cdot e^{-2\beta\ell}.
$$
并由此说明当 $\beta$ 充分大时，系统自发磁化 $m_{\Lambda}^{*}(\beta)$ 存在一个不依赖于 $\Lambda$ 和 $\beta$ 的一致正下界。

> 解答：
>
> 注意 $0\in\Lambda$，我们把 $\Lambda$ 上的每个构型延拓到 $\mathbb Z^2$，在盒外固定为 $+1$。对偶边包括横穿盒内边和跨界边的边。题中的 $m_\Lambda^*(\beta)$ 记作有限盒子的正边界原点磁化 $\langle\sigma_0\rangle_{\Lambda,\beta,0}^{+}$。以下估计也给出无穷体积自发磁化的下界。
>
> **（1）指定轮廓的 Peierls 上界：** 对每条两端自旋不同的原格边，画出与它垂直相交的对偶边，记所有这类对偶边组成的集合为 $D(\sigma)$。沿任一原格单位方格走一圈，符号翻转次数为偶数，因此每个对偶顶点在 $D(\sigma)$ 中的度数都是偶数。盒外全正保证 $D(\sigma)$ 有限，故可将其分解成边不重叠的简单回路。若分解有多种选法，预先固定一种规则，并用 $\Sigma(\sigma)$ 表示所得的回路族。
>
> 固定长度为 $\ell$ 的简单闭合对偶回路 $\gamma$，令 $A_\gamma$ 为它围住的原格点集合。在事件 $\{\gamma\in\Sigma\}$ 上，$\gamma$ 横穿的每条原格边两端自旋都不同。此时 $A_\gamma\subseteq\Lambda$。确实，若某个盒外格点位于 $\gamma$ 内部，它可以沿全在方盒外的原格路径走到无穷远。这条路径上的自旋全为正，却必须穿过 $\gamma$，与回路上每条对偶边都对应不一致的自旋矛盾。
>
> 对事件内的构型 $\sigma$，翻转 $A_\gamma$ 内的所有自旋，记结果为 $F_\gamma\sigma$。由于 $A_\gamma\subseteq\Lambda$，翻转保持盒外的全正边界。两端同在内部或同在外部的边，其自旋乘积不变。横跨回路的 $\ell$ 条边则全部从不一致变为一致。零场且 $J=1$ 时，每条这样的边能量下降 $2$，所以
>
> $$
> H(\sigma)-H(F_\gamma\sigma)=2\ell,\qquad
> e^{-\beta H(\sigma)}=e^{-2\beta\ell}e^{-\beta H(F_\gamma\sigma)}.
> $$
>
> 对固定的 $\gamma$，翻转两次恢复原构型，因此 $F_\gamma$ 在所考虑的事件上是单射。用总配分函数 $Z_\Lambda^+$ 控制所有像构型的权重和，得到
>
> $$
> \mu_{\Lambda,\beta,0}^{+}(\gamma\in\Sigma)
> =\frac{e^{-2\beta\ell}}{Z_\Lambda^+}
> \sum_{\sigma:\,\gamma\in\Sigma(\sigma)}e^{-\beta H(F_\gamma\sigma)}
> \le e^{-2\beta\ell}.
> $$
>
> **（2）轮廓计数和一致正下界。** 若 $\sigma_0=-1$，从原点沿水平正半轴走到盒外，起点为负，终点为正，所以穿过的缺陷对偶边总数为奇数。将这些交点按回路分组，至少有一条回路与正半轴相交奇数次。该射线从回路外走向无穷远时若起点也在回路外，穿越次数必为偶数。因此这条回路围住原点。
>
> 记 $N_\ell$ 为整个对偶格上围住原点的长度为 $\ell$ 的简单回路数。每条这样的回路都与水平正、负半轴相交，而长度为 $\ell$ 的回路的水平跨度至多为 $\ell$。因此正半轴上的交点距原点至多为 $\ell$，给出至多 $\ell$ 条候选起始边。选定该边后，有两个行走方向，此后每一步至多有三种不立即折返的方向。这个计数允许重复和未闭合的走法，因此给出上界 $N_\ell\le 2\ell\,3^{\ell-1}\le4\ell\,3^{\ell-1}$。
>
> 最短简单回路的长度为 $4$。对所有围住原点的回路用并集界，再应用第（1）问，得到
>
> $$
> \mu_{\Lambda,\beta,0}^{+}(\sigma_0=-1)
> \le\sum_{\ell\ge4}N_\ell e^{-2\beta\ell}
> \le\sum_{\ell\ge4}4\ell\,3^{\ell-1}e^{-2\beta\ell}.
> $$
>
> 令 $q=3e^{-2\beta}$。当 $\beta\ge\beta_0=\tfrac12\log 12$ 时，$q\le1/4$，故上式右端至多为
>
> $$
> \frac43\sum_{\ell\ge4}\ell\,4^{-\ell}
> =\frac{13}{432}<\frac14.
> $$
>
> 因此对所有含原点的方盒 $\Lambda$ 和所有 $\beta\ge\beta_0$，都有
>
> $$
> m_\Lambda^*(\beta)=1-2\mu_{\Lambda,\beta,0}^{+}(\sigma_0=-1)\ge\frac12.
> $$
>
> 取正边界热力学极限，得到 $m^*(\beta)\ge\frac12$。这里同一个正下界适用于所有 $\beta\ge\beta_0$，且与盒子大小无关。
