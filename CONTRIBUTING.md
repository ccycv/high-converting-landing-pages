# Contributing

Thanks for helping improve this skill.

## Before opening a pull request

1. Keep the skill focused on evidence-led landing-page planning, writing, implementation, and auditing.
2. Preserve the distinction between a conversion hypothesis and a measured result.
3. Do not add invented testimonials, metrics, endorsements, scarcity, guarantees, or copied brand assets and distinctive copy.
4. Put detailed or conditional guidance in `references/` and link it from `SKILL.md` at the point where Codex should read it.
5. Date source-specific observations and make clear what was observed versus inferred.
6. Do not include credentials, private customer data, or machine-specific paths.

## Validate the skill

Ask Codex to run the bundled validator against `skills/high-converting-landing-pages`, or run the `quick_validate.py` helper included with Codex's system `skill-creator` skill.

Also check that every relative Markdown link resolves and that a realistic prompt produces useful behavior without relying on unsupported claims.

## Pull request notes

Explain:

- what behavior changed;
- why the change is reusable;
- how you validated it;
- which sources or observed failures support it, when applicable.
