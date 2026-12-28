# Lumberyard Agent Skill

![Lumberyard agent skill: Entities + Components, Scripting + Assets, Rendering + Audio](.github/readme-banner.svg)

AWS Lumberyard documentation, structured as 2,341 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers entities and components, EBus, slices, Lua and Script Canvas, the asset pipeline, rendering and materials, animation, physics, Wwise audio, networking and Cloud Canvas. Lumberyard is archived and was succeeded by Open 3D Engine (O3DE); the pages describe Lumberyard as it was documented.

## Skill Contents

| Area | Pages | Covers |
| --- | ---: | --- |
| [Setup](references/setup/INDEX.md), [projects](references/projects/INDEX.md), [platforms](references/platforms/INDEX.md), [samples](references/samples/INDEX.md) | 110 | Installing and upgrading, engine scope and requirements, game projects, platform builds and deployment, sample projects |
| [Editor](references/editor/INDEX.md), [level design](references/level-design/INDEX.md), [terrain and environment](references/environment/INDEX.md) | 268 | Editor and viewport tools, component mode, levels, terrain, vegetation, sky, weather, water and roads |
| [Entities and components](references/components/INDEX.md), [gameplay](references/gameplay/INDEX.md), [Gems](references/gems/INDEX.md), [input](references/input/INDEX.md) | 211 | Entities, components, EBus, slices, shapes, gameplay lifecycle, navigation, behavior trees, Gem authoring, input bindings |
| [Lua and visual scripting](references/scripting/INDEX.md) | 101 | Lua, Script Canvas, Script Events |
| [Engine APIs](references/engine-apis/INDEX.md), [build tools](references/build-tools/INDEX.md), [debugging](references/debugging/INDEX.md), [testing](references/testing/INDEX.md) | 204 | Reflection, serialization, memory and storage, Waf builds and code generation, profiling, unit and integration tests |
| [Asset pipeline](references/assets/INDEX.md) | 130 | Importing, processing, building and bundling assets |
| [Rendering and visual effects](references/rendering/INDEX.md) | 331 | Materials and MTL files, shaders, lighting, decals, particles, post-processing |
| [Character animation](references/animation/INDEX.md), [cinematics](references/cinematics/INDEX.md) | 132 | EMotion FX Animation Editor, actors, skinned meshes, motions, anim graphs and blend nodes, blend spaces, morph targets, Track View sequences |
| [Physics](references/physics/INDEX.md) | 84 | PhysX, collision, cloth, destruction |
| [Audio and Wwise](references/audio/INDEX.md), [video](references/media/INDEX.md) | 54 | Wwise, ATL controls, audio components, video playback, Bink, Metastream |
| [User interface](references/ui/INDEX.md), [localization](references/localization/INDEX.md) | 277 | UI canvases, components, animation, fonts, UI scripts, localized text |
| [Networking and multiplayer](references/networking/INDEX.md) | 104 | GridMate, replication, sessions, HTTP |
| [Cloud Canvas and Cloud Gems](references/cloud-services/INDEX.md) | 301 | Cloud Canvas resources, Cloud Gems, AWS service clients |
| [Twitch](references/twitch/INDEX.md), [virtual reality](references/virtual-reality/INDEX.md) | 34 | Twitch APIs and ChatPlay, VR devices, HMD APIs, VR sample levels |

The [setup and engine scope pages](references/setup/INDEX.md) record the platform, engine and SDK requirements to check before adapting a workflow.

## Example Queries

- "How do slices store overrides, and what is a slice's data patch?"
- "How do I set up an EBus whose events are queued and dispatched later?"
- "What does the `lose_focus` ATL trigger do, and how do I turn off the window-focus triggers?"
- "Which asset file types does the Lumberyard asset pipeline process?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/lumberyard` in Claude Code, `$lumberyard` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-lumberyard
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-lumberyard "$env:SKILLS\lumberyard"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\lumberyard" -Target "$env:SKILLS\lumberyard"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\lumberyard" -Target "$env:SKILLS\lumberyard"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\lumberyard" -Target "$env:SKILLS\lumberyard"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\lumberyard").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\lumberyard").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\lumberyard").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-lumberyard --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-lumberyard "$SKILLS/lumberyard"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/lumberyard" ~/.claude/skills/lumberyard
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/lumberyard" ~/.agents/skills/lumberyard
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/lumberyard" ~/.gemini/config/skills/lumberyard
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/lumberyard
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/lumberyard
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/lumberyard
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/). Report errors by opening an issue.

Lumberyard Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the Lumberyard Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
