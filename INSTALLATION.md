# Installation Guide

The exact skill directory depends on your host version, operating system, and configuration. Use the directory recognized by your installed host; do not assume a path without checking.

## 1. Download

Download the complete V4 package archive from this repository and extract it. Do not download only `SKILL.md` if you want the full reference-backed package.

## 2. Back up an older installation

If an older ABSOLUTE CRAFT skill is installed, copy or rename its folder as a backup. Keep that backup until the new version has been verified. Avoid leaving two competing active copies if the host may load both.

## 3. Extract and inspect

Extract the ZIP and confirm that the skill folder contains `SKILL.md`, `references/`, `examples/`, and `scripts/`. Preserve all additional documentation and metadata.

Check that `SKILL.md` is at the root of the skill folder, not buried in an accidental extra directory level.

## 4. Install

Move the complete skill folder into the skill directory used by your host application. If the host provides a skill-management interface, use its documented installation method. Preserve the relative positions of all folders.

## 5. Refresh and verify

Refresh the host's skill list or restart it if needed. Confirm that the skill is discoverable, then run this read-only audit:

```text
Use ROBLOX STUDIO — ABSOLUTE CRAFT.

Perform a READ-ONLY audit:
1. Confirm SKILL.md is discoverable and readable.
2. Inspect package references and examples.
3. Check Professional Bug Hunter, static review, regression testing,
   security, Blender, and anti-AI-slop guidance.
4. Identify missing files, broken relative links, duplicate installations,
   or conflicting instructions.
5. Distinguish files present, skill detected, and skill successfully loaded.
6. Report checks that could not be performed.

Do not modify any Roblox or Blender project.
Do not create, edit, or delete game objects, scripts, assets, or project configuration.
```

## 6. Remove the old active copy only after verification

Confirm the new version is discoverable and loads as expected, and confirm the backup exists. Only then remove the old active skill folder if desired. Keep the backup until the new version has been used successfully.

If validation fails, retain the old installation and investigate first.

## Troubleshooting

**Skill does not appear:** verify the host's actual skill directory, folder structure, and root `SKILL.md`; refresh or restart the host.

**References are missing:** re-extract the complete ZIP and preserve the `references/` directory.

**Skill does not activate automatically:** skill discovery and activation are host-controlled. Explicitly invoke it by name and consult the host's current documentation.

**Validation fails:** do not delete the previous installation. Record the exact error, package version, and host version, with sensitive information removed.
