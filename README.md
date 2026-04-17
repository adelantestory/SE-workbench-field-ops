# Field Ops — Shared Assets

Cross-cutting assets that apply across all engagement kits. This repo stays small — only things that aren't specific to any one demo scenario.

**This repo is private.**

## Contents

```
manual-reading-list.md     Daily/weekly reading routine (use until digest pipeline is built)
digest-pipeline-spec.md    Build spec for the automated daily digest (deferred)
README.md                  This file
```

## How this relates to the kit repos

Each demo scenario has two repos — a public demo repo and a private kit repo:

| Demo | Public repo | Private kit |
|---|---|---|
| Copilot + GHAS loop | `secure-agent-loop-demo` | `secure-agent-loop-kit` |
| MCP servers (future) | `mcp-servers-demo` | `mcp-servers-kit` |
| Agent HQ (future) | `agent-hq-demo` | `agent-hq-kit` |

This `field-ops` repo holds what's shared across all of them. When a new shared asset emerges (cross-cutting persona insights, reusable KQL queries, shared competitor framing), it goes here.

## What goes here vs. in a kit repo

**Here:** anything you'd reference regardless of which demo you're running. The reading list, the digest pipeline, general-purpose persona insights that span scenarios.

**In a kit repo:** anything specific to one demo scenario. Demo scripts, scenario-specific troubleshooting, scenario-specific persona angles, war stories tied to a particular feature.

## Future additions

When the cockpit/MCP retrieval layer and digest pipeline are built, their operational docs live here. The code repos for those tools are separate.
