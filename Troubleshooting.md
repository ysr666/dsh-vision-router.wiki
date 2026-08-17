# Troubleshooting

English · [中文](Troubleshooting.zh)

> 最先检查：发送图片前，聊天右下角是否选中了带 **`+ Auto Vision`** 的模型组。

## Common issues

### Using dsh-web-ui / dsh-web-ui-all together

If `dsh-web-ui` / `@linxin666/dsh-web-ui-all` is installed alongside Vision Router, its `dsh-tool-describe-image` send hook can rewrite image uploads into `describe-image` references before downstream vision plugins receive the original image block.

`dsh-web-ui` now provides an explicit compatibility switch. Go to **Settings → Plugin config → Image understanding** and turn off **“Rewrite images to describe-image references on send”**, or set `interceptImageSend: false`. Image sends will then pass through unchanged so `dsh-vision-router` can receive the original image block. The switch is read on every send, so no hook reinstall or DSH restart is required.

See [dsh-web-ui#301](https://github.com/zhu1090093659/dsh-web-ui/issues/301) for the upstream compatibility change.

### Startup fails with `Unexpected token ... is not valid JSON` (UTF-8 BOM)

**Symptom:** `dsh web` / `pnpm dsh web` exits immediately at startup:

```
SyntaxError: Unexpected token ...
is not valid JSON
at JSON.parse (<anonymous>)
at readProfileManifest (packages/boot/app-boot/src/profile.ts)
```

**Cause:** `~/.dsh/profiles/<profile>/package.json` was saved as **UTF-8 with BOM** by an editor. The invisible `\uFEFF` character at the start makes `JSON.parse` fail, because JSON does not allow it before the opening brace.

**Recommended fix:** run Vision Router's standalone repair command. It does not require DSH to boot first; it locates the profile, detects a UTF-8 BOM, removes only the three leading BOM bytes, and then validates the JSON again:

```sh
npx dsh-vision-router repair --profile web
```

To diagnose without changing the file:

```sh
npx dsh-vision-router doctor --profile web
```

Replace `web` if you use another profile, or omit `--profile` to scan all profiles.

Manual fallback: in VS Code, use “Save with Encoding” → `UTF-8` (without BOM). If `repair` removes the BOM but the JSON is still invalid, it will not guess or rewrite any other JSON content; inspect the file manually.

## Doctor / repair CLI

Vision Router ships a small standalone diagnostic CLI that does **not** need DSH to boot first, so it still runs when DSH exits while parsing a broken profile manifest. It is a recovery/diagnostic tool, not a replacement installer — normal installs stay on the `dsh plugin add` commands.

```sh
npx dsh-vision-router doctor                 # scan all profiles
npx dsh-vision-router doctor --profile web   # inspect the Web profile only
```

`doctor` locates the DSH home (`$DSH_HOME` when set, otherwise `~/.dsh`), scans profile `package.json` files and reports:

- UTF-8 BOM bytes, validating the JSON after ignoring a leading BOM for diagnosis;
- whether `dsh-vision-router` is present as a profile dependency and bundle layer;
- version-pinned `minimumReleaseAgeExclude` entries in the profile's `pnpm-workspace.yaml` that would hold back the next release:

```text
✗ web — … — release-age exemption version-pinned (dsh-vision-router@1.2.0) — releases younger than 24h will not be picked up
```

`repair` has two bounded fixes:

1. **UTF-8 BOM** — removes only the three-byte BOM prefix (`EF BB BF`) when present, then validates the remaining JSON. It never reformats or rewrites other profile contents; if the JSON is still invalid for another reason it reports that and stops.
2. **Stale release-age exemption** (the “update does nothing” gate) — rewrites version-pinned exemptions to bare names (`dsh-vision-router`, `@deepseek-ai/*`), which exempt every future version so upgrades take effect immediately again. Unrelated entries and the rest of the file are left untouched.

```sh
npx dsh-vision-router repair --profile web
```

Full reference: [docs/doctor.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/doctor.md) · update-check safety model: [docs/update-check.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/update-check.md).

Still stuck? Open an [issue](https://github.com/ysr666/dsh-vision-router/issues) or ask in the QQ community group `1105463028`.
