# 奇割线与 Balister 等人的猜想 11

[Zenodo 版本 DOI 10.5281/zenodo.25289402](https://doi.org/10.5281/zenodo.25289402) · [引用与许可](#引用与许可)

[主定理](OddStandard.lean#L16) · [七页论文](paper/Odd-secants.pdf) · [验证记录](audit/replay.txt) · [English](README.md)

在有限射影平面 $\mathrm{PG}(2,q)$ 中选取 $q+2$ 条互不相同的直线。一个点若落在奇数条所选直线上，就计入这些直线的对称差。对每个奇素数幂 $q$，对称差的最小点数为

$$
f(q+2)=2q-2.
$$

这就是 Balister、Bollobás、Füredi 和 Thompson 在[原论文第 6 页](https://arxiv.org/pdf/1303.4117#page=6)提出的猜想 11。用[点线对偶](OddDual.lean#L55)来看，也可以选取 $q+2$ 个点，再数有多少条直线经过奇数个所选点。只经过一个所选点的直线也算。

## 怎样读证明

1. [下界](OddProjectiveLower.lean#L62)的关键在于把所选点对偶成直线。在只有两条直线经过的交点，两条直线上的切线函数相差一个负号，平方后就能相容。允许分母在多重交点处为零，可以用一对齐次多项式做插值。对空间维数和两对多项式的行列式作估计，就把反例归约到次数至多为二的情形。最后再用原来的符号关系导出矛盾。
2. [取到下界的构造](OddSharp.lean#L44)给出恰好有 $2q-2$ 条奇割线的点集。[对偶后的结论](OddSecants.lean#L17)给出直线对称差的最小值。
3. [最终定理](OddStandard.lean#L16)只使用 Lean 和 Mathlib 的定义。它从一个奇数阶有限域及其上的三维向量空间出发，以二维子空间定义射影直线。结论中的 `IsLeast` 同时包含下界和达到该下界的例子。

## 复现

安装 [Lean 和 elan](https://lean-lang.org/install/)、Git 和 Python 3.10 或更新版本。项目使用 Lean 4.19.0 和 Mathlib v4.19.0。

~~~sh
git clone https://github.com/Alswek123/Balister-Conjecture-11-Lean.git
cd Balister-Conjecture-11-Lean
lake update
lake exe cache get
lake env python -B -S verify.py
~~~

如果系统中的 Python 命令名为 `python3`，请相应替换。[验证脚本](verify.py)会在新的临时目录里重新编译 31 个证明模块，再用 [Lean 内核](KernelReview.lean)重放证明。详细步骤和单文件复现方法见[英文说明](README.md#reproduce-the-proof)。

[核验记录](audit/replay.txt)显示，内核重放了 709 个声明，跳过 105 个编译器生成的 unsafe 或 partial 辅助声明。对 31 个指定定理检查公理依赖，只报告了 `propext`、`Classical.choice` 和 `Quot.sound`。成功时最后一行为

~~~text
PASS kernel replay of BBFT Conjecture 11, including sharpness
~~~

本仓库单独提供猜想 11 的最小值证明。[论文](paper/Odd-secants.pdf)还讨论了等号情形的分类和共线三元组的推论，对应的扩展证明与核验记录保留在[原综合仓库](https://github.com/Alswek123/no-three-in-line-ordered-sweeps/tree/159b55602eab75e31294a6e272cabe76f66fda0d/followup/arcs/odd/lean#full-proof-including-equality-in-all-odd-orders)。

*OpenAI Codex 在用户指导下完成了论证与核验。欢迎独立审查，本文不主张已获学术认可或享有优先权。*

## 引用与许可

[Zenodo 归档](https://zenodo.org/records/25289402)保存了[提交 ee561ad](https://github.com/Alswek123/Balister-Conjecture-11-Lean/tree/ee561ad895cc749f9c4507770f8bde93a85a9c74)和可直接核验的[单文件证明](https://zenodo.org/records/25289402/files/BBFT11.lean?download=1)。引用这一版时，请使用 [0.1.0 版 DOI](https://doi.org/10.5281/zenodo.25289402) 或 [CITATION.cff](CITATION.cff)。[全部版本 DOI](https://doi.org/10.5281/zenodo.25289401) 指向最新归档。

本版的 Lean 源码、Python 程序及构建配置采用 [0BSD](https://opensource.org/license/0bsd)。研究稿、TeX 源文件和文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。外部依赖保留各自的许可。
