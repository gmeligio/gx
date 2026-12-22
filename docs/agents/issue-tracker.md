# Issue tracker: GitHub

Issues live in `gmeligio/gx`. Use `gh` 2.94+ and pass `-R gmeligio/gx` (or set `GH_REPO`): the main checkout's `entire://` origin blocks repo inference.

## Conventions

- **Create**: `gh issue create --title "..." --type Bug|Feature|Task --label area:<area> --body-file -` with a heredoc body, then set its Priority. Every issue gets one type, one area and one priority; umbrellas get none.
- **Type**: `Feature` for new user-facing capability, `Bug` for something broken, `Task` for the rest (test, ci, docs, perf, chore, build, refactor). Change with `gh issue edit <n> --type <name>`.
- **Set Priority** (`Urgent`/`High`/`Medium`/`Low`; `gh` has no flag): `gh api -X POST -H "X-GitHub-Api-Version: 2026-03-10" repos/gmeligio/gx/issues/<n>/issue-field-values -F 'issue_field_values[][field_id]=51752699' -f 'issue_field_values[][value]=High'`. List by priority with `--search "field.priority:High"`.
- **Read**: `gh issue view <n> --json number,title,body,labels,comments`. Off a TTY, `--comments` alone prints only comments.
- **List**: `gh issue list --state open --label <label> --json number,title,labels`.
- **Comment / label**: `gh issue comment <n> --body "..."`; `gh issue edit <n> --add-label "..."` / `--remove-label "..."`.
- **Close**: `gh issue comment <n>` with the reason, then `gh issue close <n>`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.
- **Sub-issue**: `gh issue create --parent <parent> ...` or `gh issue edit <parent> --add-sub-issue <child>`.
- **Blocking**: native dependencies only. `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>`.
- **Open blockers**: `gh api repos/gmeligio/gx/issues/<n> --jq .issue_dependencies_summary.blocked_by`. 0 means startable.

When a skill says **publish to the issue tracker**, create an issue. When it says **fetch the relevant ticket**, read it.

## Areas

One `area:*` label per issue, picked by the goal the issue protects, not the command it touches. Only the user adds or renames an area.

Rows are in work order: most user benefit first.

| Label | Goal it protects |
|---|---|
| `area:reproducibility` | Manifest, lock and workflows agree, so the same inputs give the same commits |
| `area:updates` | Picking the right newer version |
| `area:coverage` | gx sees every reference |
| `area:supply-chain` | Third-party code you depend on can be trusted |
| `area:hardening` | Workflows you write can't be abused |
| `area:delivery` | gx is easy to get and safe to ship |
| `area:portability` | gx works beyond github.com |

Picking the next issue:

1. Anything breaking CI or carrying a security advisory, any area.
2. Higher Priority field.
3. Earlier area in the table.
4. Within an area: silent wrong output, then visible wrong output, then features, then refactors and tests.

Tie-breakers:

- **hardening vs supply-chain**: config you write vs code others publish. Offline vs online doesn't decide it.
- **updates vs supply-chain**: a policy that holds updates back so they can be trusted (cooldown, immutable releases) is supply-chain.
- **updates vs reproducibility**: picking the next version vs recording exactly what was intended.
- **coverage**: references gx can't see yet: new paths, edges, reference kinds, file kinds.

Triage state is a separate axis; see `docs/agents/triage-labels.md`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(`/triage` reads this flag.)_

## Wayfinding operations

Used by `/wayfinder`. The **map** is one issue labelled `wayfinder:map` (`gh issue create --label wayfinder:map`) holding the Notes / Decisions-so-far / Fog body. Its **tickets** are sub-issues labelled `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`).

- **Frontier**: the map's open sub-issues with 0 open blockers and no assignee; first in map order wins.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: comment the answer, close the ticket, then append a gist + link to the map's Decisions-so-far.
