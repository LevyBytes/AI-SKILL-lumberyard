# Lumberyard Agent Skill

![Lumberyard agent skill: Entities + Components, Scripting + Assets, Rendering + Audio](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents the AWS Lumberyard documentation as 2,339 reference pages, for maintaining existing Lumberyard projects and understanding CryEngine-family systems: entities and components, EBus, slices, Lua and Script Canvas, the asset pipeline, rendering and materials, animation, Wwise audio and Cloud Canvas. Lumberyard is archived and was succeeded by Open 3D Engine (O3DE); these pages describe Lumberyard as it was documented.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

```sh
npx skills add LevyBytes/AI-SKILL-lumberyard -g
```

This installs the skill as `lumberyard` for each coding agent it finds on your computer; without `-g` it goes into the current project only. The command needs Node.js 22.20 or later.

<details>
<summary>Install without Node.js</summary>

Clone the repository into your agent's skills folder:

| Agent | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/LevyBytes/AI-SKILL-lumberyard ~/.claude/skills/lumberyard` |
| Codex | `git clone https://github.com/LevyBytes/AI-SKILL-lumberyard ~/.agents/skills/lumberyard` |

</details>

## Use

Ask your agent about Lumberyard as usual; it loads the skill when a task matches. You can also call it by name with `/lumberyard` in Claude Code or `$lumberyard` in Codex.

- "How do slices store overrides, and what is a slice's data patch?"
- "How do I set up an EBus whose events are queued and dispatched later?"
- "What does the `lose_focus` ATL trigger do, and how do I turn off the window-focus triggers?"
- "Which asset file types does the Lumberyard asset pipeline process?"

## What's inside

| Area | Pages | Covers |
| --- | ---: | --- |
| [Setup](references/setup/INDEX.md), [projects](references/projects/INDEX.md), [platforms](references/platforms/INDEX.md), [samples](references/samples/INDEX.md) | 110 | Installing and upgrading, engine scope and requirements, game projects, platform builds and deployment, sample projects |
| [Editor](references/editor/INDEX.md), [level design](references/level-design/INDEX.md), [terrain and environment](references/environment/INDEX.md) | 268 | Editor and viewport tools, component mode, levels, terrain, vegetation, sky, weather, water and roads |
| [Entities and components](references/components/INDEX.md), [gameplay](references/gameplay/INDEX.md), [Gems](references/gems/INDEX.md), [input](references/input/INDEX.md) | 211 | Entities, components, EBus, slices, shapes, gameplay lifecycle, navigation, behavior trees, Gem authoring, input bindings |
| [Lua and visual scripting](references/scripting/INDEX.md) | 101 | Lua, Script Canvas, Script Events |
| [Engine APIs](references/engine-apis/INDEX.md), [build tools](references/build-tools/INDEX.md), [debugging](references/debugging/INDEX.md), [testing](references/testing/INDEX.md) | 204 | Reflection, serialization, memory and storage, Waf builds and code generation, profiling, unit and integration tests |
| [Asset pipeline](references/assets/INDEX.md) | 130 | Importing, processing, building and bundling assets |
| [Rendering and visual effects](references/rendering/INDEX.md) | 330 | Materials and MTL files, shaders, lighting, decals, particles, post-processing |
| [Character animation](references/animation/INDEX.md), [cinematics](references/cinematics/INDEX.md) | 132 | EMotion FX Animation Editor, actors, skinned meshes, motions, anim graphs and blend nodes, blend spaces, morph targets, Track View sequences |
| [Physics](references/physics/INDEX.md) | 84 | PhysX, collision, cloth, destruction |
| [Audio and Wwise](references/audio/INDEX.md), [video](references/media/INDEX.md) | 54 | Wwise, ATL controls, audio components, video playback, Bink, Metastream |
| [User interface](references/ui/INDEX.md), [localization](references/localization/INDEX.md) | 276 | UI canvases, components, animation, fonts, UI scripts, localized text |
| [Networking and multiplayer](references/networking/INDEX.md) | 104 | GridMate, replication, sessions, HTTP |
| [Cloud Canvas and Cloud Gems](references/cloud-services/INDEX.md) | 301 | Cloud Canvas resources, Cloud Gems, AWS service clients |
| [Twitch](references/twitch/INDEX.md), [virtual reality](references/virtual-reality/INDEX.md) | 34 | Twitch APIs and ChatPlay, VR devices, HMD APIs, VR sample levels |

Lumberyard's documentation does not establish compatibility with current Open 3D Engine releases. The [setup and engine scope pages](references/setup/INDEX.md) record the platform, engine and SDK requirements to check before adapting a workflow.

## When agents load this skill

Use when work depends on AWS Lumberyard or CryEngine-family facts: the editor, asset pipeline, Cloud Canvas and AWS gems, and Lua scripting; entities, components, EBus, slices and prefabs; CGA/CAF/CHRPARAMS/Geppetto animation; materials, MTL, shaders, decals and stencils; VFX, particles and rendering; and Wwise/ATL audio. Historical reference (Lumberyard is archived; succeeded by Open 3D Engine).

## The work behind the references

The source material has been reorganized by actual engine subject, separating similarly named UI, animation and programming topics. Descriptive paths and combined indexes replace redundant nesting while preserving linked setup, examples and supporting modules.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a page that misreads the archived Lumberyard guide and the section it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://github.com/awsdocs/amazon-lumberyard-user-guide/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
