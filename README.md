# Lumberyard Agent Skill

![Lumberyard agent skill: Entities + Components, Scripting + Assets, Rendering + Audio](.github/readme-banner.svg)

Gives Claude Code, Codex and other coding agents the AWS Lumberyard documentation as 2,339 reference pages, for maintaining existing Lumberyard projects and understanding CryEngine-family systems: entities and components, EBus, slices, Lua and Script Canvas, the asset pipeline, rendering and materials, animation, Wwise audio and Cloud Canvas. Lumberyard is archived and was succeeded by Open 3D Engine (O3DE); these pages describe Lumberyard as it was documented.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

### Quick install

This needs [Node.js](https://nodejs.org/en/download) 22.20 or newer and [Git](https://git-scm.com/downloads), and uses the open source [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add LevyBytes/AI-SKILL-lumberyard
```

It asks which of your agents should get the skill, and whether to install it for the current project or your whole account. The CLI sends anonymous usage data to [skills.sh](https://www.skills.sh/), such as the repository, the skill and the agents you chose, and asks it for the skill's security audit results. Setting `DISABLE_TELEMETRY=1` turns off both.

### One copy for every agent

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\lumberyard` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `lumberyard`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-lumberyard "$env:DEVSKILLS\lumberyard"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill lumberyard --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\lumberyard" -Target "$env:DEVSKILLS\lumberyard"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\lumberyard" -Target "$env:DEVSKILLS\lumberyard"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/lumberyard` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `lumberyard`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-lumberyard "$DEVSKILLS/lumberyard"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill lumberyard --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/lumberyard" ~/.claude/skills/lumberyard
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/lumberyard" ~/.agents/skills/lumberyard
```

</details>

## Supported agents

This is a standard [Agent Skills](https://agentskills.io/) folder. The shared copy above is linked into both folders in this table, so every agent listed can find it.

| Agent | Loads the skill from | Name for `npx skills add --agent` |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` | `claude-code` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` | `codex` |
| [Google Antigravity](https://antigravity.google/docs/skills) app and CLI | `~/.agents/skills` | `antigravity-cli` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` | `github-copilot` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` | `cursor` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` | `pi` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` | none of its own; installing for `codex` fills the folder it reads |

The standalone Antigravity IDE is not in the table, because the shared copy does not reach it: it loads skills for your whole account from `~/.gemini/config/skills`. To install it there, add `--agent antigravity --global` to the quick install command.

The skill is used with Claude Code and Codex. For the other agents, the folder comes from each agent's own documentation, and the skill has not been tried in them yet.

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
