# Local Leakage Resilience of Shamir's Secret Sharing

**A research project by Cheng Zhang, Xin Wang, and Xiangliang Kong.**

This repository collects our work on the local leakage resilience of Shamir's secret sharing and related linear secret sharing schemes. We study whether a secret remains statistically hidden when an adversary learns a small amount of information from every share, and how this security depends on the reconstruction threshold, the underlying field, and the algebraic structure of the scheme.

The project connects information-theoretic cryptography with coding theory, Fourier analysis, and additive combinatorics. It currently contains two manuscripts, with further work and revisions to be added as the project develops.

## Research problem

In an $(n,t)$-threshold secret sharing scheme, any $t$ shares determine the secret, while any fewer than $t$ complete shares reveal no information about it. Local leakage asks what happens when partial information is available from **all** shares.

For a secret $s\in\mathbb F_p$, let $\operatorname{Share}(s)=(S_1,\ldots,S_n)$ be its randomized sharing. Given arbitrary functions $f_i:\mathbb F_p\to\{0,1\}$, the adversary observes

$$
\operatorname{Leak}_f(s)=\bigl(f_1(S_1),\ldots,f_n(S_n)\bigr).
$$

The functions are fixed before the shares are sampled and may be biased. Security requires the joint leakage distributions for any two secrets to have small statistical distance:

