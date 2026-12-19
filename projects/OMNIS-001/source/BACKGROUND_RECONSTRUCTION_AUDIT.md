# OMNIS-001 — Provisional background reconstruction audit

**Status:** Partial / conditional. This note records what follows from the supplied manuscript and what remains unspecified. It is not a certification of the full perturbation theory.

## 1. Geometry stated in the source

The manuscript specifies
\[
ds^2=-N(w)^2dt^2+\delta_{ij}dx^i dx^j+dw^2,
\qquad N(w)=1+k|w|,\quad k>0,
\]
with a thin brane at \(w=0\), and a \(Z_2\) reflection across the brane. On either open side of the brane, \(N''=0\), and the bulk Riemann tensor vanishes. The induced metric at the brane is
\[
\gamma_{\mu\nu}=\operatorname{diag}(-1,1,1,1).
\]

The coordinate domain used for the one-sided perturbation problem is \(w\geq0\). The full background is obtained by reflection.

## 2. Brane source stated in the source

The brane scalar action is
\[
S_\phi=\int_{w=0}d^4x\sqrt{-\gamma}
\left[-\frac12\gamma^{\mu\nu}\partial_\mu\phi\partial_\nu\phi-V\right],
\]
with
\[
\bar\phi=\sqrt p\,t,\qquad V=-\frac p2.
\]
For the induced Minkowski metric, \((\partial\bar\phi)^2=-p\), and the scalar stress tensor is
\[
S_{\mu\nu}=\partial_\mu\phi\partial_\nu\phi
-\gamma_{\mu\nu}\left(\frac12(\partial\phi)^2+V\right).
\]
Substitution gives
\[
\bar S_{tt}=0,\qquad \bar S_{ij}=p\delta_{ij},\qquad \bar S=3p.
\]
The background scalar equation is satisfied because \(\Box_\gamma\bar\phi=0\) and \(V_{,\phi}=0\) for the stated constant potential.

## 3. Junction-condition consistency check

Using the manuscript's one-sided convention
\[
K_{\mu\nu}=\frac12\partial_w\gamma_{\mu\nu}\quad(w>0),
\qquad [K_{\mu\nu}]=2K^+_{\mu\nu},
\]
the nonzero background component is
\[
K^+_{tt}=-k,\qquad K^+_{ij}=0.
\]
With the stated trace-reversed Israel equation
\[
[K_{\mu\nu}]=-\kappa_5^2
\left(S_{\mu\nu}-\frac13\gamma_{\mu\nu}S\right),
\]
the temporal component gives
\[
-2k=-\kappa_5^2p,
\]
and the spatial components vanish on both sides. Thus the stated relation
\[
p=\frac{2k}{\kappa_5^2}
\]
is algebraically consistent with the stated Israel convention.

This is a check of the junction algebra and conventions as written, not an independent derivation of the junction condition from a specified five-dimensional action.

## 4. Missing input required to close Issue #1

The supplied manuscript does **not** state the five-dimensional gravitational action. In particular, it does not explicitly settle:

- whether the bulk dynamics are exactly Einstein–Hilbert with no bulk cosmological constant;
- the normalization and sign convention of the five-dimensional curvature action;
- whether Gibbons–Hawking–York boundary terms or an equivalent thin-shell variational prescription are included;
- whether any brane-localized curvature terms or additional bulk/brane sources are excluded by definition.

The background metric and Israel equation suggest a conventional five-dimensional Einstein-gravity setup, but that is not enough to silently promote the action to a stated premise. The author/team must confirm the intended action and conventions.

## 5. What is and is not established

**Checked from the supplied definitions:** the induced metric, the one-sided background extrinsic curvature, the scalar stress tensor, and the algebraic relation \(p=2k/\kappa_5^2\) are mutually consistent.

**Not yet certified:** derivation of the bulk and junction equations from the complete action; the distributional Einstein equations with all sign conventions; the completeness of the scalar perturbation reduction; the physical quadratic action and symplectic norm; and the exceptional \(q=0\) sector.

Accordingly, Issue #1 remains open. Issue #2 remains dependent on a complete background/action specification and an independent tensor-component calculation.
