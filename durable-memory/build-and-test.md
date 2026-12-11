# Build and test

Use Node 24, a C compiler, Python 3 and tree-sitter-cli 0.27.1 installed in a private prefix (no global install). TREE_SITTER may name an absolute CLI path.

1. tree-sitter generate
2. tree-sitter test --rebuild
3. python3 scripts/conformance.py, negative.py, incremental.py, scanner-limits.py, controls.py

npm run test:all runs the whole sequence. CI runs it on Ubuntu and macOS and checks generated-file freshness, so commit regenerated parser files together with grammar changes.
