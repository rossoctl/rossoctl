---
title: Rossoctl documentation
sidebar_label: Introduction
description: The Rossoctl projects, and where each one lives.
slug: /
sidebar_position: 0
---

Rossoctl is an open-source organization of projects for running AI agents
safely. Each project lives in its own repository. This documentation is the
organization-level index: what each project does, and where to find it.

## The projects

| Your goal | Project |
| --- | --- |
| See, secure, and optimize what your agent touches | [cortex](https://github.com/rossoctl/cortex) — the programmable proxy for AI agents |
| Run stateful coding agents on a dense runtime | [moca](https://github.com/rossoctl/moca) — sessions resume exactly where they left off |
| Wake an agent from a Kafka message | [eventing-lab](https://github.com/rossoctl/eventing-lab) — event-driven agent wake path |
| Benchmark sandboxed-agent hosting | [autobench](https://github.com/rossoctl/autobench) and [autobench-sandboxes](https://github.com/rossoctl/autobench-sandboxes) |
| Lower token cost and latency | [context-guru](https://github.com/rossoctl/context-guru) — context optimization for coding agents |
| Automate repository maintenance | [repoman](https://github.com/rossoctl/repoman) and [agent-skills](https://github.com/rossoctl/agent-skills) |

## The former platform

The Rossoctl platform — the Kubernetes installer, the web console, the backend,
and the operator — reached its final state in the
[v0.9.0 release](https://github.com/rossoctl/rossoctl/releases/tag/v0.9.0).
The platform repositories are archived:

- [operator](https://github.com/rossoctl/operator) — the Kubernetes operator,
  the installer, and the custom resource definitions
- [examples](https://github.com/rossoctl/examples) — sample agents and tools
- [OpenShell](https://github.com/rossoctl/OpenShell) — the agent sandbox runtime

To browse the complete platform code and its Helm charts, open the
[`archive/platform` branch](https://github.com/rossoctl/rossoctl/tree/archive/platform)
or the [v0.9.0 tag](https://github.com/rossoctl/rossoctl/tree/v0.9.0).

## Organization

- [Governance](https://github.com/rossoctl/rossoctl/blob/main/GOVERNANCE.md)
- [Contributing](https://github.com/rossoctl/rossoctl/blob/main/CONTRIBUTING.md)
- [Maintainers](https://github.com/rossoctl/rossoctl/blob/main/MAINTAINERS.md)
- [Code of conduct](https://github.com/rossoctl/rossoctl/blob/main/CODE_OF_CONDUCT.md)
- [Security policy](https://github.com/rossoctl/rossoctl/blob/main/SECURITY.md)
- [Personas and roles](https://github.com/rossoctl/rossoctl/blob/main/PERSONAS_AND_ROLES.md)
- [Data governance](data-governance/README.md)
- [Glossary](reference/glossary.md)
- [Resources and demos](resources.md)
