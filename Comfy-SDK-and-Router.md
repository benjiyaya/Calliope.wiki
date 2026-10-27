# Comfy SDK and Router

This page is the source for the GitHub wiki page **Comfy SDK and Router**. It is the operator how-to for the two Comfy Developer Platform surfaces Calliope uses.

Calliope still owns the story, the role tags, the prompt profiles, and the job queue. What changed is the transport after a workflow is patched:

- **Local workflows** submit through the Python package `comfy-sdk` (`AsyncComfy`) to `comfy-api-proxy`. The proxy fronts your own ComfyUI. This is the default, and it is the path that stays eligible for an Open Weights Only demo.
- **Comfy Router** is optional. With a Comfy API key saved, the Video and Assets pickers offer two partner models: MiniMax H3 video and FLUX 3 images. Those calls go to `https://api.comfy.org`, not to your proxy.

`comfy-mcp` is still installed and still **not loaded**. It is the comfy-cli MCP server. It is not the SDK and it is not Router. Leave it unloaded. The design reasons are on [ComfyUI HTTP API vs MCP](ComfyUI-HTTP-API-vs-MCP).

```mermaid
flowchart LR
  UI[Calliope] --> Worker[Queue worker]
  Worker -->|workflow job| SDK[AsyncComfy workflows]
  Worker -->|opt-in router job| Router[AsyncComfy models]
  SDK --> Proxy["comfy-api-proxy :8189"]
  Proxy --> Comfy["ComfyUI :8188"]
  Router --> Cloud["api.comfy.org"]
```

## The two addresses

Settings → Comfy has two URLs. They are different machines in the diagram above.

| Setting | Config field | Default | What it is |
|---|---|---|---|
| Base URL | `comfyui_base_url` | `http://127.0.0.1:8188` | Your ComfyUI. The proxy forwards graphs here. H3 latent upload still talks to this port directly. |
| Comfy API URL | `comfy_api_base_url` | `http://127.0.0.1:8189` | The Comfy API the SDK submits to. For a local install that is `comfy-api-proxy`. A Comfy Cloud or dedicated deployment URL goes in this same field. |
| Comfy API key | `comfy_api_key` | empty | Password field. Required only for Router. The settings API returns `true` or `false`, never the key. The raw value is stored only in `calliope_config.json`. |

A local proxy does not need a key. Leave the key blank and every generate stays on your imported workflows.

## How to run local workflows

You need three processes: ComfyUI, the API proxy, and Calliope.

### 1. Start ComfyUI

Start ComfyUI the way you already do, listening on port **8188**. The models and custom nodes your imported workflows need must already be installed there. Calliope does not install them.

Confirm it answers:

```text
http://127.0.0.1:8188/system_stats
```

### 2. Start the API proxy

In a second terminal, from any environment that can see the package:

```bash
pip install comfy-api-proxy
comfy-api-proxy --comfyui http://127.0.0.1:8188 --port 8189
```

On Windows, if that `pip` is not the one you want, use the backend venv:

```text
calliope-backend\.venv\Scripts\pip install comfy-api-proxy
calliope-backend\.venv\Scripts\comfy-api-proxy --comfyui http://127.0.0.1:8188 --port 8189
```

The proxy binds to `127.0.0.1`. It accepts Comfy API v2 jobs, resolves SDK asset handles, and posts the graph to ComfyUI `/prompt`. A filename that is already a bare Comfy input name is left alone.

Health check (expect HTTP 200):

```text
http://127.0.0.1:8189/api/v2/health
```

Leave this terminal open while you generate. If it is down, the worker fails the job before submit and names the proxy URL and the ComfyUI URL it expected to front.

### 3. Point Calliope at both

Open the app → **Settings → Comfy**.

1. **Base URL** — `http://127.0.0.1:8188`
2. **Comfy API URL** — `http://127.0.0.1:8189` (already the default)
3. Leave **Comfy API key** empty for local-only work
4. Leave **Validate only (dry run)** off. Dry-run writes a placeholder PNG or MP4 and never opens an SDK client.

Save.

`calliope_config.example.json` lists the same two URLs. Copy it to `calliope_config.json` only if you configure from a file. Do not commit `calliope_config.json`.

### 4. Import workflows the same way as before

