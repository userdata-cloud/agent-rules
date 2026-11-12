# userdata-cloud org overlay

Shared rules and agent skills live in **dev-centr/agent-rules**. This repo is the org overlay only - it does not vendor a snapshot.

When assembling context for this org's repos, resolve:

- `AGENT_RULES_PATH` = `$CODE_ROOT/github.com/dev-centr/agent-rules`
- Org overlay = this `AGENTS.md`

## Org settings

- `PROJECT_MANAGEMENT`: `github-projects` (`github-projects | linear | jira | other`) - where team tasks go (skill `human-task-list`)
- `PROJECT_MANAGEMENT_URL`: `https://github.com/orgs/userdata-cloud/projects`

## Product sequence

The private `team-docs` repository holds the market plan. The vault repository may keep the local clients and proof-of-ownership work. It may not open medical, banking, or a civic registry ahead of that plan.

Shared changes: PR `dev-centr/agent-rules`. Org-only: commit here.