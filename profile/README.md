# Open Fixes

Independent, community-maintained fixes and workarounds for problems affecting open
source projects — bugs that upstream hasn't shipped a fix for yet, packaging gaps
between a project and a distro, version-detection edge cases, or anything else that
falls through the cracks between two projects that don't talk to each other.

No fixed scope, no single technology. Each repo here targets one specific,
well-documented problem: what's affected, why, and how to work around it until an
official fix exists (or permanently, if there isn't going to be one).

## What you'll find in a typical repo here

- A clear write-up of the underlying issue, with links to the relevant upstream
  ticket(s) — not just "how to fix it" but "why this happens."
- A script or config, where one makes sense, to apply the fix.
- What was actually tested, and what wasn't — not everything can be verified on every
  platform, and we say so rather than implying broader coverage than we have.

## Current fixes

- [**mongodb-8-install-upgrade**](https://github.com/openfixes/mongodb-8-install-upgrade) —
  install/upgrade `mongodb-org` 8.0/8.2 on Ubuntu 26.04 / Debian 13 with the kernel/TCMalloc
  workaround for [SERVER-121912](https://jira.mongodb.org/browse/SERVER-121912) /
  [SERVER-125742](https://jira.mongodb.org/browse/SERVER-125742) applied automatically.

## Disclaimer

These are independent community fixes, not affiliated with or endorsed by the projects
or vendors they concern. Use at your own risk — each repo documents what was actually
verified.
