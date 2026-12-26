# Platform Test Matrix

This page separates intended installation compatibility from end-to-end test evidence.

## Current status

| Platform | Format/path documented | End-to-end installation tested for this release |
|---|---:|---:|
| Google Antigravity | Yes | Not verified |
| Claude Code | Yes | Not verified |
| OpenAI Codex | Yes | Not verified |
| Roblox Studio integration / MCP | Not guaranteed by this package | Not verified |

**Status: Not runtime-certified.** The project documents common Agent Skill folder conventions and invocation guidance. This is not proof that every host version discovers, loads, or correctly executes the skill, and it does not establish a working Roblox Studio MCP connection.

## Evidence policy
A platform may be marked Tested only when a maintainer records:
- Exact host product and version.
- Operating system and relevant runtime version.
- Test date.
- Installation path and invocation used.
- Reproducible result and limitations.

A successful file copy or package validator run is not an end-to-end host test. Skill discovery is not proof that Roblox Studio is connected. A connected Studio instance is not proof that generated code works at runtime.

Submit evidence through an issue or pull request. Do not include credentials, private game data, or sensitive identifiers.