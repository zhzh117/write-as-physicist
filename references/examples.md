# Worked examples

[Primary sources](sources.md#physics-background-for-the-examples) anchor the physics; items marked illustrative use synthetic teaching inputs.

| Field | Theory | Computation | Experiment |
| --- | --- | --- | --- |
| Condensed matter | [1. Fractional Chern states](#1-condensed-matter-theory) | [2. Tensor-network convergence](#2-condensed-matter-computation) | [3. Moiré transport caption](#3-condensed-matter-experiment) |
| Statistical physics | [4. Anomalous spin transport](#4-statistical-physics-theory) | [5. Trajectory-ensemble caption](#5-statistical-physics-computation) | [6. Active-matter mechanisms](#6-statistical-physics-experiment) |
| High energy / gravity | [7. Tidal Love coefficients](#7-gravity-theory) | [8. Waveform comparison](#8-gravity-computation) | [9. Collider entanglement](#9-high-energy-experiment) |

Cross-genre and bilingual cases: [10. Chinese transport discussion](#10-chinese-transport-discussion), [11. Introduction gap and contribution](#11-introduction-gap-and-contribution), [12. Discussion and Conclusion without echoing Results](#12-discussion-and-conclusion-without-echoing-results).

## 1. Condensed matter theory

**Context:** A chiral magic-angle graphene model assumes zero same-sublattice tunnelling, spin and valley polarization, a layer-independent sublattice potential isolating one Chern band, and specified projected pseudopotential interactions. An analytic construction supplies exact Laughlin-type ground states.

**Draft**

> Magic-angle twisted bilayer graphene hosts exact Laughlin fractional Chern insulator ground states.

**Revision**

> The specified projected interactions admit exact Laughlin-type ground states in the isolated Chern band of this chiral model.

Attach “exact” to the construction and model assumptions rather than generalizing to the experimental material.

## 2. Condensed matter computation

**Illustrative inputs:** For optimized infinite projected entangled-pair states (iPEPS), energy per site and correlation length $\xi$ are extrapolated in contraction dimension $\chi$ at bond dimensions $D=4,6,8$. With $J$ the Hamiltonian's energy scale, energy changes by less than $10^{-4}J$, while $\xi$ grows from 4 to 11 lattice spacings.

**Draft**

> The energy per site converges to better than $10^{-4}J$ between $D=4$ and $D=8$, confirming a gapped ground state.

**Revision**

> After extrapolating both observables in $\chi$, increasing $D$ from 4 to 8 changes the energy per site by less than $10^{-4}J$, while $\xi$ grows from 4 to 11 lattice spacings. These calculations do not establish a gapped phase.

Separate observable and numerical control. The negative statement resolves a live issue (gap vs. criticality): finite $D$ truncates critical correlations in optimized iPEPS, even though critical finite-$D$ PEPS constructions exist.

## 3. Condensed matter experiment

**Illustrative caption**

> **Figure 1. Transport in rhombohedral pentalayer graphene on hexagonal boron nitride at 30 mK.** The gate-induced displacement field is fixed at $D/\epsilon_0=0.92$ V/nm, positive toward the aligned substrate. (a) Hall resistance magnitude $|R_{xy}|$ and (b) longitudinal resistance $R_{xx}$ versus moiré filling $\nu$ (electrons per moiré cell), at perpendicular magnetic fields $B=+0.1$ T (blue) and $-0.1$ T (orange). Resistances are in units of $h/e^2$. The dashed line in (a) marks $3h/(2e^2)$.

State supplied fields, units, and encodings directly; define uncertainties whenever displayed.

## 4. Statistical physics theory

**Context:** An isotropic spin-1/2 chain has $H=J\sum_j\mathbf S_j\cdot\mathbf S_{j+1}$, with $\mathbf S=\boldsymbol{\sigma}/2$. Use the infinite-temperature full-trace ensemble, zero mean magnetization, lattice spacing 1, and time in $\hbar/J$.

**Write**

> Taking $L\to\infty$ before long times, the Kardar–Parisi–Zhang (KPZ) ansatz for $C(j,t)=2^{-L}\operatorname{Tr}[S_j^z(t)S_0^z]$ is
>
> $$C(j,t)\simeq \frac{1}{4(\Gamma t)^{2/3}}f_{\mathrm{KPZ}}\!\left(\frac{j}{(\Gamma t)^{2/3}}\right),$$
>
> where $L$ is chain length, $f_{\mathrm{KPZ}}$ has unit integral, and $\Gamma$ is nonuniversal. The spin-correlation profile therefore broadens as $t^{2/3}$.

Specify observable, normalization, units, order of limits, and status (asymptotic ansatz vs. exact identity).

## 5. Statistical physics computation

**Illustrative caption**

> **Figure 2. Activity in biased East-model trajectories.** Periodic chains use equilibrium concentration parameter $c=0.1$ and attempt time $\tau_0$, starting from equilibrium conditioned on at least one excitation. Relative to the unbiased distribution $P_0$, trajectory weights are $P_s\propto P_0e^{-sK}$; $K$ counts configuration changes and $s$ is dimensionless. Mean activity $k=\langle K\rangle_s/(Nt_{\mathrm{obs}})$, in $\tau_0^{-1}$, is plotted versus $s$. (a) $N=64,128,256$ sites at $t_{\mathrm{obs}}=1000\tau_0$. (b) $t_{\mathrm{obs}}=500,1000,2000\tau_0$ at $N=256$. Shading gives pointwise 95% bootstrap intervals from 20 independent run means per setting.

Distinguish independent runs from correlated samples, and check finite-size and finite-time scaling before claiming a singular limit.

## 6. Statistical physics experiment

**Context:** In colloidal-roller experiments, dense arrested domains coexist with a polar liquid. A hydrodynamic model with density-dependent motility reproduces coexistence and moving interfaces; the microscopic cause of slowing remains unresolved.

**Draft**

> Our observations prove that hydrodynamic lubrication interactions induce motility-driven phase separation in polar active liquids.

**Revision**

> Particle speed decreases with local area fraction. The model reproduces coexistence and moving interfaces, supporting a motility-driven explanation. Lubrication interactions remain a proposed microscopic origin of the slowing.

Distinguish direct observation, model-supported explanation, and microscopic conjecture.

## 7. Gravity theory

**Context:** Effective-field-theory matching establishes vanishing conservative static tidal Love coefficients for Kerr black holes in four-dimensional classical general relativity.

**Draft**

> The conservative static Love coefficients vanish for Kerr black holes in four-dimensional classical general relativity. Of course, this does not settle every question about black holes.

**Revision**

> The conservative static Love coefficients vanish for Kerr black holes in four-dimensional classical general relativity.

The coefficient, regime, theory, and dimension already scope the result; stop there.

## 8. Gravity computation

**Illustrative inputs:** For one binary configuration, an analytic general-relativistic model and a numerical-relativity waveform share an early-inspiral alignment. Their dominant-mode merger phases differ by 0.20 rad. Resolution and extraction variations change that phase by 0.02 and 0.01 rad.

**Draft**

> The analytic model disagrees with numerical relativity at the $10\sigma$ level during merger (0.20 rad vs. 0.02 rad error).

**Revision**

> For this configuration and alignment, the analytic model differs from the numerical merger phase by 0.20 rad, exceeding the tested resolution and extraction variations of 0.02 and 0.01 rad.

Report tested variations as variations, not formal standard deviations, and scope the comparison to the alignment and configuration.

## 9. High-energy experiment

**Reported context:** ATLAS observes top-pair spin entanglement in a near-threshold selection, $340<m_{t\bar t}<380$ GeV, using a particle-level witness and its corresponding mapped separability threshold.

**Draft**

> The top-pair sample violates a Bell inequality at more than $5\sigma$, demonstrating quantum entanglement.

**Revision**

> The selected top-pair sample shows spin entanglement, with the no-entanglement hypothesis excluded at more than five standard deviations.

A separability witness is not a Bell test; preserve the tested hypothesis, phase-space cut, reconstruction-level threshold, and significance.

## 10. Chinese transport discussion

**Illustrative draft**

> 需要强调的是，在低温磁阻测量中，我们观察到了电阻率的显著下降，这证明了系统发生了超导转变。严格来说，这并不是简单的金属行为，而是与关联电子态密切相关的现象。当然，这并不意味着我们已经完全理解了其中的微观配对机制，这并不代表排除了所有竞争序的可能性。拟合得到的转变温度 $T_c = 1.8\text{ K} \pm 0.1\text{ K}$，该结果展示了较强的鲁棒性。未来当然仍需进一步研究来全面阐明这一复杂系统的物理本质。

**Revision**

> 在低温磁阻测量中，电阻率明显下降，呈现与超导转变相符的特征；拟合得到转变温度 $T_c = (1.8 \pm 0.1)\text{ K}$。这一行为偏离简单金属的输运特征，可能与体系中的关联电子态有关。现有输运测量尚不足以确定微观配对机制，也未能排除竞争序的参与。

Cut defensive openers and repeated denials (`需要强调的是`, `严格来说`, `当然，这并不意味着`, `这并不代表`), unsupported praise (`较强的鲁棒性`), and generic future-work boilerplate. Calibrate `证明` to the supplied evidence, use `明显` rather than unverified `显著`, parenthesize `(1.8 ± 0.1) K`, and omit missing-data checklists.

## 11. Introduction gap and contribution

**Illustrative draft (AI framing)**

> Two-dimensional discrete spin models illustrate how symmetry breaking gives way to topological order as the number of states increases. However, whether the two transitions remain cleanly separated remains elusive due to finite-size effects. To bridge this gap, here we test the separation of $T_1$ and $T_2$, characterize the algebraic spin correlations between them, and track the evolution of the specific-heat signature.

**Revision**

> Unlike the 2D Ising and three-state Potts models, the six-state clock model has an intermediate critical phase between a lower $\mathbb{Z}_6$ symmetry-breaking transition at $T_1$ and an upper vortex-unbinding transition at $T_2$. On small lattices, finite-size broadening blurs the specific-heat shoulder near $T_1$ against the non-critical peak above $T_2$, making the separation hard to resolve. We simulate lattices from $L = 32$ to $256$ to track how $T_1$, $T_2$, and the intermediate correlation exponent $\eta(T)$ separate with size.

Replace textbook throat-clearing, stock gap clichés (`remains elusive`, `To bridge this gap`), and three-verb roadmaps with the concrete contrast, small-lattice obstacle, and actual calculation.

## 12. Discussion and Conclusion without echoing Results

**Illustrative inputs:** Results reported $T_1/J = 0.70 \pm 0.02$, $T_2/J = 0.90 \pm 0.01$, $\eta = 0.18 \pm 0.01$ at $T/J = 0.80$ ($L=256$), sharper $C_v$ separation at $L=128, 256$ than $L=32, 64$, and a slight $\chi_6$ peak drift with $L$.

**Draft (cross-section echo)**

> **Discussion.** The transition estimates $T_1/J = 0.70 \pm 0.02$ and $T_2/J = 0.90 \pm 0.01$ span $0.20$ in $T/J$ over the simulated sizes. Together with $\eta = 0.18 \pm 0.01$ at $T/J = 0.80$ ($L=256$) and the $C_v$ shoulder separating at $L=128$ and $256$, these observables point to two distinct transitions rather than a single transition.
>
> **Conclusion.** Simulations up to $L=256$ resolve $T_2/J = 0.90 \pm 0.01$ and $T_1/J = 0.70 \pm 0.02$, with $\eta = 0.18 \pm 0.01$ at $T/J = 0.80$. Among the studied sizes, sharper $C_v$ separation emerges at $L=128$ and $256$. Further work on larger lattices is needed.

**Revision**

> **Discussion.** The $C_v$ evolution explains why small-lattice calorimetry can miss the lower transition: for $L \le 64$, the shoulder near $T_1$ merges into the tail of the non-critical peak above $T_2$, whereas both features separate clearly by $L = 128$. Because the $\chi_6$ peak still drifts with size, the remaining uncertainty in $T_1$ is dominated by finite-size corrections rather than the crossing estimate of $T_2$.
>
> **Conclusion.** Over the simulated sizes, the 2D six-state clock model shows two transitions separated by a critical phase whose correlation exponent matches the BKT-like boundaries. Larger-lattice scaling of $\chi_6$, $U_6$, and the order parameter would tighten the thermodynamic-limit estimate of $T_1$.

Do not copy the Results numerical list into Discussion and Conclusion; cut synthetic wrappers (`Together with..., these observables point to...`), state the finite-size scope caveat once, and end on the specific calculation addressing the remaining drift.
