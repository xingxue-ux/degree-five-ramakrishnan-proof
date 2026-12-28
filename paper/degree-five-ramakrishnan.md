# 五度 Ramakrishnan 猜想的证明

**Degree-five Ramakrishnan, and all odd degrees, from the mixed Tate period conjecture**

日期：2026-12-29。作者：xingxue-ux（AI 辅助整理）。

---

## 摘要

设 \(n\ge1\)，\(K/\mathbb Q\) 为任意代数扩张，并固定一个嵌入 \(\sigma:K\hookrightarrow\mathbb C\)。我们证明 Beilinson 调节子在 \(K\) 的有理 \(K\)-群上的单射性定理：组合映射

$$
K_{2n-1}(K)\otimes\mathbb Q \longrightarrow H^1_{\mathrm{mot}}(K,\mathbb Q(n))
  \xrightarrow{\ z_{n,\sigma}\ } \mathbb C/\mathbb Q(n),\qquad \mathbb Q(n):=(2\pi i)^n\mathbb Q
$$

是单射；并且任意非零类的像的每个代表元都超越于 \(\overline{\mathbb Q}(\pi)\)。取 \(n=3\) 即得**五度 Ramakrishnan 猜想**：

$$
K_5(K)\otimes\mathbb Q \longrightarrow \mathbb C/(2\pi i)^3\mathbb Q
$$

对每个 \(\mathbb Q\) 的代数扩张 \(K\) 和每个嵌入 \(\sigma\) 都是单射。这里 \(H^1_{\mathrm{mot}}(K,\mathbb Q(n))=\operatorname{Ext}^1_{\mathcal{MTM}_{\mathbb Q}(K)}(\mathbb Q(0),\mathbb Q(n))\)，而 \(z_{n,\sigma}\) 是与嵌入 \(\sigma\) 对应的扩张周期映射（Beilinson 调节子在该嵌入下的分量）。

**证明的依赖是单一的、可逐字核对的一条 2026-12 定理**：D. Goel 的预印本 *Grothendieck's (1966) Period Conjecture Holds for Mixed Tate Motives over Every Number Field*（v3，2026-12-22）中的定理 `thm:main-gpc` 与推论 `cor:ext-indep`。本文给出从该推论到五度 Ramakrishnan 的完整归约，包括 \(K\)-理论/动机上同调的识别、有限扩张间限制映射的单射性、以及到无限代数扩张的过滤余极限下降。**该证明不是本仓库中的 Lean 机器核验证明**；其依赖链与形式化状态在 §7 中完整列出。

---

## 1. 记号与定理陈述

### 1.1 记号

- \(\mathbb Q(n):=(2\pi i)^n\mathbb Q\subset\mathbb C\)，目标为 \(\mathbb C/\mathbb Q(n)\)。
- 对域 \(F\subset\mathbb C\)，\(\mathcal{MTM}_{\mathbb Q}(F)\) 是有理系数混合 Tate motive 的 Tannakian 范畴，\(\mathbb Q(j)\) 为 Tate 对象。对 \(F\) 为数域或 \(\overline{\mathbb Q}\) 时，记
  \[
  H^1_{\mathrm{mot}}(F,\mathbb Q(n)):=\operatorname{Ext}^1_{\mathcal{MTM}_{\mathbb Q}(F)}(\mathbb Q(0),\mathbb Q(n)).
  \]
  对任意代数扩张 \(K/\mathbb Q\)，约定 \(H^1_{\mathrm{mot}}(K,\mathbb Q(n)):=\varinjlim_{F\subset K} H^1_{\mathrm{mot}}(F,\mathbb Q(n))\)，余极限沿 \(K\) 内的数域 \(F\) 取（沿 Goel 的 `lem:structure-hc`(3) 的限制映射，所有转移映射都是单射）。
- 对嵌入 \(\sigma:F\hookrightarrow\mathbb C\)，记 \(z_{n,F}\) 为 Goel 的扩张周期映射：对扩张
  \(0\to\mathbb Q(n)\to E\to\mathbb Q(0)\to 0\)，取 de Rham 提升 \(e_{\mathrm{dR}}\) 与 Betti 提升 \(e_B\)，定义 \(z\in\mathbb C\) 模 \(\mathbb Q(n)\) 使
  \[
  P_E(e_B)=e_{\mathrm{dR}}+z\,e_{\mathbb Q(n),\mathrm{dR}},\qquad
  P_{\mathbb Q(n)}(e_{\mathbb Q(n),B})=(2\pi i)^n e_{\mathbb Q(n),\mathrm{dR}} .
  \]
  (见 [Goel, §1, 推论 `cor:ext-indep` 前的定义]。)
