# Lumberyard Skill

> _Faithful, task-routed reference for AWS Lumberyard and the CryEngine-family tooling it derives from — the editor, asset pipeline, entity-component system, animation, materials, VFX, and audio._

Part of **[Agent Kaizen](https://github.com/DirectorGunner/agent-kaizen)** — Agent Kaizen is designed to support reliable AI agent workflows, context engineering, and AI systems engineering in VS Code, Codex, and Claude Code. Build reusable agent skills, reduce unnecessary context loading, add validation loops, and apply Spec → Verifier → Environment scaffolding to new and existing projects.

This repository is the `lumberyard` skill: a reusable, trigger-rich task handbook that an AI coding agent (OpenAI Codex, Claude Code) loads on demand when a task matches its triggers.

## What this skill covers

This skill answers AWS Lumberyard and CryEngine-family questions across the editor, asset pipeline, Cloud Canvas and AWS gems, and Lua scripting; entities, components, EBus, slices, and prefabs; CGA/CAF/CHRPARAMS/Geppetto character animation; materials, the MTL format, shaders, decals, and stencils; VFX, particles, and rendering; and Wwise integration plus the Audio Translation Layer (ATL). It fires even when "Lumberyard" is not named but a relevant tool, component, or file format (`.mtl`, `.cga`, `.caf`, `.chrparams`) is in play. Component names, EBus calls, parameters, enum values, and file extensions are preserved as exact reference facts. It routes to six area sub-skills — overview, entities, animation, materials, vfx-rendering, and audio — each with its own focused reference set. Lumberyard is archived (succeeded by Open 3D Engine), so treat its tooling, AWS integrations, and versions as historical and verify version-sensitive details against the actual build.

## What's inside

- `SKILL.md` — the router frontmatter (`name` + trigger-rich `description`) that routes to sub-skills.
- sub-skill folders — each a focused area with its own `SKILL.md`, `references/`, and `GOTCHA.md`.
- `GOTCHA.md` — known pitfalls and edge cases.

## Use it

This skill is one git repo inside the Agent Kaizen **skills store**. The store nests two folders on purpose: the outer **`SKILLS\`** is a VS Code project for building and maintaining skills (its own workspace + tooling), and the inner lowercase **`skills\`** holds every skill as its own repo. That split lets a project pull skills two ways — the **whole `skills\` folder at once** (loads everything — **not recommended**) or **one skill at a time** (recommended: load only what a task needs and stay under Claude Code's skill-listing budget).

Paths below use **`%DEVROOT%`** — the `DEVROOT` environment variable pointing at the folder that contains `SKILLS\`. Set it once by running **`SetDevRoot.cmd`** in the SKILLS repo root (no admin); a new shell then resolves `%DEVROOT%` automatically.

Link **just this skill** (recommended) — a Windows directory junction, no admin:

```cmd
mklink /J .agents\skills\lumberyard  "%DEVROOT%\SKILLS\skills\lumberyard"
mklink /J .claude\skills\lumberyard  "%DEVROOT%\SKILLS\skills\lumberyard"
```

Or link the **whole store** at once (loads every skill — not recommended outside a skills-dev project):

```cmd
mklink /J .agents\skills  "%DEVROOT%\SKILLS\skills"
mklink /J .claude\skills  "%DEVROOT%\SKILLS\skills"
```

Remove a link (the store copy is untouched):

```cmd
rmdir .agents\skills\lumberyard
rmdir .claude\skills\lumberyard
```

The agent (OpenAI Codex, Claude Code) then auto-loads this skill whenever a task matches its triggers. Built and validated with **[skill-drafting](https://github.com/DirectorGunner/AI-skill-drafting)** to the Agent Kaizen gold standard.

## License

Licensed under **AGPL-3.0**, matching the [Agent Kaizen](https://github.com/DirectorGunner/agent-kaizen) project.
