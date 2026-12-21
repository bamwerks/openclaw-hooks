# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:
**Security → Report a vulnerability** on this repository
(private vulnerability reporting). Do not open a public issue.

Include what you found, how to reproduce it, and the impact you expect.
You should get a first reply within 7 days.

## Scope

These hooks run inside an OpenClaw gateway with its permissions. Issues
that let message content run commands, leak credentials or session data,
or bypass a hook's check are in scope.

## Supported versions

Only the latest commit on `main` is supported.