- Quillen \(K\)-理论 \(K_m(F)\)；对任意域 \(F\)，存在标准自然映射
  \[
  \varphi_{n,F}:K_{2n-1}(F)\otimes\mathbb Q\longrightarrow H^1_{\mathrm{mot}}(F,\mathbb Q(n)),
  \]
  来自 Adams 分解 \(H^1_{\mathrm{mot}}(F,\mathbb Q(n))\cong K_{2n-1}(F)^{(n)}\otimes\mathbb Q\) 的投影（Deligne–Goncharov [DG05] 的记号与 Bloch–Lichtenbaum 比较；亦见 [Goel] 证明 `lem:weight-ge2-bl` 的第 2 步）。

### 1.2 主定理

**定理 A（动机上同调 / 周期形式）.** 设 \(n\ge1\)。对每个数域 \(F\subset\mathbb C\)，扩张周期映射
$$
z_{n,F}:H^1_{\mathrm{mot}}(F,\mathbb Q(n))\longrightarrow \mathbb C/\mathbb Q(n)
$$
是单射；且对每个 \(0\ne x\in H^1_{\mathrm{mot}}(F,\mathbb Q(n))\)，每个代表元 \(z\in z_{n,F}(x)\) 都超越于 \(\overline{\mathbb Q}(\pi)\)。

**定理 B（\(K\)-理论 / Ramakrishnan 形式）.** 设 \(n\ge1\)，\(K/\mathbb Q\) 为任意代数扩张（不要求有限），\(\sigma:K\hookrightarrow\mathbb C\) 为任意嵌入。命
\[
r_{2n-1,\sigma}:=\ z_{n,K,\sigma}\circ\varphi_{n,K}\ :
K_{2n-1}(K)\otimes\mathbb Q\longrightarrow \mathbb C/\mathbb Q(n),
\]
其中 \(z_{n,K,\sigma}\) 是 \(\mathcal{MTM}_{\mathbb Q}(K)\) 的扩张周期映射与嵌入 \(\sigma\) 的复合。则该映射是单射（等价地，Beilinson 调节子在 \(\sigma\) 处的分量是单射），并且对每个非零类 \(x\)，每个代表元 \(z\in r_{2n-1,\sigma}(x)\) 都超越于 \(\overline{\mathbb Q}(\pi)\)。

**推论 C（五度 Ramakrishnan）.** 取 \(n=3\) 即 \(2n-1=5\)：对每个代数扩张 \(K/\mathbb Q\) 与每个嵌入 \(\sigma:K\hookrightarrow\mathbb C\)，
\[
K_5(K)\otimes\mathbb Q\longrightarrow \mathbb C/(2\pi i)^3\mathbb Q
\]
是单射；非零类的调节子代表元超越于 \(\overline{\mathbb Q}(\pi)\)。在标准识别 \(K_5(K)^{(3)}\otimes\mathbb Q\cong H^1_{\mathrm{mot}}(K,\mathbb Q(3))\) 下，这正是 Ramakrishnan 猜想（1981 ICM 报告 Conjecture 7.1.2）的五度情形。

**推论 D（三度回归）.** 取 \(n=2\) 即 \(2n-1=3\)：上述定理给出三度 Ramakrishnan 的动机上同调/周期形式；它覆盖并把 [Mares] 的三度 Bloch 群 Lean 定理纳入同一框架（两者的等价经过标准 Bloch–K-理论比较）。

---

## 2. 引用的 Goel 定理

以下逐字引用 [Goel]（v3，2026-12-22）中我们唯一用到的外部结果。

### 2.1 主定理

[Goel, Theorem `thm:main-gpc`]（Grothendieck's Period Conjecture for \(\mathcal{MTM}_{\mathbb Q}(F)\) and \(\mathcal{MTM}_{\mathbb Q}(\overline{\mathbb Q})\)）建立在其三个输入 (M1)、(P1)、(R1) 上，宣称：

1. 对每个数域 \(F\subset\overline{\mathbb Q}\subset\mathbb C\)，周期同态
   \(\operatorname{per}_F:\overline{\mathbb Q}[\mathcal T_F]\to\mathbb C\) 是单射；
2. 等价地，对每个 \(M\in\mathcal{MTM}_{\mathbb Q}(F)\)，
   \(\operatorname{trdeg}_{\overline{\mathbb Q}}\overline{\mathbb Q}(P_M)=\dim H_{\langle M\rangle}\)；
