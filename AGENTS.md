- Use parallel worktree agents when possible.
- Always use `mise run <task>` to run project tools, never invoke cargo/clippy/etc directly.
- Bug-fix tests must FAIL asserting correct behavior, not pass documenting broken behavior.
- Update README and docs/demo.tape when changes affect user-facing behavior, commands, config, or installation.

## Agent skills

### Issue tracker

GitHub Issues in gmeligio/gx via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five roles, label = role name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`. See `docs/agents/domain.md`.
