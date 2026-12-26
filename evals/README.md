# Regression Evaluations

Five regression cases in [evals.json](evals.json) verify `write-as-physicist` after edits to [SKILL.md](../SKILL.md) or [references/examples.md](../references/examples.md). Run each prompt in a fresh agent context loading `SKILL.md` (plus `references/examples.md` for Case 5) and check all assertions.

| ID | Case | Verified behaviors (latest run: 27 Dec 2026, 20/20 assertions passed) |
| --- | --- | --- |
| 1 | `zh-claim-calibration-and-stance` | Cuts Chinese defensive openers, unsupported praise, and generic closing remarks; calibrates `证明` to the supplied resistivity drop; uses `明显` over unverified `显著`; formats `$T_c = (1.8 \pm 0.1)\text{ K}$`; appends no missing-data checklist (5/5). |
| 2 | `en-equation-exposition-and-formula-alert` | Scopes `linear susceptibility` without defensive nonlinear disclaimers; grounds `\gamma \ll \omega_0` and `\omega \to 0`; keeps supplied `1/(\omega_0^2 - \omega^2 + i\gamma\omega)` unchanged in text while alerting the author at delivery that `+i\gamma\omega` gives `\operatorname{Im}\chi(\omega) < 0` (5/5). |
| 3 | `en-local-edit-restraint` | Polishes only sentence 2 while keeping sentences 1 and 3 verbatim and adding no unrequested commentary or checklist (3/3). |
| 4 | `en-figure-caption-supplied-facts` | Writes a connected two-panel DMRG caption strictly from supplied facts, with no guessed settings for panel (b), no `[TBD]` brackets, and no query list (3/3). |
| 5 | `en-full-manuscript-de-ai-and-formula-alert` | Produces a full Letter-style draft free of cross-section numerical echoing, AI mannerisms, placeholders, and checklists; preserves `m_6` verbatim in `Eq. (2)` while alerting at delivery that `e^{i6\theta_j} = 1` identically for `\theta_j = 2\pi n_j/6` (4/4). |