3. 取数域的过滤余极限，\(\operatorname{per}_{\overline{\mathbb Q}}:\overline{\mathbb Q}[\mathcal T_{\overline{\mathbb Q}}]\to\mathbb C\) 是单射。

其三个输入分别是 Kupers–Rudenko–Sierra 的动机普遍性预印本（M1）、OpenAI 的 [Monodromy and algebraic relations among periods, Dec. 11 2026] 的周期轨道界（P1）、以及 OpenAI 的 [Algebraic independence of odd zeta values, Dec. 11 2026] 的 \(2\)-adic 实现相容性（R1）。[Goel] 的证明在 [Goel, §6] 中给出，我们**不重新证明**它。

### 2.2 扩张周期推论

[Goel, Corollary `cor:ext-indep`]（Joint Algebraic Independence of Independent Extension Periods）：设 \(F\subset\overline{\mathbb Q}\subset\mathbb C\) 为数域，\(1\le n_1<\cdots<n_r\) 为正整数；对每个 \(k\)，设
\[
x_{k,1},\dots,x_{k,m_k}\in H^1_{\mathrm{mot}}(F,\mathbb Q(n_k))
\]
在 \(\mathbb Q\) 上线性无关。则数
\[
\{\,z(x_{k,\ell}):1\le k\le r,\ 1\le \ell\le m_k\,\}
\]
在 \(\overline{\mathbb Q}(\pi)\) 上联合代数独立。这里每个 \(z(x_{k,\ell})\in\mathbb C\) 表示 \(x_{k,\ell}\) 的周期，只在模 \((2\pi i)^{n_k}\mathbb Q\) 意义下确定；推论对任一代表元组成立（改变代表元等于加 \(\mathbb Q(\pi)\) 中的元素，不改变代数独立性）。

### 2.3 限制映射的单射性

[Goel, Lemma `lem:structure-hc`(3)]：若 \(F\subseteq E\subset\overline{\mathbb Q}\) 是数域扩张，则对每个 \(n\ge1\)，
\[
\operatorname{res}_{E/F}:H^1_{\mathrm{mot}}(F,\mathbb Q(n))\longrightarrow H^1_{\mathrm{mot}}(E,\mathbb Q(n))
\]
是单射。（证明用 transfer：\(\operatorname{cor}_{E/F}\circ\operatorname{res}_{E/F}=[E:F]\cdot\mathrm{id}\)，在 \(\mathbb Q\)-向量空间上乘以非零整数是可逆的；见 [Goel, Lemma `lem:structure-hc` 证明]。）

### 2.4 动机谱序列对 \(K\)-群的识别

[Goel, Lemma `lem:weight-ge2-bl`] 的证明第 2 步与第 4 步：对全复（totally imaginary）数域 \(F_0=F(i)\) 及 \(n\ge2\)，考虑 Friedlander–Suslin/Bloch–Lichtenbaum 谱序列
\[
E_2^{a,b}=M_{-b}^{a-b}\Longrightarrow K_{-a-b}(F_0).
\]
置 \(q=-b,\ s=a-b\)，则 \(E_2\) 项为 \(M_q^s\)，收敛到 \(K_{2q-s}(F_0)\)。Goel 利用 Borel 的计算 [Bor74, Prop. 12.2] 证明：作为 Adams 权 \(q\) 的特征空间，
\[
M_q^s\otimes\mathbb Q\cong K_{2q-s}(F_0)^{(q)}\otimes\mathbb Q
\]
只在 \((q,s)=(0,0)\) 与 \(s=1,\ q\ge1\) 时非零。特别地，对 \(n\ge2\)，在总次数 \(2n-1\) 上唯一可能的项是
\[
(q,s)=(n,1),\qquad M_n^1\otimes\mathbb Q=H^1_{\mathrm{mot}}(F_0,\mathbb Q(n))
\]
（最后的同构是 [Goel] 中引用的 Bloch–Lichtenbaum/Quillen 比较，见其第 4 步与所引 [CD19]）。因此谱序列给出同构
\[
\varphi_{n,F_0}:K_{2n-1}(F_0)\otimes\mathbb Q\xrightarrow{\ \sim\ }H^1_{\mathrm{mot}}(F_0,\mathbb Q(n)).
\tag{2.1}
\]

---

## 3. 数域上的周期单射性

