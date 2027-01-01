# godot-plugin: agent instructions

Root `AGENTS.md` is the repository rulebook; `.claude/CLAUDE.md` links here.
[README.md](README.md) describes the plugin for users.

## What this repository is

A Godot 4.7 editor plugin, GDScript only, in `addons/scenario/`. It generates
images, 3D models, PBR materials, skyboxes and sound effects through the
Scenario MCP server (`https://mcp.scenario.com/mcp`: JSON-RPC 2.0 over HTTP,
SSE replies; a Bearer token from Sign in with Scenario, or Basic auth with an
API key and secret) and places them in the open scene. The repository root is a small demo project that hosts the addon and its
tests. `addons/gut/` (GUT) and `addons/agentkit/` (from the toolkit below) serve
the tests only: the release zip holds `addons/scenario/` alone.

## Code map

In `addons/scenario/`:

- `plugin.gd`: the `EditorPlugin`; editor settings `scenario/confirm_above_cu`,
  `scenario/auto_import` and `scenario/share_anonymous_usage_data`; creates the
  controller, the usage reporter and the dock.
- `core/` (no editor API, unit-tested):
  - `mcp_client.gd`: Scenario MCP calls, session init and re-init, error kinds,
    retry policy (reads only), estimate and submit.
  - `sse.gd`: parses SSE or JSON replies, keeps the message matching the request id.
  - `quote.gd`: canonical JSON, fingerprint (model, project, parameters), single-use
    quote store.
  - `job_ledger.gd`: durable job list (`res://.godot/scenario/jobs.json`),
    states, reconciles Unknown rows with `jobs_list`.
  - `job_scopes.gd`: the project each row is followed in; under a sign-in,
    finds the project of jobs sent with an API key.
  - `schema_form.gd`: model schema to form fields, validation, payload;
    `prompt_name()` finds the prompt field by its flag.
  - `lanes.gd`: the six lanes, their models, presets and restrictions.
  - `project_models.gd`: the project's trained models per lane; a LoRA or a
    composition runs on the base `model_schema_get` names (`run_with`).
  - `workflows.gd`: Scenario workflows in the workflow lane: list rows to
    picker entries, `workflow_get` inputs to a form schema, outputs to the
    lane that places them.
  - `oauth.gd`: Sign in with Scenario as Godot's registered OAuth application
    on `clerk.scenario.com`: PKCE with a loopback redirect, device grant,
    refresh, revoke.
  - `loopback.gd`: one-shot listener on a free 127.0.0.1 port for the redirect.
  - `oauth_session.gd`: access token in memory, one refresh at a time, the
    chosen team and project that every MCP call carries.
  - `credentials.gd`: environment, the system store (macOS Keychain, Windows
    Credential Manager, Linux `secret-tool`; secrets over stdin), or a 0600
    file in the editor config folder.
  - `files.gd`: output names, roles from asset metadata, file type from bytes,
    the `.scenario.json` provenance.
  - `errors.gd`: error kinds and user messages.
  - `library_query.gd`: Library `assets_list` arguments, asset and History
    rows and their filters, the lane that places an asset.
  - `usage.gd`: opt-in usage data: install ID, allowlisted events, batches.
  - `feedback.gd`: the feedback form's checks and payload.
