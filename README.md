# Survival and moments in critical Derrida-Retaux recursions

Zenodo: [doi:10.5281/zenodo.24199729](https://doi.org/10.5281/zenodo.24199729) (all versions).

Yitzchak Shmalo, The Hebrew University of Jerusalem.

The Derrida-Retaux recursion X_{n+1} = (X_n^(1) + ... + X_n^(m) - 1)^+ with
m >= 2 independent copies, in the critical case
(m-1) E[X_0 m^{X_0}] = E[m^{X_0}] < infinity. Write q_n = P(X_n > 0).

If q_n ~ A n^{-b} with A > 0 and b > 1, the law of X_n given X_n > 0
converges to a geometric law, with convergence of every positive moment and
of exponential moments below m. In the critical setting the survival
conjecture q_n ~ 4/((m-1)^2 n^2) of X. Chen, B. Derrida, Y. Hu, M. Lifshits
and Z. Shi ("A max-type recursive model: some properties and open
questions", arXiv:1705.04787, Conjectures 1-4) is therefore equivalent to
their first-moment conjecture and to their full positive-moment conjecture.
Combined with the sparse critical law of
https://github.com/yspennstate/derrida-retaux-survival-constant, the moment
asymptotics fail for every positive order under criticality alone. The
version with a finite third tilted moment, E[X_0^3 m^{X_0}] < infinity,
remains open.

- [`main.pdf`](main.pdf) - the paper (10 pages)
- `main.tex` - LaTeX source (amsart)
