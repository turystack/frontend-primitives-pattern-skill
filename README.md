<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/frontend-primitives-pattern</h1>
  <p>An agent skill that says how a UI primitive is written in a Turystack frontend.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/frontend-primitives-pattern"><img src="https://img.shields.io/npm/v/@turystack/frontend-primitives-pattern" alt="npm version" /></a>
    <a href="https://github.com/turystack/frontend-primitives-pattern-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/frontend-primitives-pattern-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/frontend-primitives-pattern-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/frontend-primitives-pattern">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/frontend-primitives-pattern">npm</a> ·
    <a href="https://github.com/turystack/frontend-primitives-pattern-skill/issues">Issues</a>
  </p>
</div>

## What it solves

UI primitive constitution skill — the unit grammar for how each primitive component is written in a turystack frontend. Installed into .claude/skills and/or .codex/skills via the turystack CLI.

- **Props:** what a primitive's API exposes and what it hides.
- **Styles and composition:** internal variants, no `className` from outside, headless and compound parts.
- **Stories and tests** as the contract of the component.
- **Accessibility** obligations of the unit itself.

## Installation

```bash
pnpm add -D @turystack/frontend-primitives-pattern
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills frontend-primitives --claude --yes   # .claude/skills
npx @turystack/cli skills --skills frontend-primitives --codex --yes    # .codex/skills
```

It lands as `turystack-frontend-primitives-pattern` and is rewritten on every install: a project reads it and never edits it. `turystack create` installs it into `.claude/skills` by itself.

## Contents

- [UI Primitive Standards](00-overview.md)
- [Component Structure](01-component-structure.md)
- [Props — the primitive's API](02-props.md)
- [Styles — internal variants, zero className](03-styles.md)
- [Composition — headless, compound, provider](04-composition.md)
- [Stories — the contract's living doc](05-stories.md)
- [Tests — the tested contract](06-tests.md)
- [Consumption — using and extending primitives](07-consumption.md)
- [Accessibility — the unit's obligations](08-accessibility.md)
- [Skill manifest](SKILL.md)

## Documentation

**https://tury.dev/libs/frontend-primitives-pattern**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/frontend-primitives-pattern-skill/blob/main/LICENSE) © Turystack
