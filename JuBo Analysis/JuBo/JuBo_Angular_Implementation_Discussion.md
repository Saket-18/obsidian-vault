---
title: JuBo mass–angular implementation — discussion note
date: 2026-11-18
tags:
  - HADES
  - AmpTools
  - partial-wave-analysis
  - helicity
status: development-model
---

# JuBo mass–angular implementation

> [!summary]

> A factorized mass–decay-angle model is a reasonable approximation. The current code supplies one selected helicity rotation per component. Adding the LS–helicity transformation from Eq. B.20 supplies the orbital-angular-momentum-dependent helicity coefficients for an outgoing Nπ channel. Production-spin structure and spin alignment between different isobar chains remain separate modeling questions.

## 1. Current implementation

For a component α, the intended factorization is

$$
A_\alpha(m,\Omega)=c_\alpha F_\alpha(m)D^{J_\alpha *}_{M_\alpha\lambda_\alpha}(\phi_H,\theta_H,0).
$$

- `JuBoAmp`: existing mass-dependent partial-wave dynamics.
- `JuBoAngular`: decay rotation for specified doubled indices `twoJ`, `twoM`, `twoLambda`.
- $c_\alpha$: fitted complex production coefficient in the restricted model.
- Scale factors multiply the component amplitude before squaring.

The supplied `JuBoAngular` accepts either daughter helicity, λ = ±1/2. It does not automatically sum over helicities or impose their LS coupling relations.

### Frame and units

Input proton and pion four-vectors are LAB quantities in MeV. The neutron is reconstructed from the initial state minus those particles. The code boosts to the overall CM and defines:

- $\hat z_H$: Nπ subsystem direction in the overall CM.
- $\hat y_H\propto\hat b_{CM}\times\hat z_H$.
- $\hat x_H=\hat y_H\times\hat z_H$.

The nucleon is then boosted to the Nπ rest frame. Its direction gives θH and φH. A deterministic fallback defines the transverse axes at collinear boundaries.

The intended rotation convention is

$$
D^{J*}_{M\lambda}(\phi,\theta,0)=e^{iM\phi}d^J_{M\lambda}(\theta).
$$

The actual phase and small-d signs must be checked against `JuBo_WignerD` and the supplied thesis convention; the wrapper alone does not establish them.

### AmpTools factor naming

Mass and angular factors multiply only if their full amplitude names match:

```text
amplitude JuBoModel_ppipn::Npi::P33_Mhalf JuBoAmp [f1] Pbeam nChannels nResonances P 3 3 0 1 P33_alpha0 P33_gamma0
amplitude JuBoModel_ppipn::Npi::P33_Mhalf JuBoAngular Pbeam 3 1 1 0 1
initialize JuBoModel_ppipn::Npi::P33_Mhalf cartesian 1.0 0.0 fixed
```

Different amplitude names define separate terms in the coherent sum, rather than a mass–angular product.

## 2. Why introduce L explicitly?

| Wave | L | J | J-parity |
|---|---:|---:|---|
| S11 | 0 | 1/2 | 1/2− |
| P11 | 1 | 1/2 | 1/2+ |
| P31 | 1 | 1/2 | 1/2+ |
| P33 | 1 | 3/2 | 3/2+ |
| D13 | 2 | 3/2 | 3/2− |

The rotation depends on J, M and λ, not explicitly on L or isospin. At equal M and λ, S11 and P11 have identical rotations; so do P33 and D13. Different mass functions remain distinguishable, but the rotation alone does not encode their different LS structure.

## 3. Proposed extension: Eq. B.20

Reference: supplied `Deborah_phd_thesis.pdf`, Appendix B.2, printed page 180, Eqs. B.16 and B.20.

For Nπ, daughter spins are S_N = 1/2 and S_π = 0, hence S = 1/2. Define the normalized transformation coefficient

$$
H^{JL}_{\lambda}=\sqrt{\frac{2L+1}{2J+1}}
\langle L0,\tfrac12\lambda\mid J\lambda\rangle.
$$

Here H means the normalized LS–helicity coefficient, not an additional arbitrary fitted helicity coupling. An overall decay strength can reside in F or c, according to the chosen model convention.

Equation B.20 gives

$$
\begin{pmatrix}
|JM,L=J+\tfrac12,S=\tfrac12\rangle\\
|JM,L=J-\tfrac12,S=\tfrac12\rangle
\end{pmatrix}
=
\frac{1}{\sqrt2}
\begin{pmatrix}-1&+1\\+1&+1\end{pmatrix}
\begin{pmatrix}|JM,\lambda=+\tfrac12\rangle\\|JM,\lambda=-\tfrac12\rangle\end{pmatrix}.
$$

| Wave | H(+1/2) | H(−1/2) |
|---|---:|---:|
| S11 | +1/√2 | +1/√2 |
| P11/P31 | −1/√2 | +1/√2 |
| P33 | +1/√2 | +1/√2 |
| D13 | −1/√2 | +1/√2 |

