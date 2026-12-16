# Odd secants of q + 2 points in a finite projective plane

[Download the paper](Odd-secants.pdf) · [Main Lean theorem](../OddStandard.lean#L16)

The seven-page PDF is the original [research draft](https://github.com/Alswek123/no-three-in-line-ordered-sweeps/tree/159b55602eab75e31294a6e272cabe76f66fda0d/followup/arcs/odd) of 15 December 2026. Its link to the extended Lean proofs points to that project's history.

Run the following commands in this directory with Tectonic and Python with the pypdf and reportlab packages installed. The second command adds running heads and page numbers and leaves the archived PDF untouched.

~~~sh
tectonic paper.tex
python art.py paper.pdf Rebuilt.pdf
~~~

To compile the text alone with standard page numbers, use `tectonic articlebody.tex`. Fonts, metadata and layout can vary with the TeX installation. The Lean verification is independent of these typesetting tools.
