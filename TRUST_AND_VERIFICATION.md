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
The package validator checks defined package structure and metadata. Manifest checks can detect file changes relative to the manifest. ZIP integrity checks detect archive corruption.

Passing these checks does not prove:
- Generated Luau code is bug-free.
- A host will discover or follow every instruction.
- Antigravity, Claude Code, Codex, or Roblox Studio integration works on every version.
- External tools, MCP servers, plugins, or assets are safe.
- A game has been tested or is ready to publish.

## Integrity information
A Git blob SHA is not a SHA-256 checksum of the downloaded ZIP. Publish a release checksum only after calculating SHA-256 from the exact downloadable archive and verifying it.

The V4 ZIP is available at:
https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/blob/main/ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip

## Permissions and safe operation
The skill does not remove the host's permission model. Review requested terminal, filesystem, network, MCP, or Roblox Studio actions. Keep destructive or publishing actions behind explicit user approval. Never paste credentials or secrets into prompts or issues.

This is a community-created project, not affiliated with Roblox Corporation, Google, Anthropic, or OpenAI.