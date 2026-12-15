# An exponential lower bound for the number of faces of centrally symmetric polytopes

**Peiwei Wu and Qian Peng** · December 15, 2026 · Version 1.1.0

Correspondence to [Qian Peng](mailto:qianpeng@student.unimelb.edu.au)

[Manuscript](main.pdf) · [LaTeX source](main.tex) · [Exact verifier](verify/verify.py) · [Citation](CITATION.cff)

Every centrally symmetric convex polytope $P$ of dimension $d \ge 1$ has more than $(107/50)^d$ nonempty faces, including $P$ itself. This answers [Linial’s fixed-base question](https://gilkalai.wordpress.com/2021/01/10/open-problem-session-of-huji-combsem-problem-5-gil-kalai-the-3%E1%B5%88-problem/) with base $2.14$. Kalai’s conjectured bound of $3^d$ remains open.

## Gaussian face entropy

Translate the center $c$ of $P$ to the origin and project a standard Gaussian onto $Q=L(P-c)$. Record the face containing the projection in its relative interior. A symmetric positive definite map $L$ can be chosen so that the mean derivative of projection is half the identity. In every such balanced position the face entropy exceeds $3807d/5000$ in natural units.

Transport into each projection cell connects this entropy to the eigenvalues of a contraction. Conditional Gaussian integration by parts gives two positive semidefinite matrices. A comparison of Hermite energies at four scales then gives the bound. The appendix contains all rational data needed to check the comparison.

## Reproducing the calculation

From the repository root, run

```sh
python3 verify/verify.py
```

The program uses only the Python standard library. It checks the two positive definite multipliers, 165 endpoint matrices at 55 knots, 9,000 even degrees through 18,000, the constants in the tail estimate, and the final Taylor comparison. Successful execution ends with `Logarithmic rate 3807/5000 gives base greater than 107/50.`

Sections 2–5 prove the analytic reduction. Section 6 proves why the finite calculations suffice on the full eigenvalue interval and for all higher degrees. The verifier checks the arithmetic in these arguments. No numerical optimizer is required.

To build the PDF from the self-contained source, run

```sh
tectonic main.tex
```
