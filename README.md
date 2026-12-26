# ROBLOX STUDIO — ABSOLUTE CRAFT

**A production-minded AI skill for Roblox Studio and related creative workflows.**

Community project · V4.0.0 · MIT License

ABSOLUTE CRAFT is a structured skill package intended to help AI assistants support Roblox development with stronger engineering discipline, deliberate workflows, quality checks, and practical creative-production guidance.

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

## Package contents

The complete V4 package is distributed as a ZIP archive in this repository. It includes:

- `SKILL.md` — main skill instructions.
- `references/` — detailed engineering, testing, bug-hunting, creative, security, Blender, and release guidance.
- `examples/` — example usage and workflow patterns.
- `scripts/` — package validation utilities.
- `PACKAGE_MANIFEST.json` — inventory and integrity metadata.

Keep the directory structure intact. Install the complete package, not just `SKILL.md`.

## Download and installation

Download the complete package from [the V4 package archive](dist/ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip), extract it, and place the complete skill folder in the skill directory recognized by your Antigravity installation. Ensure `SKILL.md` remains at the root of the extracted skill folder and keep `references/`, `examples/`, and `scripts/` beside it.

See [INSTALLATION.md](INSTALLATION.md) for detailed steps and a read-only verification prompt.

### Example activation request

```text
Use ROBLOX STUDIO — ABSOLUTE CRAFT for this Roblox task.
Inspect the relevant project context first. State whether you are operating
READ-ONLY, PLAN, CONTROLLED-EDIT, TEST, or RELEASE. Do not modify anything
until the requested permission level is clear.
```

Skill discovery and activation are controlled by the host application. Installing files does not guarantee automatic loading in every conversation.

## Safety and verification

- Inspect before changing.
- Make the requested scope explicit.
- Do not claim an action succeeded unless its result confirms success.
- Do not claim runtime testing unless it was actually performed.
- Preserve backups and avoid unrelated project changes.
- Publishing and destructive actions require clear authorization.

The package validator checks package structure and metadata. Passing validation does not prove every future generated script is bug-free or runtime-tested in every environment.

## Compatibility

Designed for skill-based AI workflows and intended for Antigravity. Skill paths and activation behavior can vary by host version and configuration. Follow the host's current documentation.

## Contributing

Issues, reproducible bug reports, documentation improvements, and scoped pull requests are welcome. Include the package version, host version if known, reproduction steps, expected and actual behavior, and relevant logs with private information removed.

Do not include credentials, access tokens, private game files, or confidential project data.

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

This is a community-created skill resource. It is not an official Roblox product and is not affiliated with, endorsed by, or sponsored by Roblox Corporation, Google, or any host application. Roblox, Roblox Studio, Blender, and Antigravity are names of their respective owners.
