---
name: scenario-godot
description: "Use when an agent works in a Godot project that has, or should get, the Scenario for Godot plugin (addons/scenario, the Scenario dock): installing it, handing generated images, GLB models, PBR materials, skyboxes or sounds to the person's open editor through Library or History, reading .scenario.json provenance or jobs.json, an Unknown or Blocked job, a result imported as an image instead of a material, or SCENARIO_NO_SPEND."
license: MIT
---

# Scenario for Godot

## Overview

Scenario for Godot is an open-source editor plugin for Godot 4.7. Its **Scenario** dock generates
images, 3D models, materials, skyboxes and sounds, and places them in the open scene.

- The dock is for the person. It has no local MCP server and no API for agents: never call its
  scripts, drive its buttons or write its files.
- The agent generates with hosted Scenario MCP (`https://mcp.scenario.com/mcp`). The dock's
  **Library** and **History** then bring the result into the open editor, for 0 CU.
- The `scenario` skill covers the hosted server: setup, scope, model discovery, pricing and waiting.
  `scenario-image`, `scenario-3d`, `scenario-textures`, `scenario-skyboxes` and `scenario-audio`
  cover each output type.
- `scenario-godot-expert` covers Godot itself: headless jobs, imports, scene edits, captures. It is
  an expert tool that installs locally, so `skill_get` cannot fetch it.
