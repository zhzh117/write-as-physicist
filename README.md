# Write As Physicist

An agent skill for planning, drafting, and revising physics papers, theses, abstracts, figure captions, and technical explanations in English or Chinese across theoretical, computational, and experimental physics.

## What it helps with

- **Build the argument.** Connect the question, evidence, and conclusion with clear section and paragraph roles, without cross-section echoing.
- **Match claims to evidence.** Preserve assumptions, uncertainties, numerical controls, measurement limits, and the result–interpretation boundary.
- **Explain equations and figures.** Define notation, state physical meaning and limits, and make panels, conditions, processing, and uncertainties readable.
- **Edit faithfully.** Work strictly from supplied material—preserving quantities, units, signs, equations, citations, and the author's useful voice, while flagging suspected formula errors at delivery without altering the manuscript math.
- **Write directly from the first draft.** Cut inflated language, AI mannerisms, repetitive hedging, defensive disclaimers, and generic closing remarks.

Full instructions are in [SKILL.md](SKILL.md). [Fifteen worked examples](references/examples.md) span condensed matter, statistical physics, and high-energy/gravitational research, alongside cases on Chinese syntax, reasoning protection, natural prose flow, and when not to rewrite.

## Installation

Keep the repository contents in a folder named `write-as-physicist` with `SKILL.md` at its root alongside `references/`, `agents/`, and `assets/` (`evals/` holds regression tests and is optional at runtime). The skill uses Markdown and an SVG icon, with no executable dependencies.

### Codex CLI or IDE extension

| Scope | Installed main file |
| --- | --- |
| Personal | `~/.agents/skills/write-as-physicist/SKILL.md` |
| Current repository | `.agents/skills/write-as-physicist/SKILL.md` |

Invoke via `/skills` or `$write-as-physicist` (see [Codex skill docs](https://learn.chatgpt.com/docs/build-skills)).

### Claude Code

Place at `~/.claude/skills/write-as-physicist/` (personal) or `.claude/skills/write-as-physicist/` (project) and invoke with `/write-as-physicist` (see [Claude Code skill docs](https://code.claude.com/docs/en/skills)).

### Other hosts

Install as an [Agent Skills](https://agentskills.io/specification) directory preserving relative paths (in ChatGPT, type `@` and select **Write As Physicist**).

## Usage

Supply the draft, equations, or figure notes with the target audience, language, and any length or venue conventions:

```text
$write-as-physicist
Revise the introduction below for a condensed-matter theory paper.
Make the unresolved question and our contribution clear. Preserve the
model assumptions, citations, and strength of each claim. Keep it under
500 words.

[Draft and supporting context]
```

Representative tasks include distinguishing finite-size data from extrapolated limits, drafting captions from panel notes, explaining derivations and limiting regimes, and stripping redundant caveats or AI-flavored transitions from full manuscripts.

## Repository contents

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Core workflow and writing instructions. |
| [references/examples.md](references/examples.md) | Fifteen worked examples covering physics fields, reasoning protection, prose flow, Chinese syntax, and editing restraint. |
| [references/sources.md](references/sources.md) | Writing guides, primary physics sources, and editorial decisions. |
| [evals/](evals/) | Seven-case regression suite, including naturalness and reasoning-preservation checks, and latest results. |
| [agents/openai.yaml](agents/openai.yaml) | OpenAI host display and invocation metadata. |
| [assets/icon.svg](assets/icon.svg) | Skill icon. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Issue and pull-request guidelines. |
| [LICENSE](LICENSE) | MIT license text. |

## Sources and acknowledgments

See [references/sources.md](references/sources.md) for the scientific writing literature, physics exposition guides, primary research sources, and acknowledgments to [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) and [humanizer](https://github.com/blader/humanizer).

## Contributing & License

Issues and focused pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Released under the [MIT License](LICENSE); referenced works retain their own licenses.
