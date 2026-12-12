# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bóna–Maga–Richey’s extremal question on the limiting frequency of ones when forbidding a binary word

## Original statement

    For each nonempty binary word $w$ and each integer $n\ge 1$, let $\Omega_n^w$ be the set of length-$n$ binary words that do not contain $w$ as a contiguous factor. Write $|v|_1$ for the number of ones in $v$ and set
    $$
    \rho_n^w=\frac{\sum_{v\in\Omega_n^w}|v|_1}{n|\Omega_n^w|}.
    $$
    Let $\rho^w$ denote the limit of $\rho_n^w$ as $n\to\infty$ when it exists.
    
    For every integer $k\ge 1$, let $u_k=10^{k-1}$ and let $\operatorname{rev}(u_k)$ be its reversal. Do the limits $\rho^w$ exist for every $w\in\{0,1\}^k$, with both inequalities
    $$
    \rho^w\le\rho^{u_k}\qquad\text{and}\qquad\rho^w\le\rho^{\operatorname{rev}(u_k)}.
    $$
    holding for every such $w$?

## Source or original work

    Miklós Bóna, Balázs Maga, and Jacob Richey, Letter frequency in shifts of finite type with one forbidden word, arXiv 2606.06655 version two, 2026. The opening sentence of Section Five dot Three is on printed and PDF page nineteen. The avoidance and frequency definitions are on pages three and four.

## Definitions and assumptions

    Both $k$ and $n$ are positive integers. The alphabet is $\{0,1\}$, and the comparison includes every binary word of length $k$, including constant words.

## Source attribution

Authors: Miklós Bóna, Balázs Maga, Jacob Richey

Location: Opening sentence of Section Five dot Three on printed and PDF page nineteen of arXiv 2606.06655 version two.

Registration kind: `written-result`

Miklós Bóna, Balázs Maga and Jacob Richey pose the comparison and establish reversal symmetry. Their Example Two dot Ten and Fact Three dot One, together with bit complementation, imply a counterexample at length two. Forbidding two zeros gives a limiting frequency above one half, while both proposed words give one half. TrureTuring formally refutes the full assertion at length one by comparing the limits for forbidding one and forbidding zero.

Previous manuscript commit: `8527adbd5d76859e9d0e55ce0e1eb7bb95e0d094`

## 中文题面

对每个非空二进制词 $w$ 和每个整数 $n\ge 1$，令 $\Omega_n^w$ 为所有不含连续因子 $w$ 的长度为 $n$ 的二进制词所成的集合。记 $|v|_1$ 为词 $v$ 中 $1$ 的个数，并令
$$
\rho_n^w=\frac{\sum_{v\in\Omega_n^w}|v|_1}{n|\Omega_n^w|}.
$$
若 $\rho_n^w$ 在 $n\to\infty$ 时收敛，记其极限为 $\rho^w$。

对每个整数 $k\ge 1$，令 $u_k=10^{k-1}$，并记其反转为 $\operatorname{rev}(u_k)$。是否对每个 $w\in\{0,1\}^k$，极限 $\rho^w$ 都存在，且以下两个不等式同时成立？
$$
\rho^w\le\rho^{u_k}\qquad\text{且}\qquad\rho^w\le\rho^{\operatorname{rev}(u_k)}.
$$

## 中文来源说明

Miklós Bóna、Balázs Maga 和 Jacob Richey，《Letter frequency in shifts of finite type with one forbidden word》，arXiv 2606.06655 第二版，二〇二六年。原提问见印刷页及 PDF 第十九页第五节第三小节首句，避词与频率定义见第三至四页。
