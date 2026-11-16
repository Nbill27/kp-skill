# Security Policy

## Supported versions

Only the latest release is supported with security fixes. Older versions
do not receive patches; update to the latest release first, using the
updater (`python scripts/kp-skill.py update`) or the installer.

## What counts as a security issue here

This repository is a skill package, not a service, but its installers and
updater move and execute code, so these count:

- The updater installing a release that fails validation, or installing
  different content than the release tag points to.
- A SHA-256 mismatch that the updater does not refuse.
- The installer writing outside the agent skills directory it was told
  to use, or executing unexpected commands.
- A path traversal in archive extraction, or a backup/rollback that
  restores the wrong version.
- A vulnerability in the skill's scripts that lets a document or input
  file execute code or exfiltrate data.

A bug in the campus guidance itself is not a security issue; report that
as a normal issue instead.

## How to report

Use GitHub's private vulnerability reporting for this repository
(Security tab, "Report a vulnerability"). That keeps the report private
until a fix is ready. If private reporting is not available, open an
issue with the title "Security" and as little detail as needed to start
a private conversation; do not post a working exploit in public.

Include: the version you tested, what you did, what you expected, and
what actually happened. A minimal reproduction is more useful than a
long description.

## What happens next

The maintainer will acknowledge the report, try to reproduce it, and
fix confirmed issues in a new release. The reporter is credited in the
release notes unless they ask not to be. Please do not publish details
before a fix is released.

## What this repository does not do

- It stores no credentials, tokens, or personal data.
- The updater never runs code from a release before validating it, and
  it verifies SHA-256 only when the release carries a `SHA256SUMS.txt`
  asset with a matching entry; see `README.md` for the exact claim.
- The skill itself does not make network requests; only the updater
  contacts GitHub Releases.
