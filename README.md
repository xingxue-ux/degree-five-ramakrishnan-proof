# degree-five-ramakrishnan-proof

**五度 Ramakrishnan 猜想的证明（以及所有奇数度情形）**
*Degree-five Ramakrishnan, and all odd degrees, from the mixed Tate period conjecture*

本仓库给出一份完整的论文级证明：对任意**代数扩张** \(K/\mathbb Q\) 与任意嵌入 \(\sigma:K\hookrightarrow\mathbb C\)，Beilinson 调节子在 \(K\) 的有理 \(K_5\) 上单射，且每个非零类的调节子代表元都超越于 \(\overline{\mathbb Q}(\pi)\)。取 \(n=3\) 即五度 Ramakrishnan；同一论证覆盖所有奇数度 \(2n-1\)。

- 论文全文：[`paper/degree-five-ramakrishnan.md`](paper/degree-five-ramakrishnan.md)

## 定理（详见论文 §1.2 与 §6）

**定理 B.** 设 \(n\ge1\)，\(K/\mathbb Q\) 为任意代数扩张（不一定有限），\(\sigma:K\hookrightarrow\mathbb C\) 为嵌入。则
\[
r_{2n-1,\sigma}:K_{2n-1}(K)\otimes\mathbb Q\longrightarrow \mathbb C/\mathbb Q(n),\qquad \mathbb Q(n):=(2\pi i)^n\mathbb Q,
\]
是单射；并且对任意非零类，其调节子的任一代表元都超越于 \(\overline{\mathbb Q}(\pi)\)。

**推论 C（五度 Ramakrishnan）.** 取 \(n=3\)（\(2n-1=5\)）：
\[
K_5(K)\otimes\mathbb Q\longrightarrow \mathbb C/(2\pi i)^3\mathbb Q
\]
对每个代数扩张 \(K/\mathbb Q\) 与每个嵌入 \(\sigma\) 单射。

## 证明路线（论文 §3–§6）

1. **数域上的周期单射性（§3）.** 由 [Goel, `cor:ext-indep`]（独立扩张周期的联合代数独立）的单元素情形：\(0\ne x\in H^1_{\mathrm{mot}}(F,\mathbb Q(n))\) 的周期 \(z(x)\) 超越于 \(\overline{\mathbb Q}(\pi)\)，故不属于 \(\mathbb Q(n)=(2\pi i)^n\mathbb Q\subset\overline{\mathbb Q}(\pi)\)；因此 \(z_{n,F}:H^1_{\mathrm{mot}}(F,\mathbb Q(n))\to\mathbb C/\mathbb Q(n)\) 单射，且所有代表元超越。
2. **\(K\)-理论识别（§4）.** 取 \(F_0=F(i)\)。Goel 的 `lem:weight-ge2-bl` 证明中的 Bloch–Lichtenbaum/Quillen 谱序列与 Borel 计算给出
   \(K_{2n-1}(F_0)\otimes\mathbb Q\cong H^1_{\mathrm{mot}}(F_0,\mathbb Q(n))\)。
   用 Quillen transfer 证明限制 \(K_{2n-1}(F)\otimes\mathbb Q\to K_{2n-1}(F_0)\otimes\mathbb Q\) 单射，以及 Goel `lem:structure-hc`(3) 的限制单射，交换图给出任意数域上的自然映射 \(\varphi_{n,F}:K_{2n-1}(F)\otimes\mathbb Q\to H^1_{\mathrm{mot}}(F,\mathbb Q(n))\) 单射。
3. **调节子识别（§5）.** \(z_{n,F}\circ\varphi_{n,F}\) 是固定嵌入下的 Beilinson 调节子（标准混合 Tate 识别 [DG05]；非零有理规范化不影响单射性）。
4. **到任意代数扩张（§6）.** Quillen \(K\)-理论对过滤余极限连续：任何 \(K_{2n-1}(K)\otimes\mathbb Q\) 中的类来自某个数域 \(F\subset K\)。若其调节子在 \(\sigma\) 下为零，则在 \(F\) 上为零，由数域情形得该类为零。由此得定理 B/C。

## 依赖与诚实状态（请先读论文 §7.2）

- 证明的**关键外部输入是 D. Goel 的 2026-12-22 预印本** *Grothendieck's (1966) Period Conjecture Holds for Mixed Tate Motives over Every Number Field*（Hexagon 2612.01575，Zenodo DOI 10.5281/zenodo.25549531；GitHub `david44hello/paper_grothendieck-period-conjecture-mixed-tate-motives`）中的 Theorem `thm:main-gpc` 与 Corollary `cor:ext-indep`，以及其证明中的 `lem:structure-hc`(3)、`lem:weight-ge2-bl`。该预印本本身建立在 Kupers–Rudenko–Sierra 的动机普遍性预印本、OpenAI 的 *Monodromy and algebraic relations among periods* 与 *Algebraic independence of odd zeta values*（均 2026-12-11）之上。
- **Goel 的主定理没有被 Lean 形式化**：其仓库 README 明确说明 Lean 伴随只核验了 36 条辅助步骤，所有完整论文级陈述（含 `thm:main-gpc`、`cor:ext-indep`）未按原样形式化。OpenAI 的输入预印本同样未经同行评审与机器完整核验。因此本文是以 Goel 预印本定理为黑箱的严格论文级归约证明；接受该预印本即得到完整证明。
- 本仓库**不含 Lean 证明**；机器核验的前期工作（三次对数张量恒等式、带符号素数族线性无关、条件接口）在另一个仓库 [ramakrishnan-degree-five-lean](https://github.com/xingxue-ux/ramakrishnan-degree-five-lean)。该 Lean 工程不包含本文的完整证明。
- 我们未逐行复核 Goel 的证明与 OpenAI 的输入；我们核对了其定理/推论的精确陈述、所用假设和证明结构，并在论文 §7.2 给出完整依赖清单。若 Goel 的定理成立，本文证明无间隙。

## 相关仓库

- [ramakrishnan-degree-five-lean](https://github.com/xingxue-ux/ramakrishnan-degree-five-lean)：Lean 4 形式化的无条件三次对数张量核与条件性 `TrilogRankLaw` 接口。
- [trilog-rank-degree-five](https://github.com/xingxue-ux/trilog-rank-degree-five)：三次对数的张量秩理论、两个例外秩 1 类与高度 ≤60 完全普查。
- [dilog-independent-families](https://github.com/xingxue-ux/dilog-independent-families)：上一阶段二重对数研究笔记。
- [maresb/degree-three-ramakrishnan](https://github.com/maresb/degree-three-ramakrishnan)：三度 Bloch 群的 Lean 证明（Palomar 核验）。

## 许可证

MIT License，见 [LICENSE](LICENSE)。
