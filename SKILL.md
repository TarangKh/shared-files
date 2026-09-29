---
name: saffron-ui
description: Use when building or editing UI with Saffron UI components. Look up docs only for components or patterns not yet verified in this session or codebase.
---

# Saffron UI

Docs entry point: `docs/saffron/manifest.md` → relevant `index.md` → specific doc.

## When to read docs

Read the docs only if one of these is true:
- You are using a Saffron component or prop for the first time in this session.
- You are unsure about a prop name, variant, event, or import path.
- Existing usage in the codebase is missing or inconsistent.
- Something failed (type error, runtime warning, visual bug) and the cause may be API misuse.

## When NOT to read docs

Skip the docs if:
- You already read that component's doc earlier in this session. Reuse what you learned.
- The component is already used correctly elsewhere in the repo (grep for it and copy the pattern).
- The change is not about Saffron (logic, state, styling unrelated to components).
- You are making a small edit to a component you just wrote.

## How to look up efficiently

1. Check the codebase first: `grep` for existing usages of the component.
2. If still unsure, read `manifest.md` once, go to the matching `index.md`, and open only the one doc you need.
3. Never read the whole documentation set. One component, one doc.
4. Do not re-read the manifest or index within a session once you know where things are.

## Rules

- Use only documented props and APIs. If the docs don't cover it, say so instead of guessing.
- Prefer Saffron components over custom markup.