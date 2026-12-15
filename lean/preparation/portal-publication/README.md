# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s question on the existence of a planar line-size sequence growth limit

## Original statement

    Suppose there are positive real constants $c_3$ and $c_4$ and a threshold $N\in\mathbb{N}$ such that $\exp(c_3\sqrt n)<f(n)<\exp(c_4\sqrt n)$ for every natural number $n\ge N$. Does there then exist a finite real number $c$ such that $\lim_{n\to\infty}\frac{\log f(n)}{\sqrt n}=c$? Here $\log$ denotes the natural logarithm.

## Source or original work

    Paul Erdős, On the combinatorial problems which I would most like to see solved. Combinatorica 1 (1981), 25–42. Section VI, item 2, printed page 35, equation (2) and the conditional limit question that follows.

## Definitions and assumptions

    For a set of $n$ distinct points in $\mathbb{R}^2$, take all distinct affine lines that contain at least two of these points. Record the number of points on each line and sort the resulting list by size, retaining repeated sizes. Let $f(n)$ be the number of different lists realized as the point set varies.

## Source attribution

Authors: Paul Erdős

Location: Section VI, item 2, equation (2) and the limit introduced by “If (2) is correct one should try to prove that”, printed page 35, archive PDF page 12. The question here is the existence of the limit under equation (2).

Erdős asked whether the limit exists under the two-sided bound in equation (2) and separately asked for its value. He described the lower bound as easy. Szemerédi and Trotter are cited for the exponential upper bound for the count of line-size profiles from planar point sets.

Previous manuscript commit: `0efbf013e143d74db26a9db932efd55f2a86990b`

## 中文题名

埃尔德什关于平面直线点数序列增长极限是否存在的问题

## 中文题面

假设存在正实常数 $c_3$、$c_4$ 和自然数 $N$，使得每个满足 $n\ge N$ 的自然数 $n$ 都有 $\exp(c_3\sqrt n)<f(n)<\exp(c_4\sqrt n)$。在此前提下，是否存在有限实数 $c$，使得 $\lim_{n\to\infty}\frac{\log f(n)}{\sqrt n}=c$？这里 $\log$ 为自然对数。

## 中文假设

取 $\mathbb{R}^2$ 中任意 $n$ 个互不相同的点。收集经过其中至少两个点的所有不同仿射直线，记录每条直线上这些点的个数，并按大小排序，保留重复值。让点集变化，用 $f(n)$ 表示所得不同列表的数量。

## 中文来源说明

保罗·埃尔德什，《我最希望看到解决的组合数学问题》，Combinatorica 第 1 卷（1981），第 25–42 页。第 VI 节第 2 项，期刊第 35 页式（2）及随后的条件极限问题。

## Mathematical value

Convergence would identify a single leading exponential rate for the original count over all determined lines.

## 中文价值说明

若极限存在，取全部确定直线所得的计数有一个统一的主指数增长率。
