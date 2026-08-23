**Status:** current as of the Agent `@workflow` mentions work (v1). The Comfy MCP bridge (`comfy_mcp` plugin) is **shipped but not loaded** — the agent must not see `comfy_run_template` / `comfy_search_templates` / other MCP `comfy_*` tools. `comfy_server_info` is the native HTTP health check only.

## What Calliope owns

Calliope is a local story → assets → video studio. ComfyUI is the render engine. Calliope never reads or writes Comfy’s `input/` or `output/` folders. Settings only need **ComfyUI Base URL** (and Dry-run). Folder paths stay on the ComfyUI side.

Imported workflows live in Calliope’s SQLite `workflows` table (API-format JSON, role tags, prompt profile, enabled flag). Jobs live in Calliope’s queue. Generated files land under Calliope `assets_dir`.

## Two ways to reach ComfyUI

Calliope has two Comfy surfaces. They are not interchangeable.

| | Calliope HTTP queue (canonical) | Comfy MCP (`comfy_*` tools) |
|---|---|---|
| Identity | SQLite `workflow_id` (Settings → Workflows) | Filesystem `workflow_path` (or MCP templates) |
| Client | `ComfyUIClient` in `calliope-backend/src/calliope/comfyui/client.py` | `comfy-mcp` stdio subprocess (`COMFYUI_URL` = the same base URL) |
| How a run starts | Insert a `jobs` row → worker | MCP `run_workflow` / `generate_image` / templates |
| Job list | Project Queue, SSE `job.created`, artifact cards | MCP’s own job object |
| Pause / retry / poll timeout | Settings → Queue (`queue_poll_timeout_sec`, default 1800s, `0` = forever) | MCP’s wait/watch |
| Prompt fill | Role tags `(Input:prompt)` via `smart_fill_inputs` | Whatever the MCP tool/file expects |
| HITL | `requires_approval` on enqueue / `run_workflow` / generation `comfy_*` | Same guard on generation MCP tools |
| When to use | Assets, Script/Video generate, Playground, Agent `@workflow` | Ad-hoc Comfy exploration, validate, lifecycle, a JSON file that was never imported |

```mermaid
flowchart TB
  subgraph calliope [Calliope]
    UI[Assets / Playground / Agent]
    Q[jobs table]
    W[queue worker]
    Lib[workflows table]
  end
  subgraph http [ComfyUI HTTP]
    Up["POST /upload/image"]
    Prompt["POST /prompt"]
    Hist["GET /history/{id}"]
    View["GET /view"]
  end
  subgraph mcp [Comfy MCP — escape hatch]
    AgentChat[Agent comfy_* tools]
    Stdio[comfy-mcp stdio]
  end

  UI --> Q
  Lib --> W
  Q --> W
  W --> Up --> Prompt --> Hist --> View
  AgentChat --> Stdio
  Stdio -.-> Prompt
```

The solid path is the product. The dotted path is an agent-only side channel.

## Canonical path: HTTP API + job queue

Every product generate (Assets, per-scene Video, Playground, Agent `run_workflow`) uses the same worker.

1. **Fill by role, not node id.** Calliope discovers editable nodes from `_meta.title` tags in **API Format** JSON (`Display Name (Input:prompt)`, `(Input:width)`, `(Output:video)`, …). `smart_fill_inputs` writes prompt / refs / duration onto those roles. See [AGENTS.md](../AGENTS.md) and the README workflow section.
2. **Enqueue.** `queue_manager.enqueue(project_id, kind, workflow_id, payload={input_values, source})`. `source` is `"playground"` or `"agent"` etc. The job is visible in Queue immediately.
3. **Worker** (`calliope-backend/src/calliope/queue/worker.py`):
   - Load `workflow_json` for `workflow_id`
   - `patch_workflow(workflow, input_values)`
   - `prepare_media_inputs`: if a LoadImage / LoadAudio / LoadVideo input looks like a local path, `POST {base}/upload/image` (Comfy uses the `image` form field for audio and video too)
   - `POST {base}/prompt` with `{ prompt: patched_json, client_id }`
   - Poll `GET {base}/history/{prompt_id}` until done, failed, or `queue_poll_timeout_sec`
   - Download via `GET {base}/view` → save under `assets_dir/{project_id}/{kind}/`
   - Attach outputs to the character / location / scene when the payload says so
4. **Dry-run** (Settings, default **off**) skips Comfy and writes a placeholder PNG/MP4. Unreachable Comfy **fails the job** — it does not silently fake images.

Worker uploads **image, audio, and video** files to Comfy. H3 Motion Context clip indexes are filled from the timeline (`(Input:clipindex)` primitives); the worker only rewrites the per-project latent folder (`calliope/p{id}/`).

### Who enqueues

| Entry | Tool / route | Project |
|---|---|---|
| Assets Generate | backend asset enqueue | current project |
| Video Generate clip | backend video enqueue | current project |
| Playground Generate | `POST /api/playground/generate` | hidden playground scratch project |
| Agent `@workflow` | harness `run_workflow` | **linked** project only |

