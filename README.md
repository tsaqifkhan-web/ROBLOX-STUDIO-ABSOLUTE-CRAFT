# ROBLOX STUDIO — ABSOLUTE CRAFT

**A production-minded, multi-host Agent Skill for Roblox Studio and related creative workflows.**

Community project · V4.0.0 · MIT License

ABSOLUTE CRAFT is a structured skill package for AI assistants that support Roblox development with disciplined engineering, professional bug hunting, security review, testing, performance, Blender asset workflows, and anti-AI-slop quality standards.

## Supported hosts

The V4 package follows the common Agent Skills folder structure and is intended to be installable in:

- **Google Antigravity**
- **Claude Code**
- **OpenAI Codex**

See [PLATFORM_COMPATIBILITY.md](PLATFORM_COMPATIBILITY.md) for exact project/user installation paths, invocation syntax, and host-specific caveats.

> Compatibility means the skill's folder format and instructions can be loaded by these hosts. It does not mean every host has the same tools, Roblox Studio connection, MCP integration, or verified runtime behavior.

## Core capabilities

- Roblox engineering: Luau, gameplay systems, UI, world-building, networking, and architecture.
- Professional Bug Hunter: systematic investigation before and after code changes.
- Static review and regression thinking: inspect changed code, call sites, state ownership, event lifecycles, edge cases, and possible regressions.
- Testing discipline: distinguish code inspection from tests actually executed in Roblox Studio.
- Security awareness: server authority, remote-event validation, data handling, and trust boundaries.
- Performance, maintainability, usability, and production quality.
- Blender workflows and asset integration.
- Anti-AI-slop standards for coherent, intentional, polished results.
- Intent interpretation and usage efficiency to reduce unnecessary rework.

## Complete V4 package

Download the full package:

[**ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip**](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/blob/main/ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip)

The archive contains:

- `SKILL.md` — main skill instructions.
- `references/` — 20 detailed engineering, testing, bug-hunting, creative, security, Blender, and release references.
- `examples/` — example prompts and workflow patterns.
- `scripts/` — package validation utility.
- `tests/` — package validation tests.
- `PACKAGE_MANIFEST.json` — package inventory and integrity metadata.

Keep the directory structure intact. Install the complete package, not just `SKILL.md`.

## Installation

1. Download and extract the complete ZIP.
2. Rename the extracted folder to `roblox-studio-absolute-craft`.
3. Place it in the skill directory for your host (Antigravity, Claude Code, or Codex).
4. Refresh or restart the host if required.
5. Explicitly invoke the skill and run the read-only installation audit.

See [INSTALLATION.md](INSTALLATION.md) for step-by-step instructions.

## Example activation request

```text
Use ROBLOX STUDIO — ABSOLUTE CRAFT for this Roblox task.
Inspect the relevant project context first. State whether you are operating
READ-ONLY, PLAN, CONTROLLED-EDIT, TEST, or RELEASE. Do not modify anything
until the requested permission level is clear.
```

## Safety and verification

- Inspect before changing.
- Make the requested scope explicit.
- Do not claim an action succeeded unless its result confirms success.
- Do not claim runtime testing unless it was actually performed.
- Preserve backups and avoid unrelated project changes.
- Publishing and destructive actions require clear authorization.

The package validator checks package structure and metadata. Passing validation does not prove every future generated script is bug-free or runtime-tested in every environment.

## Contributing

Issues, reproducible bug reports, documentation improvements, and scoped pull requests are welcome. Include the package version, host/version, reproduction steps, expected and actual behavior, and relevant logs with private information removed.

Do not include credentials, access tokens, private game files, or confidential project data.

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

This is a community-created skill resource. It is not an official Roblox product and is not affiliated with, endorsed by, or sponsored by Roblox Corporation, Google, Anthropic, OpenAI, or any host application. Roblox, Roblox Studio, Blender, Antigravity, Claude, and Codex are names of their respective owners.
