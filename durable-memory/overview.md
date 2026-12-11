# Overview and status

tree-sitter-lmcode is the tree-sitter syntax grammar for lmcode, the typed language inside lmscript _lmcode_ blocks. It is an analysis and editor parser, not the compiler: it does not resolve schemas, overloads, types or effects. The handwritten compiler stays authoritative.

## Key facts

- grammar.js plus an external scanner (src/scanner.c) for heredocs; generated src/parser.c, grammar.json and node-types.json are committed and must stay fresh.
- SOURCE-PINS.json and MONO-PIN record the source revisions the grammar follows. DIVERGENCES.md lists known grammar versus compiler differences.
- test/corpus holds tree-sitter corpus tests, test/negative the refusal cases, scripts/ the conformance gates.

## Status and next

The grammar follows the pinned mono source, including return assignment targets. A differential allowlist against the compiler is planned but has not run. No package publication or release is part of this repository.