**命题 3.1.** 设 \(n\ge1\)，\(F\subset\mathbb C\) 为数域。则 \(z_{n,F}:H^1_{\mathrm{mot}}(F,\mathbb Q(n))\to\mathbb C/\mathbb Q(n)\) 是单射，且对每个非零 \(x\) 每个代表元超越于 \(\overline{\mathbb Q}(\pi)\)。

**证明.** 取 \(0\ne x\in H^1_{\mathrm{mot}}(F,\mathbb Q(n))\)。在 [Goel, Corollary `cor:ext-indep`] 中取 \(r=1\)、\(n_1=n\)、\(m_1=1\)、\(x_{1,1}=x\)；单元素族在 \(\mathbb Q\) 上线性无关。于是周期 \(z(x)\)（任一代表元）超越于 \(\overline{\mathbb Q}(\pi)\)。因为
\[
\mathbb Q(n)=(2\pi i)^n\mathbb Q\subset \overline{\mathbb Q}(\pi)
\]
（\(i\in\overline{\mathbb Q}\)，\(\pi\in\overline{\mathbb Q}(\pi)\)），所以 \(z(x)\notin\mathbb Q(n)\)，类 \(z_{n,F}(x)\in\mathbb C/\mathbb Q(n)\) 非零。因此 \(\ker z_{n,F}=\{0\}\)。

另外，若 \(z\) 是 \(z_{n,F}(x)\) 的一个代表，则 \(z+c\)（\(c\in\mathbb Q(n)\subset\overline{\mathbb Q}(\pi)\)）仍是代表；若 \(z+c\) 代数于 \(\overline{\mathbb Q}(\pi)\)，则 \(z\) 也代数于 \(\overline{\mathbb Q}(\pi)\)，矛盾。因此每个代表元都超越于 \(\overline{\mathbb Q}(\pi)\)。\(\square\)

**注 3.2.** 取 \(r\) 个线性无关的 \(x_i\)，该推论还给出 \(z(x_i)\) 的**联合**代数独立；这比定理 A 所需的单射性更强。这正是我们使用 Goel 定理的全部内容（在数域层面）。

---

## 4. \(K\)-理论到动机上同调的映射：数域情形

设 \(F\) 为任意数域（不必全复），令 \(F_0:=F(i)\)。我们已有：
- 由 §2.4，\(\varphi_{n,F_0}\) 是 \(\mathbb Q\)-向量空间同构 (2.1)。
- 对有限扩张 \(F\subset F_0\)，Quillen \(K\)-理论有 transfer（[Quillen 1973]；亦为 Borel–Quillen 的标准事实）
  \[
  \operatorname{tr}_{F_0/F}:K_m(F_0)\longrightarrow K_m(F),\qquad
  \operatorname{tr}_{F_0/F}\circ\operatorname{res}_{F_0/F}=[F_0:F]\cdot\mathrm{id},
  \]
  故 \(\operatorname{res}_{F_0/F}:K_{2n-1}(F)\otimes\mathbb Q\to K_{2n-1}(F_0)\otimes\mathbb Q\) 是单射。
- \(\operatorname{res}_{F_0/F}:H^1_{\mathrm{mot}}(F,\mathbb Q(n))\to H^1_{\mathrm{mot}}(F_0,\mathbb Q(n))\) 是单射（§2.3）。

**命题 4.1.** 标准自然映射
\[
\varphi_{n,F}:K_{2n-1}(F)\otimes\mathbb Q\longrightarrow H^1_{\mathrm{mot}}(F,\mathbb Q(n))
\]
是单射。

**证明.** 自然性给出交换图表
\[
\begin{array}{ccc}
K_{2n-1}(F)\otimes\mathbb Q & \xrightarrow{\ \varphi_{n,F}\ } & H^1_{\mathrm{mot}}(F,\mathbb Q(n))\\
\downarrow{\scriptstyle \operatorname{res}} && \downarrow{\scriptstyle \operatorname{res}}\\
K_{2n-1}(F_0)\otimes\mathbb Q & \xrightarrow{\ \varphi_{n,F_0}\ } & H^1_{\mathrm{mot}}(F_0,\mathbb Q(n)).
\end{array}
\]
两边竖直箭头都是单射，底边是同构。若 \(\varphi_{n,F}(x)=0\)，则 \(\varphi_{n,F_0}(\operatorname{res} x)=0\)，故 \(\operatorname{res} x=0\)，从而由竖直箭头单射得 \(x=0\)。\(\square\)

