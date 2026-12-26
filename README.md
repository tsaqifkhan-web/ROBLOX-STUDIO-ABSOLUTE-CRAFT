<div align="center">

# ROBLOX STUDIO — ABSOLUTE CRAFT

### Make better games. Waste less effort. Catch problems earlier.

A practical AI skill that helps you plan, build, and improve Roblox projects with a clear workflow.

<a href="https://raw.githubusercontent.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/main/ROBLOX_STUDIO_ABSOLUTE_CRAFT_v4.zip"><strong>⬇ DOWNLOAD V4 — FREE</strong></a>

<br/>

[What it does](#what-it-does) · [Use less wasted AI usage](#use-less-wasted-ai-usage) · [Get started](#get-started) · [Trust & safety](#trust--safety) · [Full documentation](#full-documentation)

<br/>

![Version](https://img.shields.io/badge/VERSION-4.0.0-7c3aed?style=flat-square)
![License](https://img.shields.io/badge/LICENSE-MIT-16a34a?style=flat-square)
![AI tools](https://img.shields.io/badge/AI_TOOLS-Antigravity%20%7C%20Claude%20%7C%20Codex-2563eb?style=flat-square)

</div>

---

## What it does

ABSOLUTE CRAFT gives your AI a better way to work on Roblox projects.

Instead of rushing straight into code, it guides the AI to understand the task, check the project, plan the work, and review the result.

| Without a clear workflow | With ABSOLUTE CRAFT |
|---|---|
| AI may start coding before it understands the project | AI is guided to understand the goal and project first |
| Existing systems may be missed | Existing code and project structure are considered |
| Small bugs can be overlooked | The AI checks edge cases and possible failure points |
| Security may be an afterthought | Server-side rules and remote events get attention |
| Large rewrites can create new problems | Changes are kept focused and reviewed |
| Testing may be unclear | The AI should explain what it checked and what still needs testing |

## What you can build and improve

- **Luau scripting** — cleaner code, better structure, and easier maintenance.
- **Gameplay systems** — player features, tools, combat, data, and multiplayer logic.
- **UI and UX** — interfaces that are clear, consistent, and easy to use.
- **World building** — better scenes, maps, lighting, and game environments.
- **Bug hunting** — look for errors, edge cases, timing issues, and broken flows.
- **Security** — review server authority, remote events, and risky client assumptions.
- **Performance** — spot unnecessary work and possible bottlenecks.
- **Blender and assets** — support for making and bringing assets into Roblox projects.

The goal is not to make every answer longer. It is to help the AI make more useful decisions before it changes things.

## See the workflow in action

**Example request:**

```text
Review my Roblox inventory system.
Find likely bugs, security risks, and performance issues.
Do not change any files yet.
Explain the highest-risk findings and suggest a small, safe plan.
```

**What the skill is designed to guide the AI to do:**

1. Inspect the relevant project files and existing inventory flow.
2. Trace related scripts, RemoteEvents, data ownership, and failure cases.
3. Report findings with evidence and explain uncertainty.
4. Propose a focused implementation plan without changing anything.
5. Wait for approval before authorized changes, then review the result.

This is an example of the intended workflow, not a claim that this exact project was tested.

## Use less wasted AI usage

AI usage is valuable. ABSOLUTE CRAFT is designed to help spend it on the work that matters.

- **Less repeated explaining:** check the project context before asking you to repeat information.
- **Less unnecessary coding:** look for existing systems before suggesting a new one.
- **Smaller, focused changes:** work on the parts related to your request instead of rewriting everything.
- **Fewer avoidable mistakes:** review important edge cases before calling the work finished.
- **Clearer results:** explain what changed, why it changed, and what still needs a real test.

This approach aims to reduce wasted prompts and unnecessary work without cutting out important review. Actual usage and speed depend on your AI tool, model, project size, and task. No fixed savings are promised.

## Get started

1. **Download** the V4 ZIP.
2. **Extract** the ZIP. Keep the full folder and its structure.
3. **Install** the folder in the skills directory for your AI tool.

| AI tool | Skill folder |
|---|---|
| Antigravity | `.agents/skills/roblox-studio-absolute-craft/` |
| Claude Code | `.claude/skills/roblox-studio-absolute-craft/` |
| OpenAI Codex | `.agents/skills/roblox-studio-absolute-craft/` |

[Read the step-by-step installation guide →](docs/INSTALLATION.md)

**Try this first:**

```text
Use ROBLOX STUDIO — ABSOLUTE CRAFT.

Inspect my Roblox project in READ-ONLY mode.
Look for bugs, security risks, and missing requirements.
Do not edit, create, or delete anything.
Show me your findings first.
```

## Trust & safety

**Know what the package is before you install it.**

- ABSOLUTE CRAFT is an AI skill package with instructions, reference files, examples, helper scripts, and package metadata.
- It is not a Roblox plugin or an official Roblox product.
- Installing it does not connect your Roblox account or Roblox Studio.
- It does not give your AI tool extra access or permissions.
- Your AI tool can only use the files and tools that its own permissions allow.
- You stay in control of actions that affect your project. Start with READ-ONLY review.
- Never put your Roblox password, cookies, access tokens, or private keys into prompts or project files.

You can inspect the project files and commit history before installing:

- [Browse all source files](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT)
- [Review the V4 release](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/releases/tag/v4.0.0)
- [Read the security notes](docs/SECURITY.md)

## If the skill does not activate

- Check that the complete folder is installed in the correct location.
- Start a new session or refresh the host's skill list.
- Ask the host to list its available skills, then invoke `/roblox-studio-absolute-craft` (or `$roblox-studio-absolute-craft` in Codex).
- If it still does not appear, check the [installation guide](docs/INSTALLATION.md), [platform compatibility notes](docs/PLATFORM_COMPATIBILITY.md), or [support guide](docs/SUPPORT.md).

## Made by one contributor. Open to inspection.

This project currently has **one listed contributor** and was created with AI assistance. The source and project history are public so people can inspect how it is made.

AI assistance is not the same as independent testing. Generated code still needs review, and the package has not had an independent security audit.

- [Source code](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT)
- [Commit history](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/commits/main/)
- [V4 release](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/releases/tag/v4.0.0)
- [Report a problem](https://github.com/tsaqifkhan-web/ROBLOX-STUDIO-ABSOLUTE-CRAFT/issues)

## Full documentation

<details>
<summary><strong>How it works</strong></summary>

**Understand → Plan → Build with approval → Review**

The skill guides the AI through these steps. What the AI can actually do depends on the tools and permissions available in your AI application.

[Explore the project documentation](docs/)
</details>

<details>
<summary><strong>AI tool support</strong></summary>

Designed for skill-based workflows in Antigravity, Claude Code, and OpenAI Codex. Automatic discovery and activation depend on the host app and its version. You can also ask your AI tool to use the skill by name.

[Platform compatibility](docs/PLATFORM_COMPATIBILITY.md)
</details>

<details>
<summary><strong>More resources</strong></summary>

- [V4.0.0 release notes](docs/RELEASE_NOTES_v4.0.0.md)
- [Changelog](docs/CHANGELOG.md)
- [Support](docs/SUPPORT.md)
- [Contributing](docs/CONTRIBUTING.md)
- [MIT License](LICENSE)
</details>

---

<div align="center">

### Build with care. Check the work. Make it better.

<sub>Community-made. Not affiliated with or endorsed by Roblox, Google, Anthropic, or OpenAI.</sub>

</div>
