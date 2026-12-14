# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Sidon conjecture on near-quadratic growth of an infinite sequence

## Original statement

    Does there exist one infinite $B_2$ sequence in Erdős's printed sense such that for every real $\varepsilon>0$ there is a nonnegative integer $k_0(\varepsilon)$ with
    $$
    a_k<k^{2+\varepsilon}
    $$
    for every positive integer $k>k_0(\varepsilon)$?

## Source or original work

    Paul Erdős, A Survey of Problems in Combinatorial Number Theory (1980), printed p. 98 (PDF p. 10). Opening definition and the sentence beginning “We both conjectured”.

## Definitions and assumptions

    Use the definition on printed page 98. The sequence consists of positive integers with $1\le a_1<a_2<\cdots$. All sums of at most two distinct terms must be different for different choices of terms. Thus the sums $a_i+a_j$ with $i<j$ are pairwise distinct and none equals a single term. The empty sum, if included, is zero.

## Source attribution

Authors: Paul Erdős, Simon Sidon

Location: Printed p. 98 (PDF p. 10). Opening definition and the sentence beginning “We both conjectured”.

Erdős explicitly reports the joint conjecture with Simon Sidon. The 1956 and 1973 print sources supply earlier formulations. Ruzsa attained a smaller exponent in the counting formulation, and Cilleruelo reached that exponent constructively.

Previous manuscript commit: `a5b0ba1076566e5c917c4e35350921b9f785c0ec`

## 中文题名

Erdős–Sidon 无限序列近二次增长猜想

## 中文题面

是否存在一条符合 Erdős 印刷原文定义的无限 $B_2$ 序列，使得对每个实数 $\varepsilon>0$，都存在非负整数 $k_0(\varepsilon)$，且每个满足 $k>k_0(\varepsilon)$ 的正整数 $k$ 都有
$$
a_k<k^{2+\varepsilon}?
$$

## 中文假设

采用印刷第 98 页的定义。数列由正整数组成，且 $1\le a_1<a_2<\cdots$。每种至多选取两个不同项的取法都须给出不同的和。因此，$i<j$ 时的 $a_i+a_j$ 两两不同，且均不等于任何单项。空和若计入，其值为零。

## 中文来源说明

Paul Erdős，《A Survey of Problems in Combinatorial Number Theory》（1980），印刷第 98 页（PDF 第 10 页）。页首定义与以“We both conjectured”开头的句子。

## Mathematical value

A fixed proposition captures the uniform choice of sequence, every positive tolerance, and the printed convention on sums of distinct terms.

## 中文价值说明

固定同一序列、所有正误差与原刊互异项求和约定，任何证明或否证都直接回答该猜想。
