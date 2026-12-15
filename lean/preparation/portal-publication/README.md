# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s question on the existence of a planar line-size sequence growth limit

## Original statement

    Does the sequence $\log f(n)/\sqrt n$ converge to a finite real limit as $n\to\infty$? Here $\log$ denotes the natural logarithm.

## Source or original work

    Paul Erdős, On the combinatorial problems which I would most like to see solved. Combinatorica 1 (1981), 25–42. Section VI, printed page 35, item 2, displayed limit after equation (2).

## Definitions and assumptions

    For a set of $n$ distinct points in $\mathbb{R}^2$, take all distinct affine lines that contain at least two of these points. Record the number of points on each line and sort the resulting list by size, retaining repeated sizes. Let $f(n)$ be the number of different lists realized as the point set varies.

## Source attribution

Authors: Paul Erdős

Location: Section VI, item 2, display beginning “If (2) is correct one should try to prove that”, printed page 35, archive PDF page 12. This entry asks whether the limit exists.

Erdős asked for both existence and value. Szemerédi and Trotter supplied the counting upper bound.

Previous manuscript commit: `78d85a2df96afff7654e14e57bcaa62700d51f2d`

## 中文题名

埃尔德什关于平面直线点数序列增长极限是否存在的问题

## 中文题面

当 $n\to\infty$ 时，序列 $\log f(n)/\sqrt n$ 是否收敛到一个有限实数？这里 $\log$ 为自然对数。

## 中文假设

取 $\mathbb{R}^2$ 中任意 $n$ 个互不相同的点。收集经过其中至少两个点的所有不同仿射直线，记录每条直线上这些点的个数，并按大小排序，保留重复值。让点集变化，用 $f(n)$ 表示所得不同列表的数量。

## 中文来源说明

保罗·埃尔德什，《我最希望看到解决的组合数学问题》，Combinatorica 第 1 卷（1981），第 25–42 页。第 VI 节，印刷第 35 页，第 2 项式（2）之后所列极限。

## Mathematical value

Convergence would identify a single leading exponential rate for the original count over all determined lines.

## 中文价值说明

若极限存在，取全部确定直线所得的计数有一个统一的主指数增长率。
