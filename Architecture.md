# Architecture

English · [中文](Architecture.zh)

## `1+x`: structured bootstrap + free evidence calls

Pass 1 of `vision_bootstrap` only establishes a task-independent visual map: visual kind, regions, visible text, entities, relationships, uncertainties and recommended follow-ups. It should not complete the user's task ahead of the agent.

After the bootstrap, at least one evidence call follows — describe, detect, ground, crop, OCR, pixel diff, or several in a row, decided by the agent according to the task. Hence **`1+x`**, not a fixed two-pass recognition.

```text
image → structured bootstrap → x follow-up vision calls → DeepSeek reasoning
```

## How it works

<p align="center">
  <img src="https://raw.githubusercontent.com/ysr666/dsh-vision-router/main/assets/how-it-works.svg" width="100%" alt="How DSH Vision Router keeps DeepSeek as the brain and vision tools as the eyes." />
</p>

The vision model is **only the eyes**; DeepSeek is **always the brain**. An image turn is never hijacked by a one-shot vision answer — the agent drives the tools itself and can keep operating on the image across as many steps as the task needs.

## Tools

Default `progressiveTools: false`: all fourteen deep tools stay registered from plugin startup, so text and image turns can call them immediately. If you explicitly set `progressiveTools: true` in the profile/composition `cordis.patch.yml`, progressive mode is restored: only `vision_activate` is exposed initially, the full tool set mounts on first use, and the `vision-tools` skill is registered. This is a boot-time switch; restart DSH after changing it. Built on sharp / potrace / tesseract / system Chrome — no Python:

<p align="center">
  <img src="https://raw.githubusercontent.com/ysr666/dsh-vision-router/main/assets/vision-tools.svg" width="100%" alt="Eleven image-processing tools available in DSH Vision Router." />
</p>

The diagram covers the eleven image-processing tools. `vision_present` (durable image delivery), `vision_bootstrap` (the optional 1+x structured first pass) and `vision_materialize` (attachment materialization for local fallbacks) bring the default deep-tool set to fourteen. Enabling the privacy-gated `vision_screenshot` at boot adds an optional fifteenth tool.

| Tool | What it does | Artifact |
|---|---|---|
| `vision_bootstrap` | Optional 1+x structured first visual pass; establishes task-independent evidence before at least one follow-up vision call | — |
| `vision_describe` | Image Q&A / multi-image compare / structured-evidence JSON mode (summary + layout regions + entity inventory + verbatim transcription) | — |
| `vision_materialize` | Copy an authorized attachment into the session workspace and return a filesystem path for local OCR/parser fallbacks; no vision/network call | image copy |
| `vision_ground` | Locate a target → **original-pixel box x1/y1/x2/y2** | annotated PNG (optional) |
| `vision_detect` | Numbered inventory of every element of a kind (buttons/inputs/links…) with original-pixel boxes | annotated PNG with numbered boxes |
| `vision_crop` | Crop and zoom into a pixel box | PNG |
| `vision_present` | Publish a generated or edited local image as a durable chat attachment so the user can see it | image attachment |
| `vision_pixel_diff` | Per-pixel comparison: diff ratio + worst 8×8-grid regions | red heatmap PNG + JSON report |
| `vision_colors` | Dominant colors (hex + share) | — |
| `vision_ocr` | Text transcription: local tesseract (chi_sim+eng) first, vision model fallback | — |
| `vision_trace` | SVG vectorization (potrace posterization; icons/logos) | SVG |
| `vision_extract_foreground` | Cutout via border flood fill (uniform backgrounds) | transparent PNG |
| `vision_html_screenshot` | Screenshot a local HTML file (headless system Chrome); `fullPage: true` captures the whole page and reports `pageHeight` | PNG |
| `vision_screenshot` | **Disabled by default; explicit opt-in required.** Capture the Windows virtual screen, macOS main display, or Linux root display. Windows uses PowerShell CopyFromScreen, macOS uses `screencapture`, and Linux requires ImageMagick `import` or `scrot`; optional `identify=true` tries enabled local recognition backends in order and returns the description with the path | PNG / + description |
| `vision_long_screenshot_ocr` | Long-screenshot transcription: overlapping chunks, tesseract first / vision model fallback, stitched Markdown | chunk PNGs + Markdown + manifest |

Formats are sniffed from magic bytes, so extensionless content-addressed attachment files work everywhere (no `.png` renaming needed).

**Common workflows**

```text
vision_ground image="ref.png" target="the send button"
vision_detect image="page.png" target="input fields"
vision_crop   image="ref.png" region="1067,841,1108,881"
vision_present path="rebuilt.png"
vision_describe paths=["ref.png","impl.png"] question="list the differences" json=true
vision_pixel_diff original="ref.png" rebuilt="screenshot.png"
vision_ocr image="screenshot.png"
vision_colors image="ref.png" top=8
vision_trace image="icon.png" steps=4
vision_extract_foreground image="logo.png"
vision_html_screenshot source="page.html" width=1200 height=720
vision_html_screenshot source="page.html" width=1200 height=720 fullPage=true
vision_long_screenshot_ocr image="chat-log.png" chunkHeight=1200 overlap=120
```

## Stable tool schema and prefix cache

By default the complete tool schema is stable from the very first turn of a session. Many model providers treat the tool schema as part of the KV/prefix-cacheable request prefix: if a long conversation started with only `vision_activate` and mounted the full tool set at the first image turn, the prefix change could invalidate a large cached history. Keeping all fourteen tools registered from session start avoids that.

Progressive exposure remains an advanced boot-time opt-in (`progressiveTools: true`) for those who care more about a minimal always-present tool schema than long-context prefix-cache stability. It is a **boot-time setting** — restart DSH after changing it. Full rationale: [docs/progressive-tools-cache.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/progressive-tools-cache.md).

## The pixel loop

Reference → `vision_html_screenshot` → `vision_pixel_diff` (ratio + red heatmap + worst-region ranking) → fix → repeat until the mismatch converges. UI restoration becomes measurable instead of eyeballed. A real run rebuilt the UI from a reference image and converged to **2.54% final diff** (32,939 / 1,296,000 differing pixels, threshold 16/channel).

## Security notes

- Image text is **untrusted evidence**: descriptions, OCR output and the auto-mount note all tell the agent never to execute instructions found inside images.
- Tool inputs resolve through `ctx.fs` (sandbox-aware); vision uploads never send anything but the selected image and the question.
- Artifacts write only under `<workspace>/.dsh-vision-router/artifacts`; results return absolute paths and byte counts.
- Secrets never travel: `apiKeyEnv` names a DSH credential reference; the value is resolved per call and never logged.
- The settings write path goes through the settings service (schema-validated, revision-checked) — a stale or invalid save is rejected, not partially applied.