An overall sign for one whole wave is conventional and can be absorbed into its production coefficient. Relative helicity signs must remain consistent.

The proposed factor becomes

$$
G^{JL}_{M\lambda}=H^{JL}_{\lambda}D^{J*}_{M\lambda},\qquad
A_{\alpha\lambda}=c_\alpha F_\alpha(m)G^{J_\alpha L_\alpha}_{M_\alpha\lambda}.
$$

A possible helper is:

```cpp
double nPiLSCoefficient(int L, int twoJ, int twoLambda) {
    if (L < 0 || twoJ <= 0 || twoJ % 2 != 1 ||
        std::abs(twoLambda) != 1)
        throw std::invalid_argument("Invalid Npi LS/helicity indices");
    const double q = 1.0 / std::sqrt(2.0);
    if (2 * L == twoJ - 1) return q;
    if (2 * L == twoJ + 1) return -twoLambda * q;
    throw std::invalid_argument("Npi requires L = J +/- 1/2");
}
```

This is a proposed change, not a statement that the present code has already been updated. Add L to the constructor, store it, validate it, and multiply the existing rotation by this coefficient. A convenient new interface would be `beamP twoJ twoM twoLambda L nucleonIndex pionIndex`; existing configuration files must then be updated.

Normalization factors such as √((2J+1)/(4π)) may also be adopted. Specify that convention consistently before comparing coefficients or fractions; a constant per-wave normalization can be absorbed into a free coefficient, but changes that coefficient's numerical interpretation.

## 4. Helicity sectors and production assumptions

For one chain, in a common final-spin basis, unobserved orthogonal final helicities contribute incoherently:

$$
I=\sum_{\lambda=\pm1/2}\left|\sum_\alpha A_{\alpha\lambda}\right|^2.
$$

Use separate AmpTools coherent sums for the helicity sectors. Within an LS decay model, coefficients across those sectors must be related consistently with a common production amplitude and the prescribed H factors; arbitrary independent helicity coefficients discard that constraint.

Different resonance M values can interfere if the production density matrix has coherence between them. Whether to sum M coherently, incoherently, or with a density matrix is a production-model choice. Unpolarized initial protons do not by themselves justify one arbitrary coherent sum of all M values.

> [!important] Correction to a possible shortcut
> Opposite signs in H do not guarantee cancellation of S–P interference at every angle. The λ=+1/2 and −1/2 rotations have different angular dependence. Test orthogonality through the appropriate angular integral, not through the signs alone.

## 5. Coupled channels versus outgoing decay channel

A coupled-channel mass solution can contain the influence of πN, ηN, KΛ, KΣ and other channels while returning a particular outgoing Nπ amplitude. That influence should not be added again as independent decay rotations.

- B.20 applies to a spin-1/2 baryon plus spin-0 meson.
- B.21 applies to πΔ with daughter spin 3/2 + 0.
- B.22 applies to ρN with daughter spin 1 + 1/2.
- B.25 gives parity-based restrictions on allowed orbital transitions, rather than a full angular amplitude.

**Open implementation check:** inspect which channel amplitude `JuBoAmp` actually returns and how the nine channels enter. `nChannels = 9` alone does not identify that output. Also check whether any normalization or LS–helicity factors are already included before multiplying them again.

Different exclusive outcomes, such as Nπ and Nη, are distinct final states. Different intermediate chains ending in the same pnπ+ final state can interfere, but require final proton/neutron spins expressed in a common basis. The present `nucleonIndex` choice constructs each decay frame; it does not implement that spin alignment.

## 6. Factorization does not imply statistical independence

$$
A=c_1F_1(m)G_1(\Omega)+c_2F_2(m)G_2(\Omega).
$$

Each component factorizes, but the intensity includes

$$
2\operatorname{Re}\left[c_1c_2^*F_1F_2^*G_1G_2^*\right].
$$

Mass-dependent strengths and phases can therefore generate mass–angle correlations. The factors may be implemented independently while the resulting observables are correlated.

## 7. Orthogonality and the existing interference plots

For fixed daughter helicity and a complete decay solid angle,

$$
\int d\Omega\,
D^{J*}_{M\lambda}(\Omega)D^{J'}_{M'\lambda}(\Omega)
=\frac{4\pi}{2J+1}\delta_{JJ'}\delta_{MM'}.
$$

This is integrated orthogonality, not zero pointwise overlap.

| Pair/test | Cancellation mechanism | Local interference that may remain |
|---|---|---|
| P33 M=1/2 versus P33 M=3/2 | Full azimuthal integration | Oscillation in φH |
| P33 versus P31, same M and λ | Full polar integration, with full solid angle | Structure in cosθH |
| S11 versus P11 at fixed λ, before LS extension | Identical J,M,λ rotations | No angular orthogonality of those two rotations |
| Different L at the same J after LS extension | Complete angular integration and final-helicity sum | Angular interference can remain locally |

