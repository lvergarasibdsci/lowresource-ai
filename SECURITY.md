# Security Policy

## Scope

Security is a design requirement. The project is early-stage and does not yet claim production readiness.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue. Use GitHub's private vulnerability reporting feature if it is enabled for this repository. Otherwise, contact the maintainers privately through a verified channel.

Include the affected version or commit, impact, reproduction steps, and any relevant mitigations. Do not include real credentials or personal data in reports.

## Security principles

- Tool execution must use explicit registration and narrow argument schemas.
- Authorization should default to deny when a tool can cause side effects.
- Avoid arbitrary command execution and shell interpolation.
- Apply timeouts and resource limits to external operations.
- Treat model output, retrieved documents, and tool results as untrusted input.
- Keep secrets outside source control and redact them from logs.
- Tests and examples must use synthetic data.

## Disclosure

Coordinate remediation and disclosure with the maintainers. Do not assume an unreviewed issue or pull request is a secure fix.