Role tags did not change. In ComfyUI, title nodes `Display Name (Input:prompt)`, `(Input:image)`, `(Input:video)`, `(Output:image)`, `(Output:video)`, and so on. **Save (API Format)**. Import in Settings → Workflows, analyze, and enable.

Prompt profiles (`prose`, `minimax_h3_ref`) still compile the text that lands on `(Input:prompt)` before the job is queued. The SDK does not rewrite prompts.

### 5. Generate

Assets, Video, Playground, and the agent `run_workflow` tool all enqueue a normal `jobs` row. The worker is the only submitter.

On a workflow job the worker:

1. Loads the imported API graph and patches it by role (`patch_workflow`, strict mode, H3 chain plan).
2. Checks `GET {Comfy API URL}/api/v2/health`.
3. If this clip continues an H3 latent chain, uploads that latent with the classic client to **port 8188** and writes the returned filename into the graph. The proxy forwards that bare name. The SDK has no node introspection, so `/object_info` and latent upload stay on the classic client.
4. Turns local image, video, and audio paths into SDK assets (`assets.from_file`) and `set_input`s them on the patched graph. A path that is a directory or a missing file fails here, before submit. A bare filename (no slashes) is left as a Comfy-side name.
5. `submit`s through `AsyncComfy`, then waits. The wait uses **Settings → Queue → Poll timeout**. `1800` is 30 minutes. `0` waits until the job finishes or you cancel it.
6. Writes the outputs into `assets_dir/{project_id}/{kind}/`, the same folders as before, and attaches them to the character, location, item, scene, or clip when the payload says so.

Cancel does two things. The Stop / cancel request still calls ComfyUI `/interrupt` on port 8188 so the GPU stops now. The worker, when it sees the job row leave `pending` / `running`, also calls the SDK job’s `cancel()`.

## How to use Comfy Router

Router is a second generate target. It does not replace the workflow dropdown. It does not use the proxy URL. It always calls `https://api.comfy.org`.

### 1. Save a key

1. Create a Comfy API key in your Comfy account.
2. Settings → Comfy → **Comfy API key**. Paste it. Save.
3. The field clears and the placeholder becomes **Key saved**. A later save with the field left blank keeps the key. To remove it, clear the field (so the control is dirty) and save again.
4. Turn on **Use Comfy API provider (Router)** and save. This is the switch that makes the Router choices appear. The key alone does not.

Until both are set, the Router rows are hidden. Generate keeps using the selected workflow. Turning the switch off hides them again even with a key saved, and a Router job that slips through fails closed.

### 2. Pick it on the generate control

| Surface | Where | Choice | Model id |
|---|---|---|---|
| Project → Video | Workflow pill on the clip composer | **Comfy Router · MiniMax H3** | `minimax/minimax-h3` |
| Project → Assets | Character, environment, and item workflow selects | **Comfy Router · FLUX 3** | `bfl/flux-3-image` |
| AI Canvas | `@` typeahead in the chat composer | **Comfy Router · MiniMax H3** | `minimax/minimax-h3` |

The Assets select still opens on your imported workflow. On Video, choosing **Comfy Router · MiniMax H3** replaces the workflow inputs with a reference-to-video form: an ordered list of image pickers (up to 9), a prompt, and a duration from 4 to 15. The first time you switch a clip over, that list is filled from the scene’s character sheets and location image, and the prompt and duration come from the clip. Choosing a workflow again restores that workflow’s form. Generate All sends Router only for clips whose pill is on that row.

There is no URL field. Each picker stores a local file. The worker reads it and sends a data URI. A picture whose long edge is over 1280px is re-encoded as JPEG first.

The canvas chat does not grow this form. `run_workflow` may pass `router_model=minimax/minimax-h3` with `router_images`, `prompt`, and `duration_sec` only when the user’s own message asked for Comfy Router MiniMax H3. Otherwise the tool refuses. Render approval is unchanged.

### 3. What MiniMax H3 receives

Video jobs send the form, not a start frame.

| Field | Value |
|---|---|
| `content[0]` | The prompt, then one line per image: `Image N is <name>.` |
| later `content` items | One `image_url` per filled picker, `role: "reference_image"`, in list order |
| `duration` | The duration box, clamped to **4–15**. Missing or junk becomes **5**. |
| `ratio` | `adaptive` when any reference image is attached. `16:9` for text-only. |
| `resolution` | `768P` |

