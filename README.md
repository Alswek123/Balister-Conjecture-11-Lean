# Balister–Bollobás–Füredi–Thompson Conjecture 11 in Lean 4

[Zenodo DOI 10.5281/zenodo.25289402](https://doi.org/10.5281/zenodo.25289402) · [Citation and reuse](#citation-and-reuse)

[Main theorem](OddStandard.lean#L16) · [Seven-page paper](paper/Odd-secants.pdf) · [Reproduce the proof](#reproduce-the-proof) · [Kernel replay](audit/replay.txt) · [中文导读](README.zh-CN.md)

For every odd prime power $q$, the minimum size of the symmetric difference of $q+2$ distinct lines of the projective plane $\mathrm{PG}(2,q)$ is

$$
\boxed{f(q+2)=2q-2}.
$$

This is [Conjecture 11, page 6](https://arxiv.org/pdf/1303.4117#page=6) in [*Minimal symmetric differences of lines in projective planes*](https://arxiv.org/abs/1303.4117) by Paul Balister, Béla Bollobás, Zoltán Füredi and John Thompson. Equivalently, among $q+2$ points the least number of lines meeting the set in an odd number of points is $2q-2$. A line meeting just one chosen point counts.

*OpenAI Codex developed the argument and checks in a user-directed investigation. Independent review remains open. No acceptance or priority is claimed.*

## What Lean checks

The statement of **OddSecants.BBFT11_projective** uses only Lean and Mathlib definitions. The field $F$ is finite of odd cardinality, and $V$ has dimension three over $F$. Points are members of Mathlib's projective space. A line consists of the points contained in a two-dimensional subspace. The conclusion uses **IsLeast**, so it asserts both a universal lower bound and an example attaining it.

| Part | Formal statement or proof |
| --- | --- |
| Lower bound on odd secants | [projective_lower](OddProjectiveLower.lean#L62) |
| An example attaining the bound | [example_exact and odd_secants_minimum](OddSharp.lean#L44) |
| Point–line duality | [duality](OddDual.lean#L55) |
| Minimum for symmetric differences | [BBFT11](OddSecants.lean#L17) |
| Formulation in Mathlib's projective space | [BBFT11_projective](OddStandard.lean#L16) |

The proof uses interpolation of pairs of plane forms. At ordinary crossings the tangent functions on the two lines differ by a sign. Squaring removes the sign, while a denominator permits poles at multiple points. A dimension bound and a determinant argument reduce a putative counterexample to low degree. The final contradiction uses the signs at ordinary crossings. See [the paper](paper/Odd-secants.pdf) for the details.

## Reproduce the proof

Install [Lean with elan](https://lean-lang.org/install/), Git and Python 3.10 or later. The project selects Lean 4.19.0 and Mathlib v4.19.0. From a fresh clone run

~~~sh
git clone https://github.com/Alswek123/Balister-Conjecture-11-Lean.git
cd Balister-Conjecture-11-Lean
lake update
lake exe cache get
lake env python -B -S verify.py
~~~

On systems where Python is named `python3`, substitute that command. The verification script needs only the Python standard library. For an ordinary build without the replay step, use `lake build` after fetching the dependencies. With the matching compiler on PATH and compiled Mathlib and its dependencies on LEAN_PATH, `python -B -S verify.py` suffices.

[verify.py](verify.py) copies all 31 proof modules into a temporary directory and recompiles them. [KernelReview.lean](KernelReview.lean) then imports the library dependencies into a fresh environment and replays the local proof terms. It is an audit executable, separate from the theorem.

The [recorded run](audit/replay.txt) replayed 709 declarations, skipped 105 unsafe or partial compiler auxiliaries, and checked the axioms of 31 named theorems. The only reported axioms were `propext`, `Classical.choice` and `Quot.sound`. The final line should read

~~~text
PASS kernel replay of BBFT Conjecture 11, including sharpness
~~~

### Single-file version

To read or check the proof as one module importing only Mathlib, choose an unused filename and run

~~~sh
python -B -S single.py BBFT11.lean
lake env lean -j 1 -s 16384 "-DElab.async=false" BBFT11.lean
~~~

The options use one worker and disable parallel elaboration to limit memory usage. The generated module ends with a check of the main theorem and its axiom report. Its SHA-256 with LF line endings is `860e8f5c9c612d9c92afccdb8fb6dd17d5515de80705d76493f776196e5623f0`.

## Scope and provenance

This standalone repository contains the proof of the minimum in Conjecture 11. The [paper](paper/Odd-secants.pdf) also discusses the classification of equality cases and a collinear-triples corollary. Their additional Lean sources and replay logs are in the [extended project](https://github.com/Alswek123/no-three-in-line-ordered-sweeps/tree/159b55602eab75e31294a6e272cabe76f66fda0d/followup/arcs/odd/lean#full-proof-including-equality-in-all-odd-orders). They are not dependencies of this proof.

The 31 proof modules and the paper come from [the original public snapshot](https://github.com/Alswek123/no-three-in-line-ordered-sweeps/tree/159b55602eab75e31294a6e272cabe76f66fda0d/followup/arcs/odd). The Lake project here lists only those 31 modules. [SHA256SUMS](SHA256SUMS) records the files in this repository. See [paper/](paper/) for the TeX sources.

## Citation and reuse

Alswek123 (2026). *A Lean 4 formalization of Balister–Bollobás–Füredi–Thompson Conjecture 11 on odd secants in finite projective planes* (version 0.1.0) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.25289402](https://doi.org/10.5281/zenodo.25289402)

The [archived version](https://zenodo.org/records/25289402) preserves [commit ee561ad](https://github.com/Alswek123/Balister-Conjecture-11-Lean/tree/ee561ad895cc749f9c4507770f8bde93a85a9c74) and the [single-file proof](https://zenodo.org/records/25289402/files/BBFT11.lean?download=1). Use the version DOI above for this exact proof. The [DOI for all versions](https://doi.org/10.5281/zenodo.25289401) points to the latest archive. The [citation file](CITATION.cff) describes version 0.1.0.

For this version, the original Lean and Python sources and build configuration use [0BSD](https://opensource.org/license/0bsd). The research draft, TeX sources and documentation use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). External dependencies retain their own licenses.
