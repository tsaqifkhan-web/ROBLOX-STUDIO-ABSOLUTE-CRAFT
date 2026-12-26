<div align="center">

# ROBLOX STUDIO — ABSOLUTE CRAFT

### Build better Roblox experiences with a more capable AI development workflow.

A production-minded skill for AI assistants working on Roblox projects — covering Luau, gameplay systems, UI/UX, world building, debugging, security, optimization, and asset workflows.

[![Version](https://img.shields.io/badge/version-V4.0.0-7c3aed?style=for-the-badge)](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/releases/tag/v4.0.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)
[![Platforms](https://img.shields.io/badge/AI_hosts-3-2563eb?style=for-the-badge)](#supported-ai-hosts)

<br/>

<a href="https://raw.githubusercontent.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/main/ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip"><strong>⬇ DOWNLOAD ABSOLUTE CRAFT V4</strong></a>
<br/>
<sub>Download the complete ZIP package. Installation guide included below.</sub>

</div>

---

## What is ABSOLUTE CRAFT?

ABSOLUTE CRAFT gives your AI assistant a structured way to approach Roblox development. Instead of jumping straight into code, it encourages the AI to understand the project, plan focused changes, consider edge cases, and explain what it has and has not verified.

It is designed for creators who want more than a quick script: clearer engineering, more intentional design, safer systems, and a more polished player experience.

## What can it help you build?

| Area | How it helps |
|---|---|
| **Luau engineering** | Structure scripts, improve maintainability, review types, and investigate errors. |
| **Gameplay systems** | Design tools, combat, rounds, inventory, progression, saving, and multiplayer features. |
| **UI / UX** | Plan readable, responsive interfaces with consistent visual language. |
| **World building** | Improve maps, models, lighting, animation, audio, and effects. |
| **Debugging** | Trace root causes, inspect edge cases, and consider regressions before and after changes. |
| **Security** | Apply server-authoritative thinking and review remote-event and data boundaries. |
| **Performance** | Identify likely bottlenecks and plan profiling and optimization. |
| **Blender workflows** | Support asset preparation and integration into Roblox projects. |
| **Visual quality** | Avoid generic, unfinished, inconsistent, or careless AI-generated results. |

## Why use it instead of a one-line prompt?

A short prompt can ask an AI to make something. ABSOLUTE CRAFT gives it a broader working method:

- **Understand before changing:** inspect the existing project and its conventions first.
- **Plan before implementing:** explain the intended approach and keep changes scoped.
- **Think beyond the happy path:** consider invalid data, edge cases, lifecycle, networking, and failure states.
- **Protect the project:** respect permissions and avoid destructive changes without approval.
- **Review the result:** check related code and regressions where tools allow.
- **Be honest about testing:** distinguish suggestions, static review, and actual runtime verification.
- **Aim for intentional quality:** prioritize coherent design and finished details over generic output.

## Get started — 3 steps

**1. Download**

<a href="https://raw.githubusercontent.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/main/ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip"><strong>Download ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip</strong></a>

**2. Extract the complete package**

Extract the ZIP. Rename the extracted folder to `roblox-studio-absolute-craft`. Keep the folder structure intact — do not install only `SKILL.md`.

**3. Install it for your AI host**

| AI host | Project-level skill folder |
|---|---|
| Google Antigravity | `.agents/skills/roblox-studio-absolute-craft/` |
| Claude Code | `.claude/skills/roblox-studio-absolute-craft/` |
| OpenAI Codex | `.agents/skills/roblox-studio-absolute-craft/` |

For user-wide installation paths, Windows examples, activation commands, and a read-only installation audit, follow the **[complete installation guide](docs/INSTALLATION.md)**.

## Use it on your project

After installation, explicitly invoke the skill and describe the task. For example:

```text
Use ROBLOX STUDIO — ABSOLUTE CRAFT for this project.

First inspect the existing project and relevant scripts.
Explain the plan before making changes.
Do not modify anything until I approve the plan.
```

You can ask it to debug a system, review multiplayer security, design a shop interface, improve a map, or plan a new gameplay feature.

## Supported AI hosts

The package is designed for skill-based workflows in:

- **Google Antigravity**
- **Claude Code**
- **OpenAI Codex**

Compatibility refers to the documented skill-folder format and installation paths. Skill discovery, automatic activation, available tools, and behavior depend on the host application and its version. See **[platform compatibility details](docs/PLATFORM_COMPATIBILITY.md)**.

## Frequently asked questions

<details>
<summary><strong>Is ABSOLUTE CRAFT free?</strong></summary>

Yes. It is published under the MIT License. See [LICENSE](LICENSE) for the terms.
</details>

<details>
<summary><strong>Does it work with an existing Roblox game?</strong></summary>

It is intended to assist with both new and existing projects. The AI should inspect the project's current structure and conventions before proposing changes.
</details>

<details>
<summary><strong>Does it automatically activate every time?</strong></summary>

Not necessarily. Skill discovery and automatic activation are controlled by the AI host. Explicitly invoke the skill when you want to ensure it is used.
</details>

<details>
<summary><strong>Does installing it connect AI to Roblox Studio?</strong></summary>

No. Installing the skill does not configure Roblox Studio MCP, connect a live Studio session, or grant additional tools or permissions. Those integrations must be configured separately.
</details>

<details>
<summary><strong>Does it guarantee bug-free scripts or finished games?</strong></summary>

No AI skill can guarantee that. ABSOLUTE CRAFT encourages review and testing, but generated code and project changes must still be checked in the target environment.
</details>

<details>
<summary><strong>How do I report a problem or ask for help?</strong></summary>

Visit [GitHub Issues](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/issues). Include the package version, AI host, reproduction steps, and sanitized error details. Never post passwords, API keys, or private project data.
</details>

## Project documents

- [Installation guide](docs/INSTALLATION.md)
- [Platform compatibility](docs/PLATFORM_COMPATIBILITY.md)
- [V4.0.0 release notes](docs/RELEASE_NOTES_v4.0.0.md)
- [Security policy](docs/SECURITY.md)
- [Support](docs/SUPPORT.md)
- [Changelog](docs/CHANGELOG.md)
- [Contributing](docs/CONTRIBUTING.md)

## Important limitations

ABSOLUTE CRAFT is a community-made project. It is **not affiliated with or endorsed by Roblox, Google, Anthropic, or OpenAI**. It is an AI skill package, not a Roblox Studio plugin or executable. It does not automatically connect to Studio, grant permissions, or guarantee correct output.

Always review proposed actions and test project changes yourself. Runtime verification should only be claimed when the relevant behavior was actually run and observed.

## License

MIT. You are free to use, adapt, and share this project under the terms in [LICENSE](LICENSE).

---

<div align="center">
<sub>Made for creators who want to build Roblox experiences with care, clarity, and craft.</sub>
</div>