An empty prompt fails the job before any network call. Reference video and reference audio are not on this form.

### 4. What FLUX 3 receives

Image jobs send the entity’s image prompt (the Assets prompt you edit on the card).

| Field | Value |
|---|---|
| `prompt` | The entity image prompt |
| `aspect_ratio` | `16:9` |
| `resolution` | `1k` |
| `images` | Optional raw base64 of a local reference image, when one is on the job |

An empty prompt fails the job before any network call.

### 5. Where the file goes

Partner result URLs are short-lived (MiniMax H3 URLs last on the order of 12 hours). The worker downloads the file immediately into `assets_dir/{project_id}/video/` or `assets_dir/{project_id}/image/` and then runs the same entity attach as a workflow job. The Queue row, the clip path, and the asset card update from that local file.

A Router job with no saved key fails closed: `Comfy Router needs a Comfy API key`. It does not fall through to a local workflow, and it does not open a client.

## Dry-run, queue, and Open Weights

- **Dry-run** is checked before the proxy health check and before any `AsyncComfy` client is built. A Router payload in dry-run still writes a placeholder. Turn dry-run off for a real image or video.
- **Poll timeout** and **poll interval** apply to both the SDK wait and the Router wait. `0` means wait until done.
- **Open Weights Only.** The default path is the SDK plus your own ComfyUI and your own weights. Router calls a closed partner API. A demo that only shows Router cannot enter that track. Leave the key empty, or leave the pickers on your workflows, when the demo must stay local.

## If a job fails

| Message or symptom | What to do |
|---|---|
| `Comfy API proxy unreachable at http://127.0.0.1:8189` | Start `comfy-api-proxy` (step 2). Confirm `http://127.0.0.1:8189/api/v2/health` returns 200. Confirm **Comfy API URL** is that proxy, not port 8188. |
| ComfyUI unreachable at port 8188 during a latent continue | ComfyUI itself is down. The proxy cannot front it, and latent upload talks to 8188 directly. |
| `node N … file not found locally` or `is a directory` | The media input is a folder (often Comfy’s `input` dir) or a path that is not on this machine. Pick a file in the form. |
| Job ends `failed` / `expired` with a Comfy node error | The graph ran. Read the node error in the job. Role tags and the workflow JSON are unchanged by the SDK. |
| Router rows missing | No key saved, or **Use Comfy API provider (Router)** is off. Settings → Comfy → save a key and turn the switch on, until the placeholder says **Key saved**. |
| `Comfy Router is turned off in Settings → ComfyUI` | The switch is off. Turn it on, or pick a local workflow and generate again. |
| `Comfy Router needs a Comfy API key` | The switch is on but the key is empty. Save a key, or pick a local workflow and generate again. |
| `Comfy Router MiniMax H3 job has no prompt` / `FLUX 3 job has no prompt` | The clip or entity prompt was empty. Fill the prompt, then generate. |
| Placeholder image instead of a render | Dry-run is on. Settings → Comfy → turn **Validate only** off and save. |
| Timed out waiting | Settings → Queue → raise **Poll timeout**, or set it to `0`. |

## Code map

| Piece | Where |
|---|---|
| SDK client, asset bind, proxy health | `calliope-backend/src/calliope/comfyui/sdk_runtime.py` |
| Router bodies, download | `calliope-backend/src/calliope/comfyui/router_models.py` |
| Submit / wait / cancel / dry-run | `calliope-backend/src/calliope/queue/worker.py` |
| Classic client (latent upload, `/interrupt`) | `calliope-backend/src/calliope/comfyui/client.py` |
| Settings fields | `calliope-backend/src/calliope/config.py`, `routers/settings.py` |
| Video and asset enqueue stamps | `calliope-backend/src/calliope/agent/video_agent.py`, `asset_agent.py` |
| Picker ids | `calliope-web/src/lib/comfy/router.ts` |
| Settings form | `calliope-web/src/routes/settings/+page.svelte` |
| Tests (mocked SDK, no live Comfy) | `calliope-backend/tests/test_comfy_sdk.py` |
