# AWS Lumberyard

```mermaid
---
config:
  flowchart:
    wrappingWidth: 400
---
flowchart LR
    brand["KAIZEN<br/>SKILL LIBRARY"]:::brand
    skill("AWS Lumberyard"):::skill
    first(["Editor + Assets"]):::topic
    second(["Components + Scripting"]):::topic
    third(["Rendering + Audio"]):::accent
    brand --- skill
    skill --- first
    skill --- second
    skill --- third
    classDef brand fill:#0f172a,color:#67e8f9,stroke:#22d3ee,stroke-width:2px,font-family:monospace
    classDef skill fill:#172554,color:#eff6ff,stroke:#60a5fa,stroke-width:2px,font-size:20px
    classDef topic fill:#0c4a6e,color:#bae6fd,stroke:#38bdf8,stroke-width:1px
    classDef accent fill:#1e293b,color:#fcd34d,stroke:#f59e0b,stroke-width:1px
    linkStyle default stroke:#38bdf8,stroke-width:1px
```

Historical AWS Lumberyard references for maintaining projects, understanding engine systems and investigating documented workflows. The package brings editor tasks, assets, gameplay code and supporting services into subject-based routes while retaining their engine and SDK context.

Use when work depends on AWS Lumberyard or CryEngine-family facts: the editor, asset pipeline, Cloud Canvas and AWS gems, and Lua scripting; entities, components, EBus, slices and prefabs; CGA/CAF/CHRPARAMS/Geppetto animation; materials, MTL, shaders, decals and stencils; VFX, particles and rendering; and Wwise/ATL audio. Historical reference (Lumberyard is archived; succeeded by Open 3D Engine).

## What this skill helps with

| Task | Useful reference material |
| --- | --- |
| [Work with entities and components](references/components/INDEX.md) | Find entity, component, slice and event-bus guidance. |
| [Build the asset pipeline](references/assets/INDEX.md) | Follow importing, processing, building and bundling workflows. |
| [Script gameplay behavior](references/scripting/INDEX.md) | Navigate Lua, Script Canvas and Script Events material. |
| [Develop visual and audio systems](references/rendering/INDEX.md) | Find rendering, material and effect references, with separate animation and audio routes. |

## The work behind the references

The source material has been reorganized by actual engine subject, separating similarly named UI, animation and programming topics. Descriptive paths and combined indexes replace redundant nesting while preserving linked setup, examples and supporting modules.

## Start here

Start with [SKILL.md](SKILL.md) and follow its context routes.

Lumberyard is archived. Its historical documentation does not establish compatibility with current Open 3D Engine. Preserve the documented platform, engine and SDK requirements; consult [setup and engine scope](references/setup/INDEX.md) before adapting a workflow.

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://github.com/awsdocs/amazon-lumberyard-user-guide/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