$$
\operatorname{SD}\!\left(\operatorname{Leak}_f(s),\operatorname{Leak}_f(s')\right)
\le \varepsilon_n.
$$

Our focus is **arbitrary one-bit local leakage over prime fields**, with exponentially small error $\varepsilon_n=\exp(-\Omega(n))$. Here, the **reconstruction rate** is $t/n$.

## Manuscripts

Both manuscripts study arbitrary one-bit local leakage. The table summarizes their scope; precise assumptions and the status of each work are given below.

| Work | Schemes covered | Reconstruction rate | Prime-field regime |
| --- | --- | --- | --- |
| [Improved threshold bound][threshold-pdf] | Linear MDS-based secret sharing, including Shamir's scheme | $t/n\ge 0.56$ suffices; the sharper boundary is described below | $p\ge n$ and $\log p=o(n)$ |
| [Any positive reconstruction rate][positive-rate-pdf] (preliminary draft) | Shamir's scheme, through mixing on affine generalized Reed–Solomon codes | $t/n\ge c$ for every fixed $c>0$ | All primes $p>n$ |

### 1. Improved Threshold Bound for the Local Leakage Resilience of Shamir's Secret Sharing Scheme

**Cheng Zhang, Xin Wang, and Xiangliang Kong** · [Read the manuscript][threshold-pdf]

This work develops a refined Fourier-analytic framework for arbitrary one-bit local leakage. Its threshold is

$$
\tau_\star=\frac{2}{2+\log_2 3}\approx 0.55789.
$$

For every fixed $\delta>0$, the analysis gives exponentially small leakage error when

$$
\frac{t}{n}\ge\tau_\star+\delta,
$$

over prime fields satisfying $p\ge n$ and $\log p=o(n)$, for all sufficiently large $n$. In particular, $t\ge 0.56n$ is a convenient sufficient condition.

The argument applies to secret sharing schemes defined by linear $[n+1,t]$ MDS codes, where the secret and the $n$ shares correspond to the code coordinates. Its main ingredients are:

- Normalization of arbitrary, possibly biased leakage functions and orthonormal expansion under their product marginal distribution.
- Uniform Fourier-moment estimates and weighted Hölder inequalities.
- Bounds on Fourier support layers obtained from the dual-code structure, the MDS property, and a restricted Johnson bound.

### 2. Shamir's Secret Sharing Is Locally Leakage Resilient at Any Positive Reconstruction Rate

**Cheng Zhang, Xin Wang, and Xiangliang Kong** · [Read the manuscript][positive-rate-pdf]

**Status: preliminary draft presenting a proof outline.** A revised version with complete proofs and detailed explanations is in preparation.

The draft states the following result: for every fixed $0<c\le1$, there are constants $n_0(c)$ and $\nu(c)>0$ such that, whenever $n\ge n_0(c)$ and $cn\le t\le n$, Shamir's scheme over every prime field with $p>n$ satisfies

$$
\operatorname{SD}\!\left(f(\operatorname{Share}(s)),f(U)\right)
\le \exp(-\nu(c)n),
\qquad U\sim\operatorname{Unif}(\mathbb F_p^n).
$$

The statement holds for arbitrary distinct nonzero evaluation points, arbitrary one-bit leakage functions, and every secret $s$. It implies a bound of $2\exp(-\nu(c)n)$ between the leakage distributions of any two secrets. The comparison distribution $f(U)$ has independent coordinates with the same individual leakage marginals; these bits need not be unbiased.

The proof approach combines:

- **Structured approximation:** Gowers norms and periodic inverse theorems reduce arbitrary leakage to periodic nilsequences.
- **Recovery of ordinary polynomial phases:** cube constructions, frequency tests, and dual GRS list recovery identify the highest-degree structure compatible with a large product correlation.
- **Induction on degree:** rank estimates, list recovery for rational functions with small denominators, and one-bit Fourier contraction control the recovered phases and reduce to lower-degree mixing.

A central feature is a mixing exponent that depends only on the code-rate lower bound and the nilsequence degree, while the required length threshold may depend on the readout complexity.

### How the two works fit together

The first manuscript develops a quantitative Fourier-analytic method with general linear MDS applicability. The second pursues arbitrary fixed positive reconstruction rates using the additional polynomial structure of Shamir and generalized Reed–Solomon codes. Together, they examine how analytic estimates and code structure determine local leakage resilience.

## Reading the project

- For the leakage model, normalization, and Fourier-support analysis, start with the **improved threshold bound** manuscript.
- For the arbitrary-positive-rate statement and the higher-order approach, start with the introduction and main-technique overview of the **positive reconstruction rate** draft.
- Each manuscript contains its own definitions, assumptions, proofs or proof outline, and references. Consult the particular version being cited for its precise scope.

## Ongoing work and updates

This repository will also host subsequent work from this research project. New manuscripts, revised proofs, and supplementary notes will be added as they become available, with corresponding updates to this overview.

Comments, questions, and corrections are welcome through the repository's issue tracker.

## Citation

If you use results or ideas from this project, please cite the relevant manuscript and identify the version consulted. Suggested BibTeX entries for the current manuscripts are:

```bibtex
@misc{zhang2026improvedthreshold,
  author = {Cheng Zhang and Xin Wang and Xiangliang Kong},
  title  = {Improved Threshold Bound for the Local Leakage Resilience
            of {Shamir}'s Secret Sharing Scheme},
  year   = {2026},
  note   = {Manuscript},
  url    = {https://github.com/rongxlkong-jpg/Local-Leakage-Resilience-of-Shamir-s-Secret-Sharing-Scheme-/blob/main/Improved_Threshold__Bound_for_the_Local_Leakage_Resilience_of_Shamir_s_Secret_Sharing_Scheme.pdf}
}

@misc{zhang2026anypositiverate,
  author = {Cheng Zhang and Xin Wang and Xiangliang Kong},
  title  = {{Shamir}'s Secret Sharing Is Locally Leakage Resilient
            at Any Positive Reconstruction Rate},
  year   = {2026},
  note   = {Preliminary draft},
  url    = {https://github.com/rongxlkong-jpg/Local-Leakage-Resilience-of-Shamir-s-Secret-Sharing-Scheme-/blob/main/Shamir%E2%80%99s%20Secret%20Sharing%20Is%20Locally%20Leakage%20Resilient%20at%20Any%20Positive%20Reconstruction%20Rate.pdf}
}
```

[threshold-pdf]: ./Improved_Threshold__Bound_for_the_Local_Leakage_Resilience_of_Shamir_s_Secret_Sharing_Scheme.pdf
[positive-rate-pdf]: ./Shamir%E2%80%99s%20Secret%20Sharing%20Is%20Locally%20Leakage%20Resilient%20at%20Any%20Positive%20Reconstruction%20Rate.pdf