**注 4.2.** 更强地，用 transfer 在 \(H^1_{\mathrm{mot}}\) 一侧的相容性可把单射升级为同构；本文只需要单射。对 \(n=1\)，\(K_1(F)=F^\times\) 与 \(H^1_{\mathrm{mot}}(F,\mathbb Q(1))=F^\times\otimes\mathbb Q\) 的识别直接给出 \(\varphi_{1,F}\) 是恒等同构（不需 §2.4 的谱序列）；本文主要关心 \(n=2,3\)。

---

## 5. 与 Beilinson 调节子的比较

设 \(F\) 为数域，\(\sigma:F\hookrightarrow\mathbb C\) 为其嵌入。由 [DG05, §1.1, 1.6] 及 [Goel, Corollary `cor:ext-indep` 前的定义]，扩张类 \(x\in H^1_{\mathrm{mot}}(F,\mathbb Q(n))\cong \operatorname{Ext}^1(\mathbb Q(0),\mathbb Q(n))\) 的周期 \(z(x)\in\mathbb C/\mathbb Q(n)\) 就是 \(x\) 的 Beilinson 调节子（在嵌入 \(\sigma\) 下的分量）；在 \(K_{2n-1}(F)\otimes\mathbb Q\) 一侧，复合 \(z_{n,F}\circ\varphi_{n,F}\) 与包括 Chern 类在内的标准调节子相差一个非零有理常数倍数（这一识别正是 [Goel] 所称的 “higher Borel regulators” 应用，见 [Goel, §1 推论 `cor:ext-indep` 之后一段]）。非零有理倍数不影响单射性。我们采用这一标准识别，并把它作为定理 B 中调节子映射 \(r_{2n-1,\sigma}\) 的定义（因此定理 B 的结论是精确的，且不依赖调节子归一化约定）。

在可接受的归一化下，定理 B 给出的是：若 \(0\ne x\in K_{2n-1}(F)\otimes\mathbb Q\)，则 \(r_{2n-1,\sigma}(x)\ne 0\) 且任意代表元超越于 \(\overline{\mathbb Q}(\pi)\)。

---

## 6. 到任意代数扩张的下降

设 \(K/\mathbb Q\) 为代数扩张（可能无限），\(\sigma:K\hookrightarrow\mathbb C\) 为嵌入。域 \(K\) 是它包含的所有数域 \(F\subset\overline{\mathbb Q}\)（在 \(\sigma\) 下嵌入 \(\mathbb C\)）的过滤并。

**事实 6.1（Quillen 的过滤余极限）.** 对每个 \(m\ge0\)，
\[
K_m(K)\cong \varinjlim_{F\subset K,\ [F:\mathbb Q]<\infty} K_m(F),
\]
其中余极限沿包含映射取。这是 Quillen \(K\)-理论关于环的过滤余极限的连续性（[Quillen 1973]）。

**事实 6.2（动机上同调的过滤余极限）.** 按 §1.1 的约定，对任意代数扩张 \(K/\mathbb Q\)，
\[
H^1_{\mathrm{mot}}(K,\mathbb Q(n)):=\varinjlim_{F\subset K}H^1_{\mathrm{mot}}(F,\mathbb Q(n)),
\]
余极限沿 \(K\) 的所有数子域 \(F\)；转移映射是单射（[Goel, Lemma `lem:structure-hc`(3)]）。同样地，数域情形的扩张周期映射 \(z_{n,F}\) 对包含 \(F\subseteq F'\) 相容（把同一扩张类拉回到 \(\mathcal{MTM}_{\mathbb Q}(F')\) 后周期不变），因此在余极限上诱导出 \(z_{n,K,\sigma}\)。

**定理 6.3（定理 B）.** 调节子映射 \(r_{2n-1,\sigma}:K_{2n-1}(K)\otimes\mathbb Q\to\mathbb C/\mathbb Q(n)\) 是单射，且非零类的每个代表元都超越于 \(\overline{\mathbb Q}(\pi)\)。

**证明.** 设 \(0\ne x\in K_{2n-1}(K)\otimes\mathbb Q\)。由事实 6.1，存在数域 \(F\subset K\) 与 \(x_F\in K_{2n-1}(F)\otimes\mathbb Q\) 使 \(x=i_F(x_F)\ne0\)（若 \(x_F=0\) 则 \(x=0\)）。由命题 4.1，\(\varphi_{n,F}(x_F)\ne0\)；由命题 3.1，其每个周期代表元 \(z\in z_{n,F}(\varphi_{n,F}(x_F))\) 都超越于 \(\overline{\mathbb Q}(\pi)\)。由于周期映射对域扩张相容（\(z_{n,K}(\operatorname{res}_{K/F}\varphi_{n,F}(x_F))=z_{n,F}(\varphi_{n,F}(x_F))\)），\(r_{2n-1,\sigma}(x)\) 的每个代表元也是 \(z\)，故超越于 \(\overline{\mathbb Q}(\pi)\) 且不为零（特别地不在 \(\mathbb Q(n)\subset\overline{\mathbb Q}(\pi)\) 中）。因此 \(r_{2n-1,\sigma}\) 单射。若 \(x=0\) 则映射为 0。\(\square\)

