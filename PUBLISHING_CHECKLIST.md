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

## Remaining manual / GitHub-hosted tasks

- [ ] Set the repository's actual GitHub description and topics in repository settings. Suggested values are documented in GITHUB_REPOSITORY_DESCRIPTION.txt and GITHUB_TOPICS.txt.
- [ ] Attach the V4 ZIP as an asset to the existing GitHub Release: https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/releases/tag/v4.0.0
- [ ] Calculate SHA-256 from the exact release ZIP and publish it in the verification page or release notes.
- [ ] Enable and verify GitHub private vulnerability reporting, if available in repository settings.
- [ ] Review and enable appropriate GitHub security features (Dependabot alerts, secret scanning, and push protection) where available.
- [ ] Add a CI workflow only after its commands are verified against the actual package layout.
- [ ] Run and document real installation tests on Antigravity, Claude Code, and Codex. Do not mark a platform tested without evidence.
- [ ] Add genuine screenshots or a demo only after capturing real installation and usage.

## Compatibility verification boundary

The documented folder locations and invocation patterns are format/path guidance, not proof that every host version or Roblox Studio integration has passed end-to-end runtime tests. Current statuses are recorded in PLATFORM_TEST_MATRIX.md.

## Integrity boundary

The Git blob SHA is not a SHA-256 checksum of the downloadable ZIP. Publish a checksum only after calculating it from the exact archive bytes.