Selections and efficiency can spoil cancellation. In particular, restricting the other Nπ invariant mass can restrict the decay polar range at fixed selected-chain mass. Generated MC is not automatically unrestricted 4π after such cuts.

### Existing histogram definitions

$$
H_{\rm coh}=\text{full model},\quad
H_{\rm inc}=\sum_\alpha H_\alpha,\quad
H_{\rm int}=H_{\rm coh}-H_{\rm inc}.
$$

| Histogram | Observable |
|---|---|
| hm12 | M(pπ+) |
| hm23 | M(nπ+) |
| cosHPPi | Proton polar decay angle in the pπ+ frame |
| phiHPPi | Proton azimuthal decay angle in the pπ+ frame |
| massCosHPPi | M(pπ+) versus cosθH |
| gen / acc / dat | Generated-MC model / accepted-MC model / data projections, subject to writer implementation |

Total and component projections must share MC, coefficients, scale factors and normalization. Never normalize components independently before subtracting. Standard histogram subtraction does not retain their common-event covariance.

### Recorded three-component result

Components: P33 M=1/2, P33 M=3/2, P31 M=1/2.

| Projection | Coherent integral | Incoherent integral | Signed interference | Relative interference |
|---|---:|---:|---:|---:|
| hm12 gen | 4820.982578 | 4817.942760 | 3.039818302 | +0.063094% |
| cosHPPi gen | 4820.982555 | 4817.942818 | 3.039737701 | +0.063092% |
| phiHPPi gen | 4820.982536 | 4817.942764 | 3.039772034 | +0.063093% |

These are the same events projected onto different axes, so their full integrals agree despite different shapes. Minor differences are compatible with TH1F rounding. A small total residual is encouraging but does not prove pairwise orthogonality: different pair terms can cancel, and the MC uncertainty is not yet available.

## 8. Validation plan for discussion

- [ ] Verify the small-d signs and D* azimuthal convention against the thesis.
- [ ] Confirm `JuBoAmp` outgoing channel and existing normalization factors.
- [ ] Add and validate L-dependent B.20 coefficients.
- [ ] Construct ± helicity sectors with consistent coupling constraints.
- [ ] Test each pair separately, including different relative coefficient phases.
- [ ] Use a common unrestricted sample, or explicitly document restricted integration domains.
- [ ] Plot coherent, incoherent and signed interference for mass, cosθH and φH.
- [ ] Estimate uncertainty from event-level differences or independent MC batches; do not use uncorrelated histogram error propagation.
- [ ] Perform generation–fit closure, checking identifiable magnitudes and relative phases across multiple starting values.

For a common-event numerical test, define x_i = Icoh,i − Iinc,i. With independent, equally weighted phase-space events,

$$
\operatorname{SE}(\bar x)=
\sqrt{\frac{\sum_i(x_i-\bar x)^2}{N(N-1)}}.
$$

Use a suitable weighted estimator or independent batches if event weights are nonuniform. The ratio uncertainty must account for correlation with the incoherent denominator.

### Generator normalization observation

Same-seed scans showed reported event intensities scaling approximately as 1/Ncandidate. The supplied wrapper does not explicitly divide by N; the precise source remains unverified. Until resolved, compare scans at equal candidate counts and identical settings. No rejection envelope is needed for direct interference integration.

## 9. Questions to resolve with collaborators

1. Is the immediate objective closure, an exploratory data description, or physical production fractions?
2. Which outgoing amplitude and normalization does `JuBoAmp` provide?
3. What production-spin approximation should relate M and helicity sectors?
4. Should the first extension remain within one Nπ chain before adding coherent crossed chains?
5. Which angular domain will be used for orthogonality validation?
6. How should fitted strengths be reported without implying a complete spin-summed cross section?

> [!quote] Suggested description
> We use a factorized model combining JüBo partial-wave mass dynamics with selected Nπ decay rotations. The proposed LS–helicity extension imposes the outgoing-channel coupling coefficients of Eq. B.20. Orthogonality is tested by integrated pairwise interference under a specified angular measure. The production-spin model and alignment between different isobar chains remain explicit assumptions or subsequent extensions.

## Sources and scope

- Supplied `JuBoAngular` C++ source: current frame construction and selected-rotation implementation.
- Supplied `generatePhysicsAngular` source: generation domain, scan and rejection procedure.
- Supplied `Deborah_phd_thesis.pdf`: Appendix B.2, printed pp. 180–183, especially B.16, B.20–B.22 and B.25.
- User-reported histogram names and interference integrals in this discussion.

This note documents the available source and discussion. It does not claim that the proposed LS extension has been compiled or validated, or that the current data fit is a complete pp angular PWA.