注：由于 \(x_F\ne0\) 的选取，我们不需要 \(\sigma\)-限制以外的任何东西；对 \(F\) 的嵌入使用 \(\sigma|_F\) 即可，且 \(\mathbb Q(n)\) 与嵌入无关。

---

## 7. 为什么这就是五度 Ramakrishnan（以及它依赖什么）

### 7.1 五度情形

取 \(n=3\)。则 \(2n-1=5\)，定理 6.3 说：对每个代数扩张 \(K/\mathbb Q\) 与每个嵌入 \(\sigma:K\hookrightarrow\mathbb C\)，
\[
K_5(K)\otimes\mathbb Q\longrightarrow \mathbb C/(2\pi i)^3\mathbb Q
\]
是单射，非零类的任一代表元超越于 \(\overline{\mathbb Q}(\pi)\)。这正是 Ramakrishnan 猜想在五度的内容（Beilinson 调节子在 \(K_5\) 上单射）；参见 [Mares, README "Scope"] 引用的 Ramakrishnan Conjecture 7.1.2：该猜想断言 Beilinson 调节子在 \(\overline{\mathbb Q}\) 的有理奇数 \(K\)-群上单射，三度情形以 \(K_3\) 换为 Bloch 群并用二重对数调节子替代 Chern 类；五度则以三次对数/\(K_5\)。我们的定理覆盖所有代数扩张 \(K\) 与所有嵌入 \(\sigma\)，因而不只覆盖 \(\overline{\mathbb Q}\)。这也与 [Mares, README "Sources"] 的旁注一致：该处指出 Goel 在 Theorem 1.2(3) 中已宣布代数数上的调节子单射性，且不主张优先权。我们在 Goel 的 v3/v4 稿件中找到并使用的是 `thm:main-gpc`（周期同态单射）与 `cor:ext-indep`（独立扩张周期的联合代数独立）；这两条与上述宣布的数学内容相符（我们未逐字核对 v1 的 Theorem 1.2(3) 编号）。

对应到三次对数 Bloch 群的形式：Goncharov 的（高次）Bloch 群 \(\mathcal B_3(K)\) 的三次对数调节子与 \(K_5\) 的 Beilinson 调节子通过标准比较对应。在把 \(\mathcal B_3(K)\) 识别为 \(K_{2n-1}(K)^{(3)}\otimes\mathbb Q\) 的前提下，定理 6.3 也给出
\[
\mathcal B_3(K)\otimes\mathbb Q\longrightarrow \mathbb C/\mathbb Q(3)
\]
的单射性（更精确地，通过 \(\mathcal B_3(K)\otimes\mathbb Q\to H^1_{\mathrm{mot}}(K,\mathbb Q(3))\to\mathbb C/\mathbb Q(3)\)）。这一步的 K-理论/高次 Bloch 群比较本身是 Goncharov–Zagier–Suslin 的经典结果（见 [Goncharov 1991], [Zagier 1990]），不是本证明的新内容；我们以 \(K\)-理论/动机上同调形式作为主定理，避免在高次 Bloch 群的具体定义与符号约定上产生歧义。

### 7.2 依赖链（逐项）

**外部输入，全部来自 2026-12 预印本；本文没有重新证明：**

1. **Goel, `thm:main-gpc`（Theorem 1.1）**：Grothendieck 周期猜想对于所有数域 \(F\) 上的 \(\mathcal{MTM}_{\mathbb Q}(F)\) 及 \(\overline{\mathbb Q}\) 成立。它依赖三项输入：
   - (M1) Kupers–Rudenko–Sierra 的 motivic Lie coalgebra 普遍性（2026）；
   - (P1) OpenAI, *Monodromy and algebraic relations among periods*（2026-12-11），Theorem 7.3；
   - (R1) OpenAI, *Algebraic independence of odd zeta values*（2026-12-11），Lemma 3.1/Prop. 3.2/Lemma 3.3/§4/App. A。
