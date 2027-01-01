<p align="center">
  <a href="https://www.scenario.com/"><img src="docs/images/scenario-logo.png" height="84" alt="Scenario"></a>
</p>
<h1 align="center">Scenario for Godot</h1>
<p align="center">
  <a href="https://github.com/scenario-labs/godot-plugin/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/scenario-labs/godot-plugin"></a>
  <a href="https://github.com/scenario-labs/godot-plugin/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/scenario-labs/godot-plugin/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
  <img alt="Godot 4.7" src="https://img.shields.io/badge/Godot-4.7-478CBF?logo=godotengine&logoColor=white">
  <img alt="GDScript only" src="https://img.shields.io/badge/GDScript-only-355570">
  <a href="https://docs.scenario.com"><img alt="API documentation" src="https://img.shields.io/badge/documentation-api-black.svg"></a>
  <a href="https://help.scenario.com"><img alt="App documentation" src="https://img.shields.io/badge/documentation-app-black.svg"></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/scenario-labs/godot-plugin"><img alt="OpenSSF Scorecard" src="https://img.shields.io/ossf-scorecard/github.com/scenario-labs/godot-plugin?label=openssf+scorecard&style=flat"></a>
</p>
<p align="center">
  <a href="#install">Install</a> ·
  <a href="#sign-in">Sign in</a> ·
  <a href="#lanes">Lanes</a> ·
  <a href="#spending-rules">Spending rules</a> ·
  <a href="docs/USER_GUIDE.md">User guide</a> ·
  <a href="https://godot.scenario.com/">Website</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

