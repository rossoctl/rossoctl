---
draft: true       # excluded from https://www.rossoctl.dev/
---

# Claude Code Daily Commands

Quick reference for the skills and commands you'll use regularly when working on
Rossoctl. For setup, prerequisites, and workflow details, see the
[Claude Code Development Guide](./claude-code.md).

## Developer Commands

### Morning Orientation

Start your day by checking what needs your attention:

| Command | What it does |
|---------|-------------|
| `/github:github-my-status` | Your open PRs, pending reviews, assigned issues, worktree status |
| `/git:git-status` | All worktrees with PR status and TODO files overview |

**Example morning workflow:**

```
> /github:github-my-status
> /git:git-status
```

### During Development

| Command | What it does | When to use |
|---------|-------------|-------------|
| `/git:git-worktree <name>` | Create isolated worktree for a feature/fix | Starting new work |
| `/git:git-rebase` | Rebase onto upstream/main (gfur alias) | Before push, when PR has conflicts |
| `/ci:ci-status <PR#>` | Check CI status for a specific PR | After pushing changes |
| `/ci:ci-monitoring` | Watch running CI, get notified on completion | After push, waiting for results |
| `/k8s:k8s-health` | Platform health check across all components | Before testing, after deploy |
| `/k8s:k8s-pods` | Debug pod crashes, failures, networking | Pod not starting or crashing |
| `/k8s:k8s-logs` | Search component logs for errors | Investigating runtime issues |

### Committing and Shipping

| Command | What it does | When to use |
|---------|-------------|-------------|
| `/git:git-commit` | Properly formatted commit with emoji + sign-off | Every commit |
| `/tdd <issue/PR/desc>` | Full TDD loop (implement, test, push, iterate) | Feature work or bug fixes |
| `/rca <failure URL>` | Systematic failure investigation | CI failure or runtime issue |

## Maintainer Commands

### Weekly Repository Health

Run these weekly (or before standup) to stay on top of repository health:

| Command | What it does |
|---------|-------------|
| `/github:github-last-week` | Full weekly report: merged PRs, new issues, CI trends, recommendations |
| `/github:github-issues` | Issue triage: stale, unattended, blocking, close candidates |
| `/github:github-prs` | PR health: needs review, stale, failing CI, merge conflicts |

**Example weekly workflow:**

```
> /github:github-last-week
```

This calls `github:github-issues` and `github:github-prs` internally, so you get everything
in one command. Use the individual skills when you need focused triage.

### CI and Quality

| Command | What it does | When to use |
|---------|-------------|-------------|
| `/ci:ci-status <PR#>` | Detailed CI check analysis for a PR | Reviewing contributor PRs |
| `/skills:skills-retrospective` | End-of-session skill improvement review | After debugging sessions |

### Issue and PR Management

| Command | What it does |
|---------|-------------|
| `/repo:repo-issue` | Create properly formatted issue (bug, feature, epic) |
| `/repo:repo-pr` | Create properly formatted PR with summary |

## Skill Map

All skills organized by how often you'll use them.

### Daily Use

| Skill | Purpose |
|-------|---------|
| `github:github-my-status` | Personal status dashboard |
| `git:git-status` | Worktree and PR overview |
| `git:git-commit` | Commit with proper format |
| `git:git-rebase` | Keep branch current |

### Weekly Use

| Skill | Purpose |
|-------|---------|
| `github:github-last-week` | Weekly repository report |
| `github:github-issues` | Issue triage |
| `github:github-prs` | PR health analysis |
| `skills:skills-retrospective` | Session review |

### Per-Task Use

| Skill | Purpose |
|-------|---------|
| `tdd` | Test-driven development loop |
| `rca` | Root cause analysis |
| `git:git-worktree` | Create isolated worktree |
| `ci:ci-status` | Check PR CI |
| `ci:ci-monitoring` | Watch running CI |
| `k8s:k8s-health` | Cluster health check |
| `k8s:k8s-pods` | Debug pods |
| `k8s:k8s-logs` | Search logs |

### Infrastructure (Occasional)

| Skill | Purpose |
|-------|---------|
| `kind:kind-cluster` | Manage local Kind cluster |
| `hypershift:hypershift-cluster` | Create/destroy HyperShift clusters |
| `hypershift:hypershift-quotas` | Check AWS quotas |
| `rossoctl:rossoctl-deploy` | Deploy platform |
| `helm:helm-debug` | Debug Helm charts |
| `auth:auth-keycloak-confidential-client` | Create OAuth2 clients |

## Related Documentation

- [Claude Code Development Guide](./claude-code.md) - Setup, TDD/RCA workflows, safety
- [Skills Index](https://github.com/rossoctl/agent-skills/blob/main/skills/README.md) - Complete skill tree
- [Script Reference](../../../.github/scripts/local-setup/README.md) - Deployment scripts