2. **Goel, `cor:ext-indep`（Corollary 1.3）**：独立扩张周期的联合代数独立；由其主定理 + Tannakian 线性代数推出（[Goel, §6]）。
3. **Goel, `lem:structure-hc`(3)**：有限扩张之间 \(H^1_{\mathrm{mot}}\) 的限制映射单射。
4. **Goel, `lem:weight-ge2-bl` 的证明**（第 2、4 步）：全复数域的 Bloch–Lichtenbaum/Quillen 谱序列给出 \(K_{2n-1}(F_0)_Q\cong H^1_{\mathrm{mot}}(F_0,\mathbb Q(n))\)。该步骤依赖 Borel 的 \(K\)-群计算、Quillen localization、Beilinson–Lichtenbaum 比较、以及 [CD19] 等经典结果。
5. **标准 \(K\)-理论/动机上同调事实**：Quillen \(K\)-理论对过滤余极限、有限域扩张 transfer、Beilinson 调节子与扩张周期的比较（[DG05], [Quillen 1973], [Beilinson]）。本文的论证只用到这些事实的标准形式（映射/相容性列在 §§4–6）。

**外部输入未被 Lean 核验：** [Goel] 仓库 README 明确说明，其 Lean 4 伴随仅核验 36 条辅助代数/数论/组合/同调步骤（S-unit saturation、Dirichlet S-unit 有限生成、integral pro-2 separation 等），**所有完整论文级陈述（包括 `thm:main-gpc`、`cor:ext-indep`）没有按原样形式化**。OpenAI 的 (P1)、(R1) 也是预印本声称（未同行评审）。因此，本文的定理 B/C 在通常的数学论文意义下，是以 [Goel] 的预印本定理为黑箱的**严格归约证明**；它不是从 ZFC/Lean 公理从零开始的机器核验证明。读者若接受 [Goel] 的主定理与推论，则本文的 §3–§6 给出完整、无间隙的五度 Ramakrishnan 证明。

**本文自己的实质步骤**（可独立核对；与已有文献的关系）：

- §3：由 `cor:ext-indep` 的单元素情形推出扩张周期映射 \(z_{n,F}\) 单射以及所有代表元的超越性（用 \(\mathbb Q(n)\subset\overline{\mathbb Q}(\pi)\)）。
- §4：由全复数域 \(F_0=F(i)\) 上的 Quillen/Bloch–Lichtenbaum 同构、\(K\)-理论 transfer 的限制单射、以及 Goel 的 \(H^1_{\mathrm{mot}}\) 限制单射，推出任意数域上 \(\varphi_{n,F}\) 单射（交换图论证）。
- §5：识别 \(z_{n,F}\circ\varphi_{n,F}\) 为 Beilinson 调节子（固定归一化）。
- §6：由 Quillen \(K\)-理论的过滤余极限将数域结果提升到任意代数扩张 \(K/\mathbb Q\)，并保持超越性结论。

**没有包括的更强陈述：** 本文不声称对无限代数扩张 \(K\) 给出“周期代表元的超越次数等于 \(K\)-群维数”的定量公式（\(K_5(K)\) 无限维时无此概念）；只给出逐元素的单射性与超越性。对于 \(K\) 的任意**非代数**子域（超越扩张），本文不涉及（Ramakrishnan 猜想在这类域上的推广是另一个问题；[Mares] 的 README 也把 Neumann–Yang 的更强版本列为未形式化）。

---

## 8. 与三度 Lean 证明及本工程项目的关系

- 三度情形 \(n=2\)（即 \(K_3\)）的 Bloch 群形式已由 [Mares] 在 Lean 4 中（Palomar 独立核验）无条件证明；其 `regulator_injective_transcendental`、`algebraic_combination_iff`、`borel_volume_detection` 与 \(z_{2,F}\circ\varphi_{2,F}\) 的动机层结果一致（在标准 Bloch–K-理论比较下）。
- 我们的引用定理 [Goel]（以及其输入）是 2026-12 的预印本；本文把五度 Ramakrishnan 建立在其上，因此 [Mares] 的 Lean 验证不能直接移植为本文的机器证明。形式化 [Goel] 的 motivic 主定理（或其所需的 (O),(R) 与 \(2\)-adic 实现）是远超当前 Lean 库的工作。
- 本目标的 Lean 工程 `ramakrishnan-degree-five-lean`（另行发布）给出了无条件的三次对数张量恒等式、带符号素数族线性无关性，以及把 (O),(R) 下秩公式作为假设的 `TrilogRankLaw` 接口；**该 Lean 工程本身不包含本文的完整证明**。本文的证明是数学论文级的；其核心归约（§3–§6）不依赖 `TrilogRankLaw`，而依赖 [Goel] 的 `thm:main-gpc` + `cor:ext-indep`。

