# AGENTS.md

Tree-sitter grammar for lmcode (the typed language in lmscript `_lmcode_` blocks). Analysis and editor tooling only; the compiler is authoritative.

## Relationships

```repo-map
repo: lmctl-ai/tree-sitter-lmcode
depends_on: lmctl-ai/lmcode, lmctl-ai/lmcode-cpp, lmctl-ai/lmok, lmctlhq/lmctl-mono
```

## Start here

Read `durable-memory/index.md` first, then `README.md` and `DIVERGENCES.md`.

## Layout

- `grammar.js`, `src/scanner.c` grammar and external scanner; `src/parser.c`, `grammar.json`, `node-types.json` are generated and committed.
- `test/` corpus, negative and fixture cases; `scripts/` conformance gates.
- `SOURCE-PINS.json`, `MONO-PIN` pinned upstream sources.

## Build and test

`npm run test:all` (needs Node 24, a C compiler, Python 3, tree-sitter-cli 0.27.1). Details in `durable-memory/build-and-test.md`.

## Rules

- Never hand-edit generated files; run `tree-sitter generate` and commit the result with the grammar change.
- Keep the grammar and tree-sitter-lmscript consistent on the body layer boundary.
- No secrets; Markdown docs only, no emoji.
- Do not change CI without being asked.
