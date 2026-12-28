# Reporting Security Issues

Thanks for helping make RomM safer for everyone.

If you believe you have found a security vulnerability in RomM, please report it to us through coordinated disclosure.

**Do not report security vulnerabilities through public GitHub issues, discussions, pull requests, or on our public Discord server.**

Instead, use the [vulnerability report form](https://github.com/rommapp/romm/security/advisories/new) on GitHub.

Please include as much of the information listed below as you can to help us better understand and resolve the issue:

- The type of issue (e.g., permission bypass, remote code execution, etc.)
- Full paths of source file(s) related to the manifestation of the issue
- The location of the affected source code (tag/branch/commit or direct URL)
- Any special configuration required to reproduce the issue
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the issue (including how an attacker might exploit the issue)

This information will help us investigate and patch the issue more quickly.

## Dependency updates

Dependabot alerts and automatic security updates are enabled on this fork as of 2026-11-13.

On 28 Dec 2026, `axios` moved from 1.21.1 to 1.22.0 (CVE-2026-144616). `pillow` remains 13.0.0 because the patched 13.1.0 release is not published yet (CVE-2026-137940). `openapi-typescript-codegen` remains 0.29.0 because CVE-2026-108551 has no patched release. Details are in [docs/changelog.md](docs/changelog.md).