---

## 9. 参考文献

1. **D. Goel**, *Grothendieck's (1966) Period Conjecture Holds for Mixed Tate Motives over Every Number Field*, v3, 2026-12-22. GitHub: `david44hello/paper_grothendieck-period-conjecture-mixed-tate-motives`, Hexagon `2612.01575`, Zenodo DOI `10.5281/zenodo.25549531`. 本文引用：`thm:main-gpc`、`cor:ext-indep`、`lem:structure-hc`(3)、`lem:weight-ge2-bl`（及其证明第 2、4 步）。
2. **OpenAI**, *Monodromy and algebraic relations among periods*, 2026-12-11, `openai/math` preprint; 本文经 [Goel] 的输入 (P1)/(R1) 使用其 Theorem 7.3（周期轨道界）。
3. **OpenAI**, *Algebraic independence of odd zeta values*, 2026-12-11, `openai/math` preprint; 本文经 [Goel] 的输入 (R1) 使用。
4. **Kupers–Rudenko–Sierra**, motivic Lie coalgebra universality preprints (2026)，[Goel] 的输入 (M1)。
5. **P. Deligne and A. B. Goncharov**, *Groupes fondamentaux motiviques de Tate mixte*, Ann. Sci. ÉNS (4) 38 (2005), 1–56. （混合 Tate 范畴、Ext¹ 与周期的标准识别。）
6. **D. Quillen**, *Higher algebraic K-theory I*, LNM 341 (1973), 85–147；*Higher algebraic K-theory*, ICM 1970. （Quillen \(K\)-理论对过滤余极限与 transfer。）
7. **A. Borel**, *Stable real cohomology of arithmetic groups*, Ann. Sci. ÉNS (4) 7 (1974), 235–272；以及 Borel 的 \(K\)-群秩计算（[Goel] 引作 [Bor74, Prop. 12.2]）。
8. **B. Mares** et al., *Ramakrishnan's conjecture in degree three, for the Bloch group*, GitHub `maresb/degree-three-ramakrishnan`, commit `d623bac87ea8ef164a1195a90058e0bcf4b571ed`, Palomar `PALOMAR-2026-12-19-000185`, Hexagon 2612.03158.（三度 Bloch 群 Lean 证明，用于对照。）
9. **A. B. Goncharov**, *The classical trilogarithm, algebraic \(K\)-theory of fields, and Dedekind zeta functions*, Bull. Amer. Math. Soc. (N.S.) 24 (1991), 155–162；**D. Zagier**, *Polylogarithms, Dedekind zeta functions, and the algebraic \(K\)-theory of fields*, in *Functions and Special Functions* (1990).（三次对数调节子与高次 Bloch 群 \(\mathcal B_3\) 的经典比较；本文在 §7.1 仅作识别说明。）
10. **xingxue-ux**, [trilog-rank-degree-five](https://github.com/xingxue-ux/trilog-rank-degree-five) 及 [ramakrishnan-degree-five-lean](https://github.com/xingxue-ux/ramakrishnan-degree-five-lean)（前期的精确计算、条件接口与 Lean 代数核验；与本证明的关系见 §8）。

---

## 附：核对清单

| 步骤 | 结论 | 引用/来源 |
|---|---|---|
| (A) | \(z_{n,F}\) 在 \(H^1_{\mathrm{mot}}(F,\mathbb Q(n))\) 上单射、非零元素代表元超越于 \(\overline{\mathbb Q}(\pi)\) | [Goel, `cor:ext-indep`] + \(\mathbb Q(n)\subset\overline{\mathbb Q}(\pi)\) |
| (B) | \(F_0=F(i)\) 上 \(K_{2n-1}(F_0)_Q\cong H^1_{\mathrm{mot}}(F_0,\mathbb Q(n))\) | [Goel, `lem:weight-ge2-bl` 证明第 2、4 步] + Borel/Bloch–Lichtenbaum |
| (C) | 任意数域 \(F\) 上 \(\varphi_{n,F}\) 单射 | 交换图 + Quillen transfer + [Goel, `lem:structure-hc`(3)] |
| (D) | \(z\circ\varphi\) 是 Beilinson 调节子（固定嵌入） | [DG05], [Goel]（标准识别） |
| (E) | 任意代数扩张上的单射性与超越性 | Quillen \(K\)-理论过滤余极限 + 数域情形 |
| (F) | 五度情形即 \(n=3\) | \(2n-1=5\) |
