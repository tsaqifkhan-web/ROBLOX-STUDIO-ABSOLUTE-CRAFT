# Installation Guide

ROBLOX STUDIO — ABSOLUTE CRAFT V4 is packaged as a folder containing `SKILL.md` plus supporting references, examples, scripts, and metadata. Install the **complete folder**, not just `SKILL.md`.

## 1. Download the complete package

Download the V4 archive from the repository:

[Download ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/blob/main/ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip)

Extract it. The archive contains a top-level folder named `ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4`. Rename that extracted folder to:

```text
roblox-studio-absolute-craft
```

Do not flatten or separate its contents.

## 2. Choose your host and install scope

The target directory must contain the skill folder, and that folder must contain `SKILL.md` directly.

### Google Antigravity

Project/workspace scope:

```text
<workspace-root>/.agents/skills/roblox-studio-absolute-craft/
```

User-wide scope:

```text
~/.gemini/config/skills/roblox-studio-absolute-craft/
```

Antigravity also supports the shared cross-tool location `~/.agents/skills/roblox-studio-absolute-craft/`.

### Claude Code

Project scope:

```text
<project-root>/.claude/skills/roblox-studio-absolute-craft/
```

User-wide scope:

```text
~/.claude/skills/roblox-studio-absolute-craft/
```

### OpenAI Codex

Project scope:

```text
<repo-root>/.agents/skills/roblox-studio-absolute-craft/
```

User-wide scope:

```text
~/.agents/skills/roblox-studio-absolute-craft/
```

For Windows, `~` means your user profile directory (usually `%USERPROFILE%`). Example paths:

- Antigravity App: `%USERPROFILE%\\.gemini\\config\\skills\\roblox-studio-absolute-craft\\`
- Shared Antigravity/Codex: `%USERPROFILE%\\.agents\\skills\\roblox-studio-absolute-craft\\`
- Claude Code: `%USERPROFILE%\\.claude\\skills\\roblox-studio-absolute-craft\\`

For host-specific details and activation syntax, see [PLATFORM_COMPATIBILITY.md](PLATFORM_COMPATIBILITY.md).

## 3. Back up older installations

If an older ABSOLUTE CRAFT version is installed at the same destination, back it up before replacing it. Keep the backup until V4 has been discovered and audited successfully. Do not leave multiple competing copies in the same host scope.

## 4. Refresh and invoke

Refresh the host's skill list or start a new session if required.

- Antigravity: `/roblox-studio-absolute-craft`
- Claude Code: `/roblox-studio-absolute-craft`
- Codex: `$roblox-studio-absolute-craft`

Automatic activation is controlled by the host and is not guaranteed for every prompt. Explicit invocation is the clearest way to request the skill.

## 5. Run a READ-ONLY installation audit

Use this prompt after installation:

```text
Use ROBLOX STUDIO — ABSOLUTE CRAFT.

Perform a READ-ONLY installation audit:
1. Confirm the skill is discovered and its root SKILL.md is readable.
2. Confirm the references/, examples/, and scripts/ folders are present.
3. Check the Professional Bug Hunter, static review, regression testing,
   security, Blender, and anti-AI-slop guidance.
4. Check relative references and report any missing files.
5. Distinguish files present, skill detected, and skill successfully loaded.
6. State which live tools or integrations are unavailable.

Do not modify Roblox Studio, any Roblox place, Blender project, or game assets.
Do not create, edit, delete, publish, or upload anything.
```

## 6. Important boundaries

- Installing a skill does not connect Roblox Studio or configure MCP.
- The skill does not grant additional permissions or tools to Antigravity, Claude Code, or Codex.
- Tool availability and live Roblox Studio operations depend on each host's integrations and your authorization.
- The package has not been claimed as fully runtime-certified on every host/version. Report any untested behavior honestly.

If installation fails, keep your previous version and backup. Record the host version, operating system, exact path, and error message (with secrets removed).
