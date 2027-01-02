# Worked examples

[Primary sources](sources.md#physics-background-for-the-examples) supply the physical context for the research cases; items marked illustrative use synthetic teaching inputs. Every revision below draws strictly on the information present in its supplied context and draft.

| Field | Theory | Computation | Experiment |
| --- | --- | --- | --- |
| Condensed matter | [1. Fractional Chern states](#1-condensed-matter-theory) | [2. Tensor-network convergence](#2-condensed-matter-computation) | [3. Moiré transport caption](#3-condensed-matter-experiment) |
| Statistical physics | [4. Anomalous spin transport](#4-statistical-physics-theory) | [5. Trajectory-ensemble caption](#5-statistical-physics-computation) | [6. Active-matter mechanisms](#6-statistical-physics-experiment) |
| High energy / gravity | [7. Tidal Love coefficients](#7-gravity-theory) | [8. Waveform comparison](#8-gravity-computation) | [9. Collider entanglement](#9-high-energy-experiment) |

Argument, prose, and restraint cases:
- [10. Chinese magnetic discussion and natural syntax](#10-chinese-magnetic-discussion-and-natural-syntax)
- [11. Introduction framing without stock phrases or backtracking](#11-introduction-framing-without-stock-phrases-or-backtracking)
- [12. Abstract, Discussion, and Conclusion without cross-section echoing](#12-abstract-discussion-and-conclusion-without-cross-section-echoing)
- [13. Preserving discriminative reasoning and prior expectation](#13-preserving-discriminative-reasoning-and-prior-expectation)
- [14. Sentence and paragraph flow](#14-sentence-and-paragraph-flow)
- [15. When not to rewrite (No revision needed)](#15-when-not-to-rewrite-no-revision-needed)

## 1. Condensed matter theory

**Context:** A chiral magic-angle graphene model assumes zero same-sublattice tunnelling, spin and valley polarization, a layer-independent sublattice potential isolating one Chern band, and specified projected pseudopotential interactions. An analytic construction supplies exact Laughlin-type ground states.

**Draft**

> Magic-angle twisted bilayer graphene hosts exact Laughlin fractional Chern insulator ground states.

**Revision**

> The specified projected interactions admit exact Laughlin-type ground states in the isolated Chern band of this chiral model.

Attach “exact” to the analytic construction and its model assumptions rather than generalizing to the experimental material.

## 2. Condensed matter computation

**Illustrative inputs:** For optimized infinite projected entangled-pair states (iPEPS), energy per site and correlation length $\xi$ are extrapolated in contraction dimension $\chi$ at bond dimensions $D=4,6,8$. With $J$ the Hamiltonian's energy scale, energy changes by less than $10^{-4}J$, while $\xi$ grows from 4 to 11 lattice spacings.

**Draft**

> The energy per site converges to better than $10^{-4}J$ between $D=4$ and $D=8$, confirming a gapped ground state.

**Revision**

> After extrapolating both observables in $\chi$, increasing $D$ from 4 to 8 changes the energy per site by less than $10^{-4}J$, while $\xi$ grows from 4 to 11 lattice spacings. These calculations do not establish a gapped phase.

Name the observable and the numerical control separately. Here the negative statement settles a live physical question (gap versus criticality): finite $D$ truncates critical correlations in optimized iPEPS, even though critical finite-$D$ PEPS constructions exist.

## 3. Condensed matter experiment

**Illustrative caption**

> **Figure 1. Transport in rhombohedral pentalayer graphene on hexagonal boron nitride at 30 mK.** The gate-induced displacement field is fixed at $D/\epsilon_0=0.92$ V/nm, positive toward the aligned substrate. (a) Hall resistance magnitude $|R_{xy}|$ and (b) longitudinal resistance $R_{xx}$ versus moiré filling $\nu$ (electrons per moiré cell), at perpendicular magnetic fields $B=+0.1$ T (blue) and $-0.1$ T (orange). Resistances are in units of $h/e^2$. The dashed line in (a) marks $3h/(2e^2)$.

Report the supplied fields, units, and panel encodings directly, and define uncertainties whenever they are displayed.

## 4. Statistical physics theory

**Context:** An isotropic spin-1/2 chain has $H=J\sum_j\mathbf S_j\cdot\mathbf S_{j+1}$, with $\mathbf S=\boldsymbol{\sigma}/2$. Use the infinite-temperature full-trace ensemble, zero mean magnetization, lattice spacing 1, and time in $\hbar/J$.

**Write**

> Taking $L\to\infty$ before long times, the Kardar–Parisi–Zhang (KPZ) ansatz for $C(j,t)=2^{-L}\operatorname{Tr}[S_j^z(t)S_0^z]$ is
>
> $$C(j,t)\simeq \frac{1}{4(\Gamma t)^{2/3}}f_{\mathrm{KPZ}}\!\left(\frac{j}{(\Gamma t)^{2/3}}\right),$$
>
> where $L$ is chain length, $f_{\mathrm{KPZ}}$ has unit integral, and $\Gamma$ is nonuniversal. The spin-correlation profile therefore broadens as $t^{2/3}$.

State the observable, normalization, units, order of limits, and status of the expression, since an asymptotic ansatz and an exact finite-time identity make different claims.

## 5. Statistical physics computation

**Illustrative caption**

> **Figure 2. Activity in biased East-model trajectories.** Periodic chains use equilibrium concentration parameter $c=0.1$ and attempt time $\tau_0$, starting from equilibrium conditioned on at least one excitation. Relative to the unbiased distribution $P_0$, trajectory weights are $P_s\propto P_0e^{-sK}$; $K$ counts configuration changes and $s$ is dimensionless. Mean activity $k=\langle K\rangle_s/(Nt_{\mathrm{obs}})$, in $\tau_0^{-1}$, is plotted versus $s$. (a) $N=64,128,256$ sites at $t_{\mathrm{obs}}=1000\tau_0$. (b) $t_{\mathrm{obs}}=500,1000,2000\tau_0$ at $N=256$. Shading gives pointwise 95% bootstrap intervals from 20 independent run means per setting.

Distinguish independent runs from correlated samples within a run, and check finite-size and finite-time behavior before claiming a singular limit.

## 6. Statistical physics experiment

**Context:** In colloidal-roller experiments, dense arrested domains coexist with a polar liquid. A hydrodynamic model with density-dependent motility reproduces coexistence and moving interfaces; lubrication interactions have been proposed as a candidate microscopic cause of slowing, which remains unresolved.

**Draft**

> Our observations prove that hydrodynamic lubrication interactions induce motility-driven phase separation in polar active liquids.

**Revision**

> Particle speed decreases with local area fraction. The model reproduces coexistence and moving interfaces, supporting a motility-driven explanation. Lubrication interactions remain a proposed microscopic origin of the slowing.

Keep direct observations, model-supported explanations, and microscopic conjectures distinct.

## 7. Gravity theory

**Context:** Effective-field-theory matching establishes vanishing conservative static tidal Love coefficients for Kerr black holes in four-dimensional classical general relativity.

**Draft**

> The conservative static Love coefficients vanish for Kerr black holes in four-dimensional classical general relativity. Of course, this does not settle every question about black holes.

**Revision**

> The conservative static Love coefficients vanish for Kerr black holes in four-dimensional classical general relativity.

The coefficient, regime, theory, and spacetime dimension already define the scope of the result, so the paragraph ends there.

## 8. Gravity computation

**Illustrative inputs:** For one binary configuration, an analytic general-relativistic model and a numerical-relativity waveform share an early-inspiral alignment. Their dominant-mode merger phases differ by 0.20 rad. Resolution and extraction variations change that phase by 0.02 and 0.01 rad.

**Draft**

> The analytic model disagrees with numerical relativity at the $10\sigma$ level during merger (0.20 rad vs. 0.02 rad error).

**Revision**

> For this configuration and alignment, the analytic model differs from the numerical merger phase by 0.20 rad, exceeding the tested resolution and extraction variations of 0.02 and 0.01 rad.

Report tested numerical variations as variations rather than formal standard deviations, and tie the comparison to the chosen alignment and configuration.

## 9. High-energy experiment

**Reported context:** ATLAS observes top-pair spin entanglement in a near-threshold selection, $340<m_{t\bar t}<380$ GeV, using a particle-level witness and its corresponding mapped separability threshold.

**Draft**

> The top-pair sample violates a Bell inequality at more than $5\sigma$, demonstrating quantum entanglement.

**Revision**

> The selected top-pair sample shows spin entanglement, with the no-entanglement hypothesis excluded at more than five standard deviations.

A separability witness does not test a Bell inequality; preserve the tested hypothesis, phase-space selection, reconstruction-level threshold, and statistical significance.

## 10. Chinese magnetic discussion and natural syntax

**Illustrative draft**

> 需要强调的是，在零场冷却磁化率测量中，我们观察到了磁化率斜率的显著拐折，这证明了系统发生了长程反铁磁相变。严格来说，这并不是简单的顺磁居里行为，而是与层间交换耦合密切相关的现象。当然，这并不意味着我们已经完全理解了其中的微观自旋构型，这并不代表排除了自旋玻璃态的可能性。拟合得到的特征温度 $T_{\mathrm{N}} = 42.5\text{ K} \pm 0.3\text{ K}$，并且三次升温测量展示了较强的鲁棒性，得到的 $T_{\mathrm{N}}$ 一致。未来当然仍需进一步研究来全面阐明这一复杂系统的物理本质。

**Revision**

> 我们在零场冷却磁化率测量中观察到磁化率斜率明显拐折，与反铁磁转变一致；拟合得到特征温度 $T_{\mathrm{N}} = 42.5\text{ K} \pm 0.3\text{ K}$，三次升温测得的 $T_{\mathrm{N}}$ 一致。这一行为偏离简单顺磁居里关系，可能与层间交换耦合有关，但仅凭现有磁化率结果尚不能确定微观自旋构型，也不能排除自旋玻璃态的参与。

Drop defensive openers and repeated denials (`需要强调的是`, `严格来说`, `当然，这并不意味着`, `这并不代表`), vague labels (`较强的鲁棒性`), heavy translation-ese (`呈现与……相符的特征`), and generic future-work endings. Calibrate `证明` to the supplied susceptibility evidence, use `明显` where no statistical test is given, keep concrete repeatability facts only when supplied (`三次升温测得的 T_N 一致`), and preserve the manuscript's unambiguous uncertainty notation with italic quantity symbols and upright units.

## 11. Introduction framing without stock phrases or backtracking

### Replacing stock gap phrases and three-verb roadmaps

**Illustrative inputs:** Unlike the single-transition 2D Ising and three-state Potts models, the six-state clock model has an intermediate critical phase between $\mathbb{Z}_6$ ordering at $T_1$ and vortex unbinding at $T_2$. On small lattices, $C_v$ broadening blurs the $T_1$ shoulder against the non-critical peak above $T_2$. Monte Carlo simulations for $L = 32\text{–}256$ track $T_1$, $T_2$, and $\eta(T)$.

**Illustrative draft**

> Two-dimensional discrete spin models illustrate how symmetry breaking gives way to topological order as the number of states increases. However, whether the two transitions remain cleanly separated remains elusive due to finite-size effects. To bridge this gap, here we test the separation of $T_1$ and $T_2$, characterize the algebraic spin correlations between them, and track the evolution of the specific-heat signature.

**Revision**

> Unlike the 2D Ising and three-state Potts models, the six-state clock model has an intermediate critical phase between a lower $\mathbb{Z}_6$ symmetry-breaking transition at $T_1$ and an upper vortex-unbinding transition at $T_2$. On small lattices, finite-size broadening blurs the specific-heat shoulder near $T_1$ against the non-critical peak above $T_2$, so the separation is hard to resolve. We simulate lattices from $L = 32$ to $256$ to follow how $T_1$, $T_2$, and the intermediate correlation exponent $\eta(T)$ separate with system size.

### Stating the finding once context is ready, without backtracking

**Illustrative draft**

> Point defects and natural $^{29}\mathrm{Si}$/$^{30}\mathrm{Si}$ isotopes scatter high-frequency phonons near silicon's cryogenic conductivity peak. In this paper we find that 99.99% $^{28}\mathrm{Si}$ enrichment raises the 25 K thermal-conductivity peak sixfold while leaving the $T^3$ regime below 6 K unchanged. Our study was motivated by the need to hold boundary scattering fixed using matched rod diameters so that intrinsic three-phonon scattering could be isolated across this crossover.

**Revision**

> Point defects and natural $^{29}\mathrm{Si}$/$^{30}\mathrm{Si}$ isotopes scatter high-frequency phonons near silicon's cryogenic conductivity peak. Comparing matched rod diameters designed to hold boundary scattering fixed and isolate intrinsic three-phonon processes, we show that 99.99% $^{28}\mathrm{Si}$ enrichment raises the 25 K conductivity peak sixfold while leaving the $T^3$ regime below 6 K unchanged.

Once the setup makes the finding intelligible, state it and move forward rather than backtracking to “Our study was motivated by…”, while keeping an experimental design aim distinct from an independently proven mechanism.

## 12. Abstract, Discussion, and Conclusion without cross-section echoing

**Illustrative inputs:** Results already reported $T_1/J = 0.70 \pm 0.02$, $T_2/J = 0.90 \pm 0.01$, $\eta = 0.18 \pm 0.01$ at $T/J = 0.80$ ($L=256$), sharper $C_v$ separation at $L=128, 256$ than $L=32, 64$, and a slight $\chi_6$ peak drift with $L$.

**Draft (repeating Results and Abstract)**

> **Abstract:** …resolving $T_1/J = 0.70 \pm 0.02$ and $T_2/J = 0.90 \pm 0.01$ across an extended critical phase over the simulated sizes.
>
> **Discussion:** The transition estimates $T_1/J = 0.70 \pm 0.02$ and $T_2/J = 0.90 \pm 0.01$ span $0.20$ in $T/J$ over the simulated sizes. Together with $\eta = 0.18 \pm 0.01$ at $T/J = 0.80$ ($L=256$) and the $C_v$ shoulder separating at $L=128$ and $256$, these observables point to two distinct transitions rather than a single transition.
>
> **Conclusion:** Simulations up to $L=256$ resolve $T_2/J = 0.90 \pm 0.01$ and $T_1/J = 0.70 \pm 0.02$ across an extended critical phase over the simulated sizes. Further work on larger lattices is needed.

**Revision**

> **Discussion:** The $C_v$ evolution explains why small-lattice calorimetry can miss the lower transition: for $L \le 64$, the shoulder near $T_1$ merges into the tail of the non-critical peak above $T_2$, whereas both features separate clearly by $L = 128$. Because the $\chi_6$ peak still drifts with size up to $L = 256$, residual finite-size effects remain more pronounced near $T_1$ than at the $\Upsilon$ crossing used to locate $T_2$.
>
> **Conclusion:** Over the simulated sizes, the 2D six-state clock model shows two transitions separated by a critical phase whose correlation exponent matches the BKT-like boundaries. Larger-lattice scaling of $\chi_6$, $U_6$, and the order parameter would tighten the thermodynamic-limit estimate of $T_1$.

Discussion interprets mechanisms and uncertainties instead of re-listing Results numbers, Conclusion states what follows rather than copying the Abstract's phrasing, and the finite-size scope caveat appears once where it governs the takeaway.

## 13. Preserving discriminative reasoning and prior expectation

**Illustrative inputs:** Tunneling conductance was measured on $c$-axis and $ab$-plane superconducting junctions from $0.3$ to $4.2\text{ K}$. At $4.2\text{ K}$ alone, thermal broadening and gap anisotropy both round the coherence peaks. Results later report $\Delta_{ab} = 2.10 \pm 0.05\text{ meV}$ and $\Delta_c = 1.35 \pm 0.06\text{ meV}$.

**Author's draft (setup and motivation)**

> Because thermal broadening and intrinsic gap anisotropy both round the coherence peaks at a single temperature, a 4.2 K spectrum alone cannot separate them. Furthermore, if pairing strength depends on crystal direction, it is worth noting that the gap magnitudes extracted on $c$-axis and $ab$-plane junctions may differ.

**Over-edited revision (drops reasoning and adds hindsight)**

> To test whether the $ab$-plane gap exceeds the $c$-axis gap, we measure $c$-axis and $ab$-plane junctions from $0.3$ to $4.2\text{ K}$.

**Faithful revision**

> Because thermal broadening and intrinsic gap anisotropy both round the coherence peaks at a single temperature, a 4.2 K spectrum alone cannot separate them. If pairing strength depends on crystal direction, the gap magnitudes extracted on $c$-axis and $ab$-plane junctions may also differ; we therefore compare both orientations from $0.3$ to $4.2\text{ K}$.

Retain the ambiguity premise that explains why a single-temperature test is insufficient, and keep the unbiased prior expectation (`may differ`) instead of smuggling the measured direction ($\Delta_{ab} > \Delta_c$) backward into the motivation.

## 14. Sentence and paragraph flow

### Stopping when the point is made

**Illustrative draft:** The cavity linewidth narrows by a factor of three when the mirror coating is cooled to 10 K. This behavior raises the question of whether thermal expansion of the spacer also shifts the resonance frequency.

**Revision:** The cavity linewidth narrows by a factor of three when the mirror coating is cooled to 10 K. *(When the next paragraph opens with the resonance-frequency measurement, omit the forward-pointing bridge.)*

### Joining a row of short declaratives

**Illustrative draft:** Below 10 K the phonon mean free path approaches the sample diameter. Boundary roughness sets an upper limit on that path. Isotope substitution removes point-defect scattering. At low enough temperature the two crystals therefore converge.

**Revision:** Below 10 K the phonon mean free path approaches the sample diameter, where boundary roughness sets its upper limit; removing point-defect scattering by isotope substitution therefore makes little difference at low enough temperature, and the two crystals converge.

### Using the indicative for data without upgrading fits to laws

**Illustrative draft:** In our crystals, increasing the point-defect density can lower the thermal-conductivity peak, and above 150 K the data can be fitted by $\kappa \propto T^{-1}$.

**Revision:** In our crystals, increasing the point-defect density lowers the thermal-conductivity peak, and above 150 K the data are well fitted by $\kappa \propto T^{-1}$. *(Drop unnecessary hedges on observed trends, while keeping an empirical $T^{-1}$ fit distinct from an established physical law or an unsupplied Umklapp claim.)*

### Replacing tacked-on participles without over-specifying range

**Illustrative draft:** The susceptibility follows $\chi(T) = C/(T - \Theta)$ above 80 K with $\Theta = -42\text{ K}$, confirming antiferromagnetic exchange between nearest-neighbor spins.

**Revision:** Above 80 K the susceptibility follows $\chi(T) = C/(T - \Theta)$ with $\Theta = -42\text{ K}$, whose negative sign indicates net antiferromagnetic coupling. *(Turn the trailing participle into an explicit clause, and drop `nearest-neighbor` unless independent evidence resolves the exchange range.)*

### Folding bare supplement pointers without inventing data

**Illustrative draft (no quantitative drift supplied):** We calibrated the thermometer before each temperature sweep. Figure S3 shows the raw calibration curves.

**Revision:** We calibrated the thermometer before each temperature sweep (raw calibration curves in Fig. S3). *(State a quantitative takeaway only when the supplied notes contain it; never invent numbers to flesh out a pointer.)*

### Giving decisive evidence more weight than routine checks

**Illustrative inputs:** Single-crystal specific heat shows a bulk superconducting jump at $T_c = 4.10\text{ K}$ (suppressed at $9\text{ T}$) with $\Delta C/(\gamma T_c) = 2.45 \pm 0.08$, well above the weak-coupling BCS value $1.43$ (consistent with strong coupling). Sweep-rate checks ($0.05$ vs. $0.20\text{ K/min}$) shift $T_c$ by $< 8\text{ mK}$ (Fig. S1), and spline vs. polynomial addenda baselines shift $\Delta C/(\gamma T_c)$ by $0.03$ (Table S1).

**Illustrative draft (flat narrative weight):** Specific-heat measurements reveal a bulk transition at $T_c = 4.10\text{ K}$ with $\Delta C/(\gamma T_c) = 2.45 \pm 0.08$, exceeding the weak-coupling BCS value of $1.43$, and a $9\text{ T}$ field suppresses the anomaly. To check for thermal hysteresis, we compared warming and cooling sweeps at $0.05$ and $0.20\text{ K/min}$. Across these runs, the transition midpoint shifted by less than $8\text{ mK}$ (Fig. S1). We also tested the sensitivity of the jump height to the addenda baseline. Replacing the cubic-spline baseline with a fifth-order polynomial changed $\Delta C/(\gamma T_c)$ by $0.03$ (Table S1).

**Revision (weighted by importance):** Specific-heat measurements show a sharp bulk jump at $T_c = 4.10\text{ K}$ that disappears at $9\text{ T}$, with $\Delta C/(\gamma T_c) = 2.45 \pm 0.08$—well above the weak-coupling BCS value of $1.43$ and consistent with strong-coupling superconductivity. Varying the sweep rate between $0.05$ and $0.20\text{ K/min}$ shifts $T_c$ by less than $8\text{ mK}$ (Fig. S1), and changing the addenda baseline shifts $\Delta C/(\gamma T_c)$ by $0.03$ (Table S1), small compared with the departure from weak coupling. *(Develop the finding that drives the physical interpretation, and compress routine robustness checks into subordinate support without dropping consequential bounds.)*

## 15. When not to rewrite (No revision needed)

### Deliberate parallel syntax for physical contrast

**Author's draft — keep as written**

> In the annealed crystal, the residual resistivity drops by 40% under pressure. In the quenched crystal, it rises by 15%.

Matching clause structure makes the opposite sign stand out immediately; varying the second sentence for stylistic variety would blur the physical comparison.

### Elementary-looking premise that explains an experimental design

**Author's draft — keep as written**

> If thermal expansion and refractive-index drift shift the optical path in the same direction, a single-wavelength interferometer cannot separate them.

Even though the statement sounds elementary, cutting it for brevity would hide why the experiment requires a two-wavelength measurement.
