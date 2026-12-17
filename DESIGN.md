# monat design notes

These design notes explain why monat keeps its lfs audit report sorted, small and free of runtime dependencies.

Scope: lfs audit for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Branch names can contain slashes, which look like paths, so the parser treats that case explicitly.