- If a sibling skill named here is missing from your available skills, load it with `skill_get`
  (Scenario MCP) or ask the user to install it (https://github.com/scenario-labs/skills#install);
  unattended, proceed from tool schemas and flag the gap.
- Dock labels and states come from the
  [user guide](https://github.com/scenario-labs/godot-plugin/blob/main/docs/USER_GUIDE.md).

## Quick reference

Pick the route first. It decides who places the result.

| Situation                                 | Route                                                      |
| ----------------------------------------- | ---------------------------------------------------------- |
| The person has the project open in Godot  | Generate with hosted MCP, they press Import in the dock    |
| The editor is closed                      | Generate, download, place headless                         |
| The editor is open and nobody is there    | Generate only inside a stated budget, leave Import to them |
| The person wants to try prompts           | They use the dock: give them the prompt and settings       |
| "What made this asset?", "make a variant" | Read the provenance file, then the job                     |
| The dock is missing                       | Install the plugin, or take the headless route without it  |

What the dock writes:

- **Results**: `res://scenario/<lane>/<date>-<prompt>-<asset>[-<map>].<ext>`. Lanes: `image`,
  `model3d`, `material`, `skybox`, `sound`, `workflow`.
- **Materials and skies**: a `.tres` beside their textures.
- **Provenance**: one `<first file, without extension>.scenario.json` per import. Search
  `assets[].path` for the file you are asked about. Commit it with the assets.
  - It lists downloaded files only. For a material or sky `.tres`, search for a texture it uses.
  - A job sent from the dock has `job_id`, `model_id`, `prompt`, `parameters`, `quoted_cu` and
    `charged_cu`.
  - A History import has no `parameters` and a `quoted_cu` of 0: read the settings with `job_get`
    and `verbose: true`.
  - A Library import also has an empty `job_id`, and `prompt` may be a caption or a file name: start
    from `asset_get` on the `asset_id`. An asset with no job behind it may be an upload: say so.
  - It names no team or project: ask, as in "Match the project" below.
  - A variant is a new paid job: the same model and settings with the change, or the asset as the
    reference of an edit.
- **Job list**: `res://.godot/scenario/jobs.json`, local to the machine, newest first. Read it,
  never write it: the open editor rewrites it.

## Install

The plugin belongs to one project. Install it only when the person asks.

1. Look for `addons/scenario/plugin.cfg`. Its `version` is the installed one. Replace an older one
   only with the person's yes and the editor closed.
2. Outside the project, `curl -L -o plugin.zip https://godot.scenario.com/download/latest`. Compare
   its SHA-256 with `SHA256SUMS` in the
   [latest release](https://github.com/scenario-labs/godot-plugin/releases). On a mismatch, stop.
3. Unzip into the project folder, so that `addons/scenario/` sits beside `project.godot`.
4. Enable it. With the editor open, the person does it: Project > Project Settings > Plugins. With
   the editor closed, add the path to the `enabled` list of `project.godot`, and keep the entries
   already there:

   ```ini
   [editor_plugins]

   enabled=PackedStringArray("res://addons/scenario/plugin.cfg")
   ```

5. The person signs in from the dock and chooses the team and project that pays. Never ask for their
   key or secret, and never write one under `res://`. Sign-in needs a plan with API access.

Unattended, stop after step 4 and report that the sign-in is left. A headless editor never resumes a
Sign in with Scenario session.

## Hand a result to the open editor

1. **Match the project.** Library and History list one Scenario project.
   - Ask which team and project the dock's footer shows. With an API key, the footer shows the key:
     ask which project it belongs to.
   - `team_id` and `project_id` of `jobs[0]` in `jobs.json` only suggest one. They name the project
     of that request, and the dock may have moved since.
   - Pass both ids on every hosted call. Unattended, generate only in a project the task names, else
     report and stop, without a price check. Name that project in the report: the dock may show
     another.
2. **Generate** with hosted MCP. Price it with `dry_run` first and wait for the person's yes. A
   budget the person already approved for this task is that yes, while the quote fits it.
   Unattended, run only inside a CU budget the task states, else report the quote and stop.
   - If the `dry_run` returns a job id, stop: a paid run may have started. Report the id and check
     it with `job_get` before any other call.
   - If `model_run` times out or returns no job id, look for the job with `jobs_list` before sending
     it again: it may have run and been charged.
3. **Get a format the dock takes**: PNG, JPG or WebP for images; WAV, MP3 or OGG for sound. It asks
   for 3D models as GLB, whatever their original format. It cannot place video.
4. **Tell the person what to select and press.** The lists do not update by themselves: they press
   **Refresh**, then **Import** on the row you name by model and prompt, never "the top one".

| Result   | Select first                                              | View               |
| -------- | --------------------------------------------------------- | ------------------ |
| Image    | A Sprite2D, Sprite3D, TextureRect, TextureButton or Decal | Library or History |
| 3D model | A Node3D to hold it, in a scene whose root is a Node3D    | Library or History |
| Material | The meshes to cover                                       | History only       |
| Skybox   | Nothing: it sets the WorldEnvironment, or adds one        | Library or History |
| Sound    | Nothing: a player node is added                           | Library or History |

- An image replaces the texture of a selected node of those types. With none selected, it becomes a
  new node.
- A 3D model with no parent selected lands 4 m before the editor camera.
- Without an open scene, results are imported and not placed.
- One Ctrl+Z or Cmd+Z takes back the scene change. The files stay, and the person saves the scene.
- A job imports once. After an undo, or when no mesh was selected, the person drags the saved file
  from `res://scenario/` into the scene. Never generate it again.

**The model decides the lane.**

- A model job builds a material or a PNG or JPG sky only when the dock lists its model in that lane.
  Read `addons/scenario/core/lanes.gd` in the project before generating. In 0.3.0:
  `model_patina-material` and `model_scenario-texture`; `model_scenario-skybox-gpt` and
  `model_scenario-skybox-flux`.
- Any other texture model lands as a plain image. Library takes one map of a material, as an image.
- An EXR or HDR output replaces the scene's sky, whatever it shows, unless the dock lists its model
  in another lane. Ask for PNG height maps and images.
- A workflow run is placed by what each file is: PBR maps with a color map make a material, a 360
  panorama makes a sky.

**Check the result.** The `.scenario.json` with your `job_id` proves only the download. In
`jobs.json`, `files` lists what was saved, and `imported: true` is set even when placing failed. So
ask the person whether the scene changed.

## Place without the dock

Use this when the editor is closed. It needs no plugin.

1. Check in the process list that no Godot editor has the project open. If one has, ask the person
   to save and close it. Unattended, take the other route: generate inside the budget and leave
   Import to them.
2. Generate as above. `asset_download` the job's outputs, with `format: "glb"` for the 3D model and
   none for images, and save the files under `res://scenario/<lane>/`.
3. For a material, `metadata.type` from `asset_get` names each map. PATINA labels its roughness map
   `texture-smoothness`: the pixels are roughness, so never invert them.
4. Import and place with a headless job, as `scenario-godot-expert` teaches, with
   `SCENARIO_NO_SPEND=1` set. Keep a copy of the scene outside the project first, unless git already
   has it unchanged. Without that skill, stop after the download and report the files.
5. Write no `.scenario.json` by hand. Report the job id, asset ids, model and prompt instead.

## Spending and job states

- **Confirm Above CU** (100 by default) and `SCENARIO_NO_SPEND=1` act in the editor only. They never
  cap what you spend through hosted MCP.
- To keep a test or CI editor from spending, start Godot with `SCENARIO_NO_SPEND=1`. It refuses paid
  requests and uploads. Price checks, cancels and imports still work.

`state` in `jobs.json`, and what to do:

- **`unknown`**, or **`submitting`** with the editor closed: the request may have run and been
  charged. Never generate it again before this is settled.
  1. The person presses **Check Scenario**. It links the job when exactly one matches. Ask them not
     to press Generate for it meanwhile.
  2. Otherwise call `jobs_list` with the row's `team_id` and `project_id`. Look for its `model_id`,
     created within three minutes after the row's `created_at` (Unix seconds).
  3. One match: the person presses **Dismiss**, then imports that job from History, which refuses it
     until the row is settled. Several: show them, and the person picks. None: they press
     **Dismiss**, and a new run is a new charge, priced and approved first.
- **`queued`**, **`running`**, **`cancel_requested`**: wait.
- **`success`** with `imported: false`: the person presses **Import**. Never generate it again.
- **`blocked`**: moderation stopped the job. Change the prompt before trying again.
- **`rejected`**: refused before it started. Read `error`, which may also name moderation.
- **`failed`**: read `error`. Running it again is a new charge, so price it and ask. Unattended, the
  stated budget decides, else report and stop.

**Re-run** in the dock only refills the form. It sends nothing until the person presses Generate.

## Worked example: a mossy floor in the open scene

"Make a mossy cobblestone material and put it on my floor. Godot is open."

1. `addons/scenario/plugin.cfg` exists. Ask which team and project the dock's footer shows, and get
   their ids with `teams_list` and `projects_list`.
2. The result must be a material, so take a model of the Material lane in the project's `lanes.gd`:
   `model_patina-material`. `model_schema_get`, with both ids, gives its parameters.
3. `model_run` with `dry_run: true`, both ids and the prompt "mossy cobblestone, damp, top-down". It
   must return a price and no job id. Tell the person the cost in CU and wait for their yes.
4. `model_run` without `dry_run`, then `jobs_wait` until no job is pending. Keep the `job_id` and
   `cuCost`, the CU charged.
5. Tell the person: "Select the floor mesh. In the Scenario dock, open **History**, press
   **Refresh**, and press **Import** on the PATINA Material job 'mossy cobblestone, damp, top-down'.
   Importing is free, and one undo takes the floor back."
6. Find the `.scenario.json` with that `job_id` under `res://scenario/material/`, and the `.tres`
   beside it. Ask whether the floor changed. If not, they drag the `.tres` onto the mesh.
7. Report the material's path, the CU charged, and that the scene is not saved yet.

## Common mistakes

- Generating in another Scenario project than the dock's: nothing shows in Library or History.
- Trusting `jobs[0]` for that project: another team can be billed.
- Saying "import the top job": the list may be stale, or the top one a teammate's.
- Importing a material from Library: one map lands as an image. Use History.
- Picking a texture or skybox model the dock does not list, then expecting a material or a sky.
- Generating again because a job reads `unknown`, or because nothing was placed.
- Editing `jobs.json`, or `project.godot` while the editor is open.
- Counting on the dock's confirmation to cap an agent's spending.
