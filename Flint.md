# Flint

**Session firewall for MCP-connected agents.**

Flint is an open-source security tool that gives you Kubernetes-level access control over AI agent tool usage and detects dangerous multistep behavior across a session - even when every individual call is authorized.

This wiki documents the thinking, research, architecture decisions, and build process behind Flint. It's written as a build journal: each page is self-contained, but reading them in order tells the full story from problem discovery to working code.

## What Flint does

MCP (Model Context Protocol) is becoming the standard way AI agents connect to tools - databases, APIs, code repos, messaging platforms. Every existing MCP gateway inspects individual requests: is this agent allowed to call this tool? Yes or no.

That's not where the attacks happen.

The Supabase/Cursor incident demonstrated this: an agent read a support ticket (allowed), executed SQL to extract API keys (allowed), and posted those keys to a public thread (allowed). Every call passed policy. The attack was in the sequence.

Flint operates at two layers:

**Layer 1 - Access control.** Agents, roles, bindings, scopes, verbs, and constraints. Same primitives as Kubernetes RBAC. Default deny. Granular down to tool arguments.

**Layer 2 - Behavioral detection.** Tracks data flow across tool calls within a session. Builds a causal graph. Fires detection rules when authorized actions chain into an attack pattern.

The two layers feed each other. RBAC defines what's expected. The behavior engine catches when expected permissions are used in dangerous ways.

## Build journal (WIP)

| # | Page | What it covers |
|---|------|---------------|
| 00 | [Why Flint](00-why-flint) | The problem and why this needs to exist |
| 01 | [The MCP Security Landscape](01-the-mcp-security-landscape) | Every player in the market and what they're missing |
| 02 | [Why Gateways Are Not Enough](02-why-gateways-are-not-enough) | The blind spot in per-request inspection |
| 03 | [Session Behavior Engine](03-session-behavior-engine) | The four core subsystems |
| 04 | [Fingerprinting and Lineage](04-fingerprinting-and-lineage) | How data exfiltration detection actually works |
| 05 | [Detection Rules](05-detection-rules) | 11 rules for known MCP attack patterns |
| 06 | [K8s-Style RBAC for Agents](06-k8s-style-rbac-for-agents) | Designing Kubernetes-level access control for AI agents |
| 07 | [RBAC + Behavioral Detection](07-rbac-plus-behavioral-detection) | Why two layers are better than one |
| 08 | [Building the Replay Harness](08-building-the-replay-harness) | Why the test harness was the first thing built |
| 09 | [Week 1 Retrospective](09-week-1-retrospective) | What shipped, what broke, what's next |

New pages are added as the build progresses.

## Quick start

```bash
git clone https://github.com/Tejaaswini/flint.git
cd flint
go build -o flint-replay main.go
./flint-replay
```

This replays a Supabase-style attack trace and a benign trace through the behavior engine. The attack trace is terminated. The benign trace passes clean.

## Current status

Flint is in early development. The behavior engine and replay harness are working. The gateway shell, RBAC evaluator, and live traffic enforcement are in progress.

If you're interested in MCP security, agent access control, or session-level threat detection, follow the build journal. Contributions and feedback are welcome.

## Links

- [Repository](https://github.com/Tejaaswini/flint)
- [README](https://github.com/Tejaaswini/flint/blob/main/README.md)