- `editor/`:
  - `controller.gd`: state and actions (price, generate, poll, import,
    references, recommendations); emits `changed`.
  - `downloads.gd`: a finished job's outputs into the project, named and
    typed, for the controller's import; a reference file's upload.
  - `dock_ui.gd`: the dock, built in code, no logic.
  - `library.gd`, `library_ui.gd`: the Library and History views (the
    project's assets and jobs, cached per project), imports through the
    controller.
  - `placer.gd`: import with `.import` sidecars, then placement per lane
    through `EditorUndoRedoManager`.
  - `http_transport.gd`: `HTTPRequest` wrapper; uploads only to
    `*.amazonaws.com`, downloads only from Scenario CDN hosts.
  - `usage_reporter.gd`: records usage events from the controller and the
    client while sharing is on, sends batches and feedback to the site relay;
    never from a headless editor.
  - `feedback_dialog.gd`: the Send feedback dialog.

Tests: GUT unit tests in `tests/unit/`, the headless editor test
`tests/editor/editor_flow_job.gd`, both against the fake backend
`tests/support/fake_scenario_node.gd`.

## Spending rules

Every change keeps them.

1. A price check is `model_run` (or `workflow_run`) with `dry_run: true`; if
   it returns a job id, automatic checks stop. A workflow price check is never
   retried.
2. Generate needs an unused quote whose fingerprint matches the form now; it
   consumes it.
3. A paid call (`model_run` without dry_run, `workflow_run`, uploads) is sent
   once. A transport failure on it marks the job Unknown, which blocks the same
   fingerprint until reconciled.
4. The intent row is written to the ledger before the paid request
   (`model_run`, `workflow_run`); an upload, free, has no row.
5. `SCENARIO_NO_SPEND=1` refuses paid calls and uploads before any request;
   `job_cancel` still goes out.
6. Secrets (the API secret, the refresh token) never go under `res://`.

## Commands

Godot 4.7 is found through `$GODOT`, then `godot` on the PATH. The test tools
drive it with the scenario-godot-expert toolkit from scenario-labs/skills, at
the commit pinned in `tools/toolkit.py`.

```sh
make toolkit   # the pinned toolkit into .toolkit/; addons/agentkit must match it
make test      # GUT unit tests and the headless editor test (fake backend, 0 CU)
make zip       # release zip, then a clean install into a blank project
make lint      # gdlint, ruff on tools, no em dashes, actions pinned by SHA (needs uv)
make agents    # published and shared agent skills valid, shared ones linked (needs uv)
make archive   # the source archive holds addons/scenario alone
```

CI (`.github/workflows/ci.yml`) runs them on Linux, with `make tools-test`;
`ci-ok` requires every job. `tools/contract_check.py` is free but needs
`SCENARIO_API_KEY` and `SCENARIO_API_SECRET`. `make smoke`
(`tools/smoke.py`) spends Creative Units: never run it without
explicit authorization for the project and budget.

For Scenario developers, read when Godot starts: `SCENARIO_OAUTH_ISSUER` and
`SCENARIO_OAUTH_CLIENT_ID` (together) and `SCENARIO_MCP_URL` sign in to a
development instance; `SCENARIO_TELEMETRY_URL` sends usage data and feedback to
another relay. The user guide leaves them out.

## Scheduled and manual checks

Informational, never required, and none spends unless noted. A failed
scheduled run opens or updates one Task issue per check
(`.github/actions/report-failure`).

| Workflow | When | What |
| --- | --- | --- |
| `contract.yml` | weekly, PRs changing `core/` | `tools/contract_check.py`, 0 CU (test key secrets) |
| `godot-os.yml` | weekly | tests and zip check on Linux, macOS, Windows, the .NET build (Linux), and the newest Godot build |
| `links.yml` | weekly, docs PRs | links in Markdown (except the generated `CHANGELOG.md`); `LANDING_FIREWALL_CHALLENGE` secret for www.scenario.com |
| `dock.yml` | UI PRs | dock screenshot as an artifact |
| `scorecard.yml` | weekly, `main` | OpenSSF Scorecard |
| `smoke.yml` | manual | PAID `tools/smoke.py`, `smoke` environment with its own `SCENARIO_TEST_*` secrets, reviewer approval and a 200 CU cap per run (no total cap in CI) |

## Rules

- Commit the `.uid` file Godot writes next to every new script. CI fails when
  the import or the tests add or change any file in the checkout.
- Tests write only to ignored folders (`.agent_out/`, `tests/tmp_output/`, `.godot/`).
- Do not edit `addons/gut/` or `addons/agentkit/` by hand. AgentKit follows the
  toolkit pin: bump `REF` in `tools/toolkit.py`, then `make toolkit`,
  `python3 tools/toolkit.py sync` and `make test`.
- `.agents/skills/` holds skills shared by every Scenario repository
  (`skills-lock.json`); change them upstream. `.claude/skills/` links to them.
- `skills/scenario-godot/` is the published skill, read by agents that use the
  plugin. A change to what it states (lanes, file names, job states, settings,
  install) updates it in the same PR. It follows the authoring rules in
  [scenario-labs/skills](https://github.com/scenario-labs/skills/blob/main/AGENTS.md),
  and no release holds it.
- No em dashes, in code, docs, commit messages and PR titles.
- This repository is public: no credentials, session IDs, personal paths,
  account or project records, or spend anecdotes in code, docs, commits or PRs.
  The exception is `tests/smoke/LEDGER.md`: `tools/smoke.py` records
  each authorized paid run there (job ID, CU) and reads it back for the cap.
- Keep doc edits in a feature PR to the prose the change makes wrong, in the
  fewest words that state current behavior. Test runs, platforms and review
  notes belong in the PR body, not in docs.

## Commits and pull requests

- Branch from `main`; PRs are squash-merged, so the PR title becomes the commit
  header and the changelog line. Titles follow Conventional Commits with a scope
  from `commitlint.config.mjs`; the `pr-title` check enforces it. Pick the type
  from the final diff: `fix` only for behavior users of the released plugin or
  the website saw; a correction to tooling, CI or infrastructure they do not run
  is `chore` (or `ci`, `build`, `docs`), and its issue is a Task, not a Bug.
- Fill `.github/pull_request_template.md`; tick only what you ran.
- Write PR descriptions, commit bodies and review replies briefly: what changed
  and why, the checks you ran (one line each), and any action needed after merge
  or known gap. Omit what the diff, CI or the template already shows; explain an
  unticked check only when the change needed it. Branch commit bodies are
  optional, a sentence or two. Pass multiline bodies from a file
  (`--body-file`, `-F`).
- `Closes #n` only for complete issue scope, `Refs #n` otherwise, saying what
  remains. Do not keep a reviewable PR in draft for untested edge cases: track
  them in the issue and link it.
- Screenshots of a visible change go in the PR description, never in a commit.
  GitHub has no command-line upload, so an agent saves them, numbered, in
  `.agent_out/pr-screenshots/<branch>/`, leaves a `[drop <file>]` placeholder
  per image in the description, and gives the person the folder's absolute
  path.
- After investigating a review comment, human or bot, reply in its thread with
  the pushed fix and evidence, or why no change is needed (`/pr-handle-comments`).
- Give every new issue the type its title implies: Bug for `fix`, Feature for
  `feat`, otherwise Task (`gh issue create --type <Type>`, gh 2.94 or later).
- Name the contributing agent in the PR and keep its co-author trailer on
  commits and in the squash message. Codex writes
  `Co-authored-by: Codex <model> <effort> <tier> <noreply@openai.com>` with the
  session's actual settings, leaving out unknown fields.
- `project.yml` adds each pull request, once ready for review, to the shared
  Plugins project (organization project 31) as "👀 In review".

## Releases

release-please keeps a release PR open on `main` (`release-please-config.json`).
Merging it drafts the GitHub release `godot-plugin-vX.Y.Z`; the workflow then
builds the zip from the release commit on the pinned Godot, installs it into a
blank project, attaches the zip, `SHA256SUMS` and a provenance bundle, publishes
the draft, and `publish-changelog.yml` posts the notes to scenario.com.

- Never edit versions or `CHANGELOG.md` by hand: release-please bumps
  `plugin.cfg`, `mcp_client.gd` and `docs/USER_GUIDE.md` (the
  `x-release-please` markers) and writes the changelog from the squashed PR
  titles.
- The source archive (GitHub downloads, the Godot Asset Library) holds
  `addons/scenario/` alone; `.gitattributes` allowlists it and `make archive`
  checks it.

## Website and download counts

`pages.yml` publishes godot.scenario.com to GitHub Pages with
[scenario-labs/components](https://github.com/scenario-labs/components), the
site tooling the Scenario plug-ins share, pinned by commit (there and as
`COMPONENTS` in the Makefile: bump both): the handbook built
from the newest release's README, user guide and changelog (chapters in
`handbook.config.json`; the hero `docs/images/hero.jpg`, a scene made from
plugin results, with a shaded copy for the link-preview card,
`docs/images/og.jpg`; the dock picture `docs/images/dock.png`),
and that release's zip under `/download/` once its checksum and build
provenance verify. `make site` builds the handbook from the checkout into
`dist/site`. `tools/site_proxy/` is a Vercel project in front of Pages that
answers `/download/latest` with the latest zip, counts zip downloads in PostHog
(anonymous; `plugin: "godot"`, the Godot version and OS from the editor's
User-Agent) and relays the plugin's opt-in usage events and feedback
(`/telemetry/v1/`, allowlisted to the same events as `core/usage.gd`; env
`POSTHOG_PROJECT_TOKEN`, `POSTHOG_HOST`, `POSTHOG_FEEDBACK_SURVEY_ID`); its
Vercel Web Analytics counts page visits without cookies, from the script the
handbook loads at `/page.js` (`analytics`), served there by `vercel.json`
because blocker lists block Vercel's own path. `make site-test` type-checks and
tests the proxy. The page content comes from the docs: change the docs, not the
site.