`run_workflow` is Playground generate scoped to the session’s project: same `smart_fill_inputs`, same `input_values`, same worker. Sandbox chats with `project_id` NULL are refused — the agent must `create_project` or `link_project` first. That keeps HITL and Queue honest.

## Agent `@workflow` mentions (v1)

The Agent composer stays a **chat box**, not a second Playground form.

- `@` typeahead lists **enabled Calliope workflows** (`GET /api/workflows`).
- A chip serializes as `@Name` in visible prose plus a structured mention `{ type: "workflow", id, name, kind }`.
- Attachments upload through `POST /api/playground/uploads` (allowlisted, under `assets_dir/uploads`).
- Persist: `mentions` / `attachments` on the `user/message` event.
- LLM history gets a short appendix, e.g.

```text
[Calliope context]
workflow_id=12 name="krea2-t2i" kind=image
attached: …/uploads/ab12-ref.png (image)
```

HITL regexes (`generate` / `image` / `video`) still read the **user’s own words**, not this appendix (otherwise `kind=image` would auto-approve renders).

The model is instructed: a `workflow_id=` appendix means call **`run_workflow`**, not `list_workflows` guess, and not `comfy_run_workflow`. Aspect ratio in prose (`16:9`) maps to the same 1920×1080 / 1280×720 presets Omni already uses.

## Why v1 does not use ComfyUI MCP

MCP is already wired (`calliope-backend/src/calliope/agent/harness/plugins/comfy_mcp.py`, tools prefixed `comfy_*`). v1 still does not send `@krea2-t2i` through it.

**1. Different identity.** `@` names a Calliope library row (`workflow_id`). MCP `comfy_run_workflow` wants a JSON **file path**. Bridging them means dumping `workflow_json` to a temp file on every mention. That dump is a new source of truth that can drift from Settings (prompt profile, enabled flag, role tags).

**2. Queue is the product contract.** Assets, Playground, Video, Queue pause, retries, poll timeout, `wait_for_jobs`, and chat artifact cards all assume a `jobs` row. MCP bypasses that table. A tagged “generate with my imported workflow” would disappear from Queue and from project history.

**3. Fill logic already exists on the HTTP path.** MiniMax H3 six-section rewrite, ordered `(Input:image)` slots, `(Input:character)` / `(Input:location)`, duration from the scene — all of that is `smart_fill_inputs` + prompt profiles. MCP would not get it unless we reimplemented it against a temp file.

**4. HITL + project linking stay one policy.** `run_workflow` is `requires_approval=True` and `requires_project=True`, same as `enqueue_asset_jobs` / `enqueue_video_jobs`. Dumping to MCP would need a second approval story and a place to put outputs.

**5. MCP is the wrong tool for the mention.** MCP is useful when the agent is talking to **Comfy itself**: health, node/model search, validate a file, launch/stop Comfy, run a workflow that was never imported. `@` is the user pointing at a workflow they already imported into Calliope.

So: **MCP is disabled in this version.** v1 maps `@` → Calliope id → `run_workflow` → queue. Re-enable `comfy_mcp.register` only when the comfy-mcp server is a supported path.

## What MCP is for (keep using it)

Prefer `comfy_*` when the user is not naming a Calliope workflow, for example:

- `comfy_server_info` / `comfy_system_stats` — health before a render (the queue tools tell the model to call this first too)
- `comfy_search_nodes` / `comfy_search_models` / `comfy_validate_workflow` — inspect the live Comfy install
- `comfy_launch_comfyui` / `comfy_stop_comfyui` — process lifecycle
- `comfy_run_workflow` — a JSON path or an MCP template, **not** a Settings → Workflows id

Do not translate Calliope `workflow_id` into a temp file “just to use MCP.”

## Out of scope (v1) / later

- Dumping Calliope JSON to disk so `@` can call `comfy_run_workflow`
- `@` mentions for characters, locations, or jobs
- Mounting OmniComposer on `/agents` (Omni binds `nodeId → input_values` for one workflow; the Agent composer binds chat context)

If a later version wants MCP for tagged workflows, the missing piece is an explicit export: write a Calliope workflow to a known path, run MCP, then **import the outputs back into the jobs table**. Until that exists, the HTTP queue remains the only complete path.

## Code map

| Piece | Where |
|---|---|
| HTTP client | `calliope-backend/src/calliope/comfyui/client.py` |
| Role tags / smart fill | `calliope-backend/src/calliope/comfyui/roles.py`, `smart_fill.py`, `parser.py` |
| Patch + worker | `calliope-backend/src/calliope/comfyui/patcher.py`, `queue/worker.py` |
| Playground generate / uploads | `calliope-backend/src/calliope/routers/playground.py` |
| Agent `run_workflow` | `calliope-backend/src/calliope/agent/harness/plugins/render.py` |
| Comfy MCP bridge | `calliope-backend/src/calliope/agent/harness/plugins/comfy_mcp.py` |
| `@` composer | `calliope-web/src/lib/components/agent/AgentComposer.svelte` |
| Contributor contract | [AGENTS.md](../AGENTS.md) — “ComfyUI = HTTP API only” |
