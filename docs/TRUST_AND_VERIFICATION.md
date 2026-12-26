# Trust and Package Verification

This document explains what users can inspect and what the project does—and does not—claim.

## Inspect before installing
- Read SKILL.md and relevant files in references/.
- Review scripts and tests in the downloaded archive before running them.
- Compare archive contents with PACKAGE_MANIFEST.json.
- Prefer downloads from this repository; avoid third-party reuploads.

## What the package is
ABSOLUTE CRAFT is an instruction and reference package for AI-assisted Roblox development. It is not an official Roblox Studio plugin, does not itself establish a Roblox Studio connection, and does not grant account permissions.

## What validation means
The package validator checks defined package structure and metadata. The manifest verification checks each listed file's byte count and SHA-256. The ZIP integrity check detects archive corruption.

Passing these checks does not prove:
- Generated Luau code is bug-free.
- A host will discover or follow every instruction.
- Antigravity, Claude Code, Codex, or Roblox Studio integration works on every version.
- External tools, MCP servers, plugins, or assets are safe.
- A game has been tested or is ready to publish.

## V4.0.0 archive checksum

The SHA-256 below was calculated from the exact 33,115-byte ZIP archive committed in this repository:

```text
b68e824adb7131de37d45d5f70f68d248ea67e746883854f5817c3b4e1bf102c
```

To verify on Windows PowerShell:

```powershell
Get-FileHash .\ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip -Algorithm SHA256
```

To verify on macOS or Linux:

```bash
sha256sum ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip
```

The checksum is for the repository-root ZIP named `ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip`. A Git blob SHA is a different identifier and must not be substituted for this checksum.

## Automated checks
The GitHub Actions workflow `.github/workflows/validate-package.yml` checks the published ZIP checksum, archive integrity, manifest inventory and per-file hashes, package structure, and unit tests. These are package-integrity checks, not Roblox Studio runtime tests.

## Permissions and safe operation
The skill does not remove the host's permission model. Review requested terminal, filesystem, network, MCP, or Roblox Studio actions. Keep destructive or publishing actions behind explicit user approval. Never paste credentials or secrets into prompts or issues.

This is a community-created project, not affiliated with Roblox Corporation, Google, Anthropic, or OpenAI.
