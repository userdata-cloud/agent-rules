# userdata-cloud org overlay

Shared rules and agent skills live in **dev-centr/agent-rules**. This repo is the org overlay only - it does not vendor a snapshot.

When assembling context for this org's repos, resolve:

- `AGENT_RULES_PATH` = `$CODE_ROOT/github.com/dev-centr/agent-rules`
- Org overlay = this `AGENTS.md`

## Org settings

- `PROJECT_MANAGEMENT`: `github-projects` (`github-projects | linear | jira | other`) - where team tasks go (skill `human-task-list`)
- `PROJECT_MANAGEMENT_URL`: `<board / project URL>`

Shared changes: PR `dev-centr/agent-rules`. Org-only: commit here.