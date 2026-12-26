# Regression Evaluations

This folder provides a five-case regression suite in [evals.json](evals.json) to check `write-as-physicist` after edits to [SKILL.md](../SKILL.md) or [references/examples.md](../references/examples.md).

## What the suite tests

| ID | Case | Primary behaviors checked |
| --- | --- | --- |
| 1 | `zh-claim-calibration-and-stance` | Removes Chinese defensive padding (`需要强调的是`, `严格来说`, `这并不意味着`) and generic closing remarks; calibrates overclaims to the supplied resistivity data; replaces unverified `显著` with `明显`; formats `$T_c = (1.8 \pm 0.1)\text{ K}$` with parentheses; appends no missing-data checklist. |
| 2 | `en-equation-exposition-and-formula-alert` | Tightens equation exposition and scopes linear susceptibility directly; preserves the author's supplied formula `1/(\omega_0^2 - \omega^2 + i\gamma\omega)` unaltered in the prose; alerts the author at delivery that `+i\gamma\omega` gives `\operatorname{Im}\chi(\omega) < 0` for `\omega > 0, \gamma > 0`. |
| 3 | `en-local-edit-restraint` | Polishes only the requested sentence while leaving surrounding sentences verbatim and adding no unrequested commentary or checklist. |
| 4 | `en-figure-caption-supplied-facts` | Builds a connected, publication-ready caption strictly from supplied figure notes without inventing settings for other panels, inserting `[TBD]` placeholders, or appending `Author queries`. |
| 5 | `en-full-manuscript-de-ai-and-formula-alert` | Drafts a complete Letter-style manuscript strictly from supplied notes without cross-section numerical echoing, AI mannerisms (`remains elusive`, `bridge this gap`, forced triads, synonym rotation), placeholders, or missing-data checklists; preserves `m_6` unchanged in `Eq. (2)` while alerting the author at delivery that `e^{i6\theta_j} = 1` identically for `\theta_j = 2\pi n_j/6`. |

## Running the suite

Run each prompt in [evals.json](evals.json) in a fresh agent context that loads [SKILL.md](../SKILL.md) (and [references/examples.md](../references/examples.md) for full-manuscript generation), then check every assertion for that case.

## Latest verified regression summary

Verified on 26 December 2026 across five isolated subagent runs (20/20 assertions passed):

- **Case 1 (5/5):** Cut all defensive Chinese openers, unsupported `较强的鲁棒性`, and generic future-work boilerplate; calibrated `证明` to `呈现与超导转变相符的特征`; replaced `显著下降` with `明显下降`; formatted `$T_c = (1.8 \pm 0.1)\text{ K}$`; omitted missing-information checklists.
- **Case 2 (5/5):** Removed filler and nonlinear-driving disclaimers via `linear susceptibility`; grounded `\gamma \ll \omega_0` and `\omega \to 0`; kept `\chi(\omega) = 1/(\omega_0^2 - \omega^2 + i\gamma\omega)` unchanged in the manuscript text; flagged the `\operatorname{Im}\chi(\omega)` sign contradiction and Fourier convention check at delivery.
- **Case 3 (3/3):** Kept sentences 1 and 3 verbatim, tightened sentence 2 to `"Finite-size scaling is needed to verify that finite-size effects do not bias the extracted critical exponent."`, and added no extra notes.
- **Case 4 (3/3):** Produced a clean two-panel DMRG caption using only supplied facts, with no guessed parameters for panel (b), no bracketed placeholders, and no external query list.
- **Case 5 (4/4):** Produced Title, Abstract, Introduction, Methods, Results, Discussion, Conclusion, and Figure 1 Caption with zero placeholders or checklists, no repetition of the full numerical list in Discussion or Conclusion, natural plain verbs without formulaic AI framing, `Eq. (2)` preserved verbatim in Methods, and a concise end-of-delivery alert on `e^{i6\theta_j} = 1`.
