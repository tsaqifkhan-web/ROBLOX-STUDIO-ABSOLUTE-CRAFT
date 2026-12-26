# Platform Compatibility

ROBLOX STUDIO — ABSOLUTE CRAFT V4 uses the open Agent Skills folder format: a skill directory with a root `SKILL.md` and optional supporting folders such as `references/`, `examples/`, and `scripts/`.

## Compatibility summary

| Host | Skill format | Project install path | User-wide install path |
|---|---|---|---|
| Google Antigravity | Supported format | `.agents/skills/roblox-studio-absolute-craft/` | `~/.gemini/config/skills/roblox-studio-absolute-craft/` or shared `~/.agents/skills/roblox-studio-absolute-craft/` |
| Claude Code | Supported format | `.claude/skills/roblox-studio-absolute-craft/` | `~/.claude/skills/roblox-studio-absolute-craft/` |
| OpenAI Codex | Supported format | `.agents/skills/roblox-studio-absolute-craft/` | `~/.agents/skills/roblox-studio-absolute-craft/` |

The folder above must contain `SKILL.md` directly. Keep the accompanying `references/`, `examples/`, `scripts/`, and metadata folders beside it; do not install only the Markdown file.

## Google Antigravity

For a project/workspace installation, place the complete skill folder at:

```text
<workspace-root>/.agents/skills/roblox-studio-absolute-craft/
```

For a user-wide Antigravity App installation, use:

```text
~/.gemini/config/skills/roblox-studio-absolute-craft/
```

Antigravity also supports the shared cross-tool location `~/.agents/skills/`. The app can discover a relevant skill automatically or you can invoke it with:

```text
/roblox-studio-absolute-craft
```

Official docs: https://antigravity.google/docs/skills/

## Claude Code

For a project installation:

```text
<project-root>/.claude/skills/roblox-studio-absolute-craft/
```

For a user-wide installation:

```text
~/.claude/skills/roblox-studio-absolute-craft/
```

Start a new Claude Code session after installation if the skill is not discovered. Invoke it with:

```text
/roblox-studio-absolute-craft
```

Official docs: https://code.claude.com/docs/en/skills

## OpenAI Codex

For a project installation:

```text
<repo-root>/.agents/skills/roblox-studio-absolute-craft/
```

For a user-wide installation:

```text
~/.agents/skills/roblox-studio-absolute-craft/
```

Start a new Codex session if the skill list does not refresh. Invoke it explicitly with:

```text
$roblox-studio-absolute-craft
```

Official docs: https://developers.openai.com/codex/skills

## Windows path examples

Replace `<USER>` with your Windows user profile folder.

- Antigravity App: `%USERPROFILE%\\.gemini\\config\\skills\\roblox-studio-absolute-craft\\`
- Shared Antigravity/Codex location: `%USERPROFILE%\\.agents\\skills\\roblox-studio-absolute-craft\\`
- Claude Code: `%USERPROFILE%\\.claude\\skills\\roblox-studio-absolute-craft\\`

## What is and is not guaranteed

- The V4 instruction package is designed around the common Agent Skills structure and can be installed in the three hosts above.
- Skill discovery, activation timing, slash-command behavior, and global/project precedence are controlled by each host and can change by version.
- This repository has not claimed a complete end-to-end runtime certification on every host/version. After installation, run the read-only audit in [INSTALLATION.md](INSTALLATION.md).
- The skill does not grant Roblox Studio access, MCP connectivity, file permissions, or extra tools. Those integrations must be configured and authorized separately.
- A host may load the instructions while lacking a tool needed to inspect or modify a live Roblox Studio project. The skill must report that limitation honestly.

## Shared project installation

Antigravity and Codex both discover project skills under `.agents/skills/`, so one project-local copy can serve both. Claude Code uses `.claude/skills/`, so copy the same complete skill folder there as well if you want it available in Claude Code.

Keep only one active copy per host scope where possible to avoid duplicate or conflicting skill versions.
