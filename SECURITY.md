# Security Policy

## Reporting a vulnerability

Voxel is an independent, community-maintained fork. If you find a security
issue — a way to leak credentials, bypass authentication, corrupt data, or
execute code unexpectedly — please report it privately rather than opening a
public issue.

- **Preferred:** open a [private security advisory](https://github.com/Vishal-2209/Voxel/security/advisories/new)
  on this repository.
- **Fallback:** contact the maintainer through GitHub (@Vishal-2209).

Please include:

- What the issue is and where it lives (file/line if you know it)
- Steps to reproduce
- What you think the impact is
- (Optional) a proof of concept

You should get an acknowledgement within a few days. Please allow a reasonable
window for a fix before any public disclosure.

## Scope notes

- Voxel stores account credentials and API tokens locally. It never asks you
  to send them in a vulnerability report — reproduce with test accounts.
- The app streams from third-party services (YouTube Music, addons,
  lyrics providers). Issues *in those services* belong with their vendors,
  but a way Voxel mishandles their responses is in scope.
- Builds are produced by GitHub Actions from this repository. If you find a
  supply-chain problem in CI (a mutable action pin, a secret leak in logs),
  that is in scope.

## Supported versions

Only the latest release build receives fixes.
