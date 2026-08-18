# dsh-vision-router Wiki

English · [中文](Home.zh)

> Eyes for text-only DeepSeek Harness agents — **paste an image and it just works.** DeepSeek stays the brain; a built-in keyless free vision chain and fourteen deep tools do the seeing. Free out of the box: no account, no API key, no Python, one command.

The [README](https://github.com/ysr666/dsh-vision-router) is the project front page and quick introduction; this wiki is the complete manual.

> [!NOTE]
> 📌 **Current stable release: v1.6.0** — explicit vision-backend authorization (paid visual models merely configured in DSH are no longer callable; the DeepSeek + 自动识图 identity is pinned to official DeepSeek), a fail-closed one-click updater that infers the owning profile, macOS/full-page screenshot fixes, rc.7 Models-directory recovery, corrected install diagnostics, guide-scroll performance, Android/Termux attachment compatibility, and no more install-time pnpm peer warning. See the [CHANGELOG](https://github.com/ysr666/dsh-vision-router/blob/main/CHANGELOG.md) and [Releases](https://github.com/ysr666/dsh-vision-router/releases). This wiki tracks stable `main` only; experimental capability-aware / scene-routing branches are not promised here.

## Start in 30 seconds

```sh
npx @deepseek-ai/dsh plugin --profile web add dsh-vision-router
```

Then go back to chat, pick a model group marked **`+ Auto Vision`** in the lower-right model selector, and paste or upload an image.

> **Remember:** the chat model selector picks the **brain** (the reasoning model); the Vision backend chain under Settings picks the **eyes**. The two are independent — a text-only DeepSeek brain still sees images through a standalone vision model.

## Highlights

- **Original pixels, real answers** — the vision chain reads the image at original resolution (auto-downscaled only to protect latency/quota); your question travels with the image, so answers are about *your* question.
- **Automatic failover with classified errors** — region blocks, ToS filtering, 402 quota, 429 rate limits, context overflow, network failures: the chain walks providers one by one and reports only after all of them failed, with actionable advice.
- **Image memory** — vision answers are cached by attachment content hash; later text turns recall earlier images without re-spending vision calls.
- **A verifiable pixel loop** — reference → screenshot → `vision_pixel_diff` → fix → repeat; UI restoration becomes measurable instead of eyeballed.
- **Stable tool schema** — all fourteen deep tools are registered from session start by default, protecting long-context KV/prefix caches.
- **Selective proxy** — only configured vision-provider hosts go through your local proxy; DeepSeek stays direct.

## Documentation

- **[Getting Started](Getting-Started)** — install, quick start, requirements, upgrade, uninstall, Oh-DSH Desktop
- **[Routing](Routing)** — “+ Auto Vision” model groups, manual wrapper scope, stealth mode, legacy whole-turn routing
- **[Settings Reference](Settings-Reference)** — the Web settings card and the complete configuration reference
- **[Vision Providers](Vision-Providers)** — free key channels, the fallback chain, HTTP-provider compatibility, local Ollama / LM Studio
- **[Architecture](Architecture)** — `1+x` structured bootstrap, the tool set, prefix-cache rationale, the pixel loop, security notes
- **[Troubleshooting](Troubleshooting)** — common conflicts, startup failures, the `doctor` / `repair` CLI
- **[Community & Comparison](Community)** — how it compares, community projects, design lineage, acknowledgements

## Community

- [Repository](https://github.com/ysr666/dsh-vision-router)
- [README (English)](https://github.com/ysr666/dsh-vision-router/blob/main/README.md) · [README（中文）](https://github.com/ysr666/dsh-vision-router/blob/main/README.zh.md)
- [Issues](https://github.com/ysr666/dsh-vision-router/issues) · [Releases](https://github.com/ysr666/dsh-vision-router/releases)
- QQ community group: `1105463028`

## License

[MIT](https://github.com/ysr666/dsh-vision-router/blob/main/LICENSE)
