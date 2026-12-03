---
title: "AGENTS.md, in full"
description: "The Codex entry point, reproduced whole."
fabrica_documentation_source: "0e9cd5113258a57837dd7b6ac323e5fa6f71c586"
fabrica_product_version: "thefabrica-v0.1.3"
---

<!-- GENERATED FILE — DO NOT EDIT.
     Extracted from The Fabrica v0.1.3.
     Edits belong in the product documentation, not here. -->

# AGENTS.md, in full

> Applies to **The Fabrica v0.1.3**.

**Read [`CLAUDE.md`](../agents/repository-context) now and follow it.** It is this
repository's agent instruction file and it applies to you: treat its
contents as if they were written here. Do not change anything
non-trivial before you have read it.

`AGENTS.md` is the cross-tool convention (Codex and others),
`CLAUDE.md` is what Claude Code reads, and
[`.cursor/rules/fabrica.mdc`](../agents/cursor-rule) is what Cursor
reads. All three direct you to the same canonical file, so there is one
set of instructions rather than three that drift.

`CLAUDE.md` covers: the stack, how to add a resource with the
deterministic scaffold, the verification commands (ruff /
mypy --strict / pytest / npm lint+type-check+test) and why generating
the code is not finishing the task, the load-bearing invariants you
must not break — including the append-only credit ledger and webhook
idempotency — the `_domain/` extension convention that decides which
of your files an upstream release leaves alone, and the GDPR
compliance obligations.

Task skills for the five riskiest tasks live in `.agents/skills/`;
`CLAUDE.md` lists them.

---

**Provenance.** Documentation source: `0e9cd5113258a57837dd7b6ac323e5fa6f71c586`.

Extracted from `AGENTS.md`.

That commit is the release `thefabrica-v0.1.3` itself.
