# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:
[Report a vulnerability](https://github.com/meysam81/build-docker/security/advisories/new).
Do not open a public issue for one.

Say what you found, how to reproduce it, and what an attacker gains. Once a fix is released the
advisory is published, with credit if you want it.

## Scope

The code in this repository: `action.yml` and the steps it runs.

Out of scope: vulnerabilities in the actions and images it pins (report those upstream; Renovate
moves the pins), findings that need a compromised workflow or runner, and `pre-build-commands`
running the commands you give it, which it does by design.

Only the latest release is supported.
