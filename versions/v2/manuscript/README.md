# Comparing mean subtree and connected-set orders

Build `note.tex` with `tectonic note.tex` (Tectonic 0.17.0) or run `pdflatex note.tex` twice. Latin Modern, AMS math, booktabs, geometry, hyperref and xurl are used. The bibliography is in `note.tex`.

Run `python3 verify.py` (Python 3.10 or newer, standard library only). It checks the four moment polynomials and the sign threshold for the scaled family, evaluates the linear coefficient of the mean gap, and checks exact moments and gaps for the 4,641- and 6,003-vertex graphs. The final line is `ALL_CHECKS_OK`.

For the 6,003-vertex graph, the Lean links in the note give connectivity, the support and tree-choice bijections, moment transport, exact moments, the exact gap and the counterexample to the universal comparison. The one-cycle comparison, the scaled-family result and the 4,641-vertex witness have written proofs in `note.tex`.

The note is licensed under CC BY 4.0. See `metadata.json` for creator and bibliographic details.
