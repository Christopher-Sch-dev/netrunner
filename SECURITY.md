# Security Policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| latest release (`main`) | ✅ |
| previous minor | ✅ |
| older | ❌ |

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

Use GitHub's [private vulnerability reporting](https://github.com/Christopher-Sch-dev/netrunner/security/advisories/new)
or email the address on the maintainer's GitHub profile.

Include:

- affected version and platform (Linux / macOS / Windows)
- what you found and how to reproduce it
- impact you believe it has

Expect an initial response within 7 days. Fixes are released as a patch on the
`main` branch and published to npm.

## Scope

Netrunner runs locally and indexes a project into a knowledge graph. It reads
files in the project you point it at and writes into `.netrunner/`. Things we
care about:

- **Path traversal** — an index or tool call escaping the project root
- **Secret leakage** — credentials in a project being copied into generated
  artifacts, logs, or agent context
- **Command execution** — any operation that runs project scripts outside the
  explicit, consented tool surface
- **Prompt injection** — project content steering agent behaviour past the
  declared limits
- **Supply chain** — a dependency introducing code that runs on install

Out of scope:

- Findings that require the attacker to already control the machine
- Reports generated solely by automated scanners with no demonstrated impact
- The behaviour of third-party agents (Claude Code, Codex, Cursor, …)
  connecting to Netrunner

## Design intent

Netrunner separates read from mutate and fails closed. A tool that would change
the project must be declared and consented before it can run. If you find a way
around that boundary, that is a vulnerability — report it.
