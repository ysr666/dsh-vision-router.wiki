# 故障排查

中文 · [English](Troubleshooting)

> 最先检查：发送图片前，聊天右下角是否选中了带 **`+ Auto Vision`** 的模型组。

## 常见问题

### 同时使用 dsh-web-ui / dsh-web-ui-all

如果 `dsh-web-ui` / `@linxin666/dsh-web-ui-all` 与 Vision Router 同时安装，它的 `dsh-tool-describe-image` 发送钩子可能会在后续视觉插件收到原始图片块之前，把图片上传改写为 `describe-image` 引用。

`dsh-web-ui` 现已提供显式的兼容开关。进入 **Settings → Plugin config → Image understanding**，关闭 **“Rewrite images to describe-image references on send”**，或设置 `interceptImageSend: false`。之后图片发送将原样通过，`dsh-vision-router` 就能收到原始图片块。该开关在每次发送时都会读取，因此无需重装钩子或重启 DSH。

上游兼容性改动见 [dsh-web-ui#301](https://github.com/zhu1090093659/dsh-web-ui/issues/301)。

### 启动失败并报错 `Unexpected token ... is not valid JSON`（UTF-8 BOM）

**症状：** `dsh web` / `pnpm dsh web` 启动时立即退出：

```
SyntaxError: Unexpected token ...
is not valid JSON
at JSON.parse (<anonymous>)
at readProfileManifest (packages/boot/app-boot/src/profile.ts)
```

**原因：** `~/.dsh/profiles/<profile>/package.json` 被编辑器保存为 **带 BOM 的 UTF-8**。开头的不可见字符 `\uFEFF` 会让 `JSON.parse` 失败，因为 JSON 不允许左花括号之前出现该字符。

**推荐修复：** 运行 Vision Router 的独立 repair 命令。它无需 DSH 先启动；它会定位 profile、检测 UTF-8 BOM、只删除开头的三个 BOM 字节，然后再次校验 JSON：

```sh
npx dsh-vision-router repair --profile web
```

只诊断、不修改文件：

```sh
npx dsh-vision-router doctor --profile web
```

如果你使用其他 profile，请把 `web` 换成对应的名称；省略 `--profile` 则会扫描所有 profile。

手动兜底方案：在 VS Code 中用 “Save with Encoding” → `UTF-8`（不带 BOM）保存。如果 `repair` 删除了 BOM 但 JSON 仍然无效，它不会猜测或改写任何其他 JSON 内容；请手动检查该文件。

## Doctor / repair 命令行

Vision Router 附带一个小型独立诊断命令行工具，它**无需** DSH 先启动，因此在 DSH 因解析损坏的 profile manifest 而退出时仍能运行。它是恢复/诊断工具，不是安装器的替代品——正常安装仍使用 `dsh plugin add` 命令。

```sh
npx dsh-vision-router doctor                 # 扫描所有 profile
npx dsh-vision-router doctor --profile web   # 仅检查 Web profile
```

`doctor` 会定位 DSH 主目录（设置了 `$DSH_HOME` 时用它，否则用 `~/.dsh`），扫描各个 profile 的 `package.json` 文件并报告：

- UTF-8 BOM 字节，诊断时会忽略开头 BOM 后再校验 JSON；
- `dsh-vision-router` 是否作为 profile 依赖和 bundle 层存在；
- profile 的 `pnpm-workspace.yaml` 中版本锁定的 `minimumReleaseAgeExclude` 条目，这些条目会阻碍下一次发布：

```text
✗ web — … — release-age exemption version-pinned (dsh-vision-router@1.2.0) — releases younger than 24h will not be picked up
```

`repair` 提供两项有限修复：

1. **UTF-8 BOM** —— 存在时仅删除三字节 BOM 前缀（`EF BB BF`），然后校验剩余的 JSON。它从不重新格式化或改写 profile 的其他内容；如果 JSON 因其他原因仍然无效，它会如实报告并停止。
2. **过期的发布期豁免**（即「更新无效」这道门槛）—— 把版本锁定的豁免改写为裸名称（`dsh-vision-router`、`@deepseek-ai/*`），这样每个未来版本都会被豁免，升级立即重新生效。无关条目和文件的其余部分保持原样。

```sh
npx dsh-vision-router repair --profile web
```

完整参考：[docs/doctor.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/doctor.md) · update-check 安全模型：[docs/update-check.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/update-check.md)。

仍然卡住？请提一个 [issue](https://github.com/ysr666/dsh-vision-router/issues)，或在 QQ 交流群 `1105463028` 中提问。
