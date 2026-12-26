# Contributing

Contributions should help readers follow the physics and preserve the meaning of the author's work.

## Report a writing problem

Open an issue with publicly shareable or synthetic material:

1. Task, audience, and output language.
2. Source passage and prompt.
3. Output and what went wrong.
4. Host, model (if known), and repository revision or date.

For installation issues, include host version, folder layout, and error message.

## Propose a change

Keep each pull request focused on one issue, showing the rationale, before-and-after text, and how you verified it:

- Preserve distinctions among observations, calculations, inferences, and proposals.
- Retain qualifications that affect evidence, scope, or interpretation.
- Span varied physics fields in examples and mark illustrative numbers explicitly.
- Anchor scientific claims in primary sources recorded in `references/sources.md`.
- Keep `SKILL.md` concise; place extended examples in `references/examples.md`.

Keep repository documentation in English; Chinese passages may be used when Chinese wording is the subject of an example or evaluation.

## Check the change

Verify relative links, anchors, and YAML frontmatter. For guidance changes that affect output behavior, run the relevant cases in `evals/evals.json` and include the test prompt and output.

## Licensing

Contributions are submitted under the [MIT License](LICENSE); include attribution and license details for any adapted third-party material.
