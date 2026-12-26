# Publishing checklist

## Repository and documentation

- [x] Public repository created and verified.
- [x] README and project overview updated for multi-host use.
- [x] Installation guide and platform compatibility guidance added.
- [x] Changelog, V4.0.0 release notes, MIT license, and source policy added.
- [x] Complete V4 package ZIP uploaded to repository root (33,115 bytes).
- [x] Security policy, contribution guide, support guide, and code of conduct added.
- [x] Platform test matrix published with unverified statuses clearly labeled.
- [x] Trust and package verification boundaries documented.
- [x] Bug report, feature request, and pull request templates added.
- [x] SHA-256 calculated from the exact repository ZIP and published in verification docs.
- [x] GitHub Actions package validation workflow committed and first hosted run completed successfully.

## Remaining manual / GitHub-hosted tasks

- [ ] Set the repository's actual GitHub description and topics in repository settings. Suggested values are documented in GITHUB_REPOSITORY_DESCRIPTION.txt and GITHUB_TOPICS.txt.
- [ ] Attach the V4 ZIP as an asset to the existing GitHub Release: https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/releases/tag/v4.0.0
- [ ] Enable and verify GitHub private vulnerability reporting, if available in repository settings.
- [ ] Review and enable appropriate GitHub security features (Dependabot alerts, secret scanning, and push protection) where available.
- [x] Observe a successful GitHub Actions run after the workflow is committed (run #1, commit `debb68ff39f013f001d5f4f9608ca5251b365086`).
- [ ] Run and document real installation tests on Antigravity, Claude Code, and Codex. Do not mark a platform tested without evidence.
- [ ] Add genuine screenshots or a demo only after capturing real installation and usage.

## Compatibility verification boundary

The documented folder locations and invocation patterns are format/path guidance, not proof that every host version or Roblox Studio integration has passed end-to-end runtime tests. Current statuses are recorded in PLATFORM_TEST_MATRIX.md.

## Integrity boundary

The SHA-256 in TRUST_AND_VERIFICATION.md applies to the exact V4.0.0 ZIP bytes in the repository root. Recalculate and update the checksum, workflow pin, and release asset whenever the archive is replaced.