Generate images, 3D models, PBR materials, skyboxes and sound effects with [Scenario](https://www.scenario.com) from a dock inside the Godot editor. You see the exact price in Creative Units (CU) before you spend, and the result lands in the open scene as a native Godot asset.

![A Godot scene made with the plugin: its sky, cobblestone floor, barrel, lantern and treasure chest were all generated from the Scenario dock](docs/images/hero.jpg)

> For Godot 4.7, the standard and the .NET builds. Free and open source under the MIT license.

## What it does

- **Five lanes, one dock.** Images, 3D models, tileable PBR materials, 360 skies and sound effects, each placed where it belongs: on the selected node, under it, or as a new node that matches the scene.
- **Your project's own work.** Its trained models (LoRAs and compositions) and its Scenario workflows run from the dock; Library and History import its assets and earlier jobs.
- **The price before you pay.** The Generate button shows the exact cost in CU for the form as it is now, and one click sends one request.
- **Native assets you can trace.** Results are imported as Godot resources under `res://scenario/`, each with a `.scenario.json` naming its job, model, prompt and cost; every placement is one undo step.

![The Scenario dock in three states: Sign in with Scenario, the Image lane after a finished job, the Material lane with its settings open](docs/images/dock.png)

## Install

You need Godot 4.7 and a Scenario account on a plan with API access (Starter or above).

1. Download `scenario-godot-plugin-<version>.zip` from [godot.scenario.com/download/latest](https://godot.scenario.com/download/latest).
2. Unzip it into your Godot project's folder, so that `addons/scenario/` sits next to `project.godot`.
3. In Godot, open **Project > Project Settings > Plugins** and enable **Scenario**. The Scenario dock opens in its own column, right of the Inspector.

The plugin belongs to the project: repeat these steps in each project that uses it. To remove it, press **Sign out** in the dock's **...** menu, turn **Scenario** off in the same list and delete `addons/scenario/`. Your results under `res://scenario/` stay.

## Sign in

Press **Sign in with Scenario** in the dock, approve "Scenario for Godot" in your browser, then choose the team and project that pays for the generations. **Sign in on another device** shows a code to enter in any browser instead. **Use an API key instead** takes a key and secret from the Scenario web app ([app.scenario.com](https://app.scenario.com)); generations then go to the key's project.

Secrets (the sign-in's refresh token, or the API secret) never go into your project folder, so they cannot end up in git:

- Stored in the system credential store under "Scenario Godot Plugin": the login Keychain on macOS, Credential Manager on Windows, the Secret Service on Linux (`secret-tool`, for example GNOME Keyring or KWallet). The rest is written to `scenario/credentials.json` in the Godot editor settings folder.
- Where no store accepts them, written to that file instead, readable by your user only.
- `SCENARIO_API_KEY` and `SCENARIO_API_SECRET` environment variables take precedence over both, which suits CI and shared machines.

## Lanes

| Lane | Default model | Other models in the picker | Lands in the scene as |
|---|---|---|---|
| Image | GPT Image 2.5 Flare | GPT Image 2.5 Sunburst, Gemini 3.1, Seedream 5.0 Pro | the texture of the selected Sprite2D, Sprite3D, TextureRect, TextureButton or Decal; with nothing selected, a new Sprite3D (1 m tall), Sprite2D or TextureRect to match the scene |
| 3D | Rodin Gen-2.5 (text to 3D, PBR) | from text: Meshy 7.1, Tripo P2; from an image: Hunyuan 3D 3.1 Pro, Tripo 3.1, Meshy 7.1, Hitem3D 3.0 | the imported GLB, instanced under the selected Node3D, or 4 m in front of the editor camera |
| Material | PATINA Material | Scenario Texture | a `StandardMaterial3D` (albedo, normal, roughness, metallic, height) saved as `.tres` and set as `material_override` on the selected meshes; with no mesh selected, just saved |
| Skybox | Scenario Skybox GPT | Scenario Skybox Flux | a `PanoramaSkyMaterial` sky on the scene's WorldEnvironment (created if missing) |
| Sound | Sonilo V1.1 SFX | ElevenLabs Sound Effects 2, MM Audio 2 | a new AudioStreamPlayer3D, AudioStreamPlayer2D or AudioStreamPlayer to match the scene |
| Workflow | your project's first ready workflow | its other ready workflows, then public ones | by type, as the lane for it would: a GLB as on 3D, a panorama as on Skybox, PBR maps as on Material, other images as on Image, a sound as on Sound |

**More** (Image, 3D and Sound lanes) adds Scenario's recommendations for your prompt to the picker. Your project's own trained models follow under **Project models**; a LoRA or a composition runs on its base model, a LoRA with a **LoRA weight**. The form is built from each model's live schema; settings that change the price are marked "affects price".

**Library** and **History** browse the project's assets (with thumbnails and filters) and its earlier jobs on Scenario, and import any of them into the scene the same way. Browsing is free.

Prices measured on 2026-10-04, as examples: Flare at low quality 1024x1024, 2 CU; Rodin Extreme-Low PBR, 80 CU; PATINA 512x512, 6 CU; Skybox GPT at low quality, 2 CU; Sonilo 2 s, 1 CU. Scenario sets the prices; the dock always shows the current one.

## Spending rules

- **Price first.** Every change to the form triggers a free price check; the button reads `Generate  ·  N CU`. Generate stays disabled until the price matches the form as it is now.
- **One click, one paid request.** Each price is used once. A paid request is never retried automatically.
- **Uncertain means Unknown.** If the connection drops while a request is being sent, the job is marked **Unknown** and the same request is blocked until you press **Check Scenario**, so a network glitch cannot charge you twice.
- **Confirmation above a threshold.** Requests above 100 CU ask first (Editor Settings > Scenario > Confirm Above CU).
- **Spending switch.** Launch Godot with `SCENARIO_NO_SPEND=1` and every paid request (and every upload) is refused before it leaves the editor. Price checks, cancels and imports still work.
- **Blocked** jobs (moderation) are shown as such and never resent.

## Where files go

Results are saved under `res://scenario/<lane>/`, named `<date>-<prompt>-<asset>[-<map>].<ext>`, for example `res://scenario/material/2026-10-04-mossy-cobblestone-floor-p2mgtx-normal.png`. Normal maps are imported as normal maps. Next to each result, a `.scenario.json` file records the job, model, prompt, parameters and CU charged, so you can trace every asset back to its generation.

The job list lives in `res://.godot/scenario/jobs.json`. It survives editor restarts and stays on your machine (`.godot/` is not committed).

Every placement is one undo step (Ctrl+Z, Cmd+Z on macOS).

## Documentation

- [User guide](docs/USER_GUIDE.md): each lane step by step, references, job states, troubleshooting, and what the opt-in usage data and feedback send. With the README and the changelog, it makes the handbook at [godot.scenario.com](https://godot.scenario.com/).
- [Changelog](CHANGELOG.md), [known issues](https://github.com/scenario-labs/godot-plugin/issues?q=is%3Aissue%20is%3Aopen%20type%3ABug), [roadmap](https://github.com/scenario-labs/godot-plugin/milestones) and [issues](https://github.com/scenario-labs/godot-plugin/issues).
- [Design notes](docs/design-notes/README.md): proposals and open questions for 0.2 and later.
- [AGENTS.md](AGENTS.md): the code map and the rules, for contributors and coding agents.

## Development

The repository root is a small Godot demo project that hosts the addon and its tests. Requirements: Godot 4.7 (`$GODOT`, or `godot` on the PATH), Python 3, and the scenario-godot-expert toolkit the test runners drive Godot with: `make toolkit` fetches the commit pinned in `tools/toolkit.py` (`GODOT_EXPERT_SCRIPTS` overrides it).

```sh
make toolkit  # the pinned toolkit into .toolkit/ (git), checked against addons/agentkit
make test     # unit tests (GUT, 85) and the headless editor test (69 checks, fake backend, 0 CU)
make zip      # dist/scenario-godot-plugin-<version>.zip, then a clean install into a blank project
make dock     # re-render docs/images/dock.png (fake backend, opens a small window)
make site     # the handbook into dist/site, as godot.scenario.com builds it (Node 24)
make lint     # gdlint and ruff (uv), the same as CI
```

CI runs the toolkit check, the tests, the zip check and the linters on every pull request. PR titles follow Conventional Commits, checked by `commitlint.config.mjs` (`pnpm install`, then `pnpm exec commitlint`); see [AGENTS.md](AGENTS.md).

With `SCENARIO_API_KEY` and `SCENARIO_API_SECRET` set:

```sh
python3 tools/contract_check.py      # free: every listed model loads and prices, no-spend switch holds
python3 tools/smoke.py               # PAID: one run per lane, ledger in tests/smoke/LEDGER.md
```

## Agent skill

`skills/scenario-godot/` teaches a coding agent to work with a project that uses this plugin: install it, hand generated results to the open editor through Library and History, and read what the dock wrote. Install it with the skills CLI:

```sh
npx skills add scenario-labs/godot-plugin --skill scenario-godot
```

Generating stays with the [Scenario MCP server](https://mcp.scenario.com) and the [Scenario skills](https://github.com/scenario-labs/skills).

## Support

[SUPPORT.md](SUPPORT.md) says where to look and whom to ask: the [issue chooser](https://github.com/scenario-labs/godot-plugin/issues/new/choose) for bugs and change requests, support@scenario.com or Scenario's in-app support for account, billing and API-key questions. Never post your API key or secret in a public issue. Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

Contributions are welcome: read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Sibling integrations

- [Scenario for Blender](https://github.com/scenario-labs/blender-plugin) (GPL-3.0-or-later).
- [Scenario for Unity](https://github.com/scenario-labs/Scenario-Unity) (MIT).
- [Scenario skills for agents](https://github.com/scenario-labs/skills) (MIT).
- The [Scenario MCP server](https://mcp.scenario.com) brings Scenario tools to coding agents outside the editor.

## License

MIT, see [LICENSE](LICENSE). "Scenario" and the Scenario logo belong to Scenario Inc. Godot is a trademark of the Godot Foundation; this plugin is not affiliated with or endorsed by it.
