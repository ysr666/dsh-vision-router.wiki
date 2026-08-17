# 快速开始

中文 · [English](Getting-Started)

## 快速上手

### 1. 安装插件

对于普通的 npm/npx 安装方式，只需一条命令即可完成安装：

```sh
npx @deepseek-ai/dsh plugin --profile web add dsh-vision-router
```

> [!NOTE]
> 第三方 `dsh-web-plugin-manager` / `dshpm` **v0.4.2+** 同样兼容：其质量门现在能正确放行 `@deepseek-ai/schemastery` 作为运行时依赖。上文的官方 DSH CLI 仍是推荐的安装途径。

如果你通过 pnpm 从源码检出运行 DeepSeek Harness，请改用工作区脚本——`dsh` 不一定在你的 shell `PATH` 中：

```sh
cd deepseek-harness
pnpm dsh plugin --profile web add dsh-vision-router
```

如果你已经全局安装了 DSH CLI 且 `dsh` 在 `PATH` 中，也可以使用更简短的 `dsh ...` 形式。安装完成后，照常启动或重载 DSH Web 即可。

> [!NOTE]
> 如果你把插件安装进了一个**已经长期运行的 Web 进程**，请让该 DSH Web 进程重载一次，以便发现插件包本身。插件加载之后，增删模型或更改包装器作用域会**热更新，无需再次重启 DSH**。

### 2. 在聊天中切换到「+ 自动识图」模型组

插件加载后，会发现 **Settings → Models** 下启用的模型组，并创建同名的自动识图条目。例如：

```text
opencode-go                 ← 原始模型组，保持不变
opencode-go + Auto Vision   ← 发图片时选这个
```

> [!IMPORTANT]
> **发送图片前，请打开聊天输入框右下角的模型选择器，选择带有「+ 自动识图」标记的模型组。**
>
> Vision Router 有意**不修改原始模型组**。如果对话仍走原本只支持文字的 opencode / DeepSeek 路由，DSH 可能会以“当前模型不支持图片”为由拒绝图片，*根本轮不到 Vision Router 处理*。这是模型入口选择问题，不是视觉后端坏了。

自动识图模型组跟随 DSH 的实时模型目录。增删模型或更改包装器作用域无需重启。

### 3. 粘贴或上传图片

选择「+ 自动识图」模型组后，正常粘贴或上传图片即可。默认情况下，完整的视觉工具表自会话开始就保持稳定，因此智能体可以在需要时立即跨多个步骤使用 `vision_describe`、`vision_ground`、`vision_crop` 等工具。

内置的匿名 OVH 视觉兜底已经配置好，因此正常使用图片无需注册或 API Key。**右下角的聊天选择器只负责选择大脑/对话模型**；视觉后端不属于那里。高级选项位于 **Settings → Plugins → Plugin config → 视觉路由（自动识图）**：每个视觉后端行都可以选择 **Settings → Models** 下已配置的任何可调用的生成式用户模型。DSH 的图片能力元数据仅供参考：未声明或仅标注为文字型的模型仍然可选，并会显示警告。运行时 Vision Router 总是先尝试供应商注册的 DSH 适配器——包括 WebSocket、RPC 和私有传输——真正失败后才会降级。只有当明确识别出 http(s) OpenAI Chat Completions 端点时，才会使用直接兼容桥接。把所有用户行留空也是合法的；OVH 链始终是最终兜底。`Vision HTTP` 是内部传输路由，不是用户应当选择的模型组。

### 看看实际效果

*左图：一个图片轮次——用户发送一张图片，智能体通过免费链调用 `vision_describe` 并给出回答。右图：完成后的结构化回答。*

<p align="center">
  <img src="https://raw.githubusercontent.com/ysr666/dsh-vision-router/main/assets/dsh-conversation-image-qa.png" width="49%" alt="A conversation turn in which the agent looks at an uploaded image through vision_describe." />
  <img src="https://raw.githubusercontent.com/ysr666/dsh-vision-router/main/assets/dsh-conversation-image-qa-result.png" width="49%" alt="The agent's structured answer describing the image content." />
</p>

## 环境要求

- DeepSeek Harness Web profile。普通安装可用 `npx @deepseek-ai/dsh ...`；源码检出用 `pnpm dsh ...`。裸 `dsh ...` 命令仅在 CLI 已位于你的 shell `PATH` 中时可用。
- Node ≥ 22（宿主侧）。
- 默认免费链无需 API Key；只有付费 `httpProviders` 需要凭证引用（`apiKeyEnv`）。
- 只有 `vision_html_screenshot` 需要 Chrome / Chromium / Edge；其他所有工具无需浏览器即可工作。
- 桌面截屏是可选开启的。Windows 和 macOS 使用操作系统提供的截屏设施；Linux 需要 ImageMagick `import` 或 `scrot`，以及一个可截屏的桌面会话（Wayland 支持取决于环境）。
- Tesseract 是可选的：本地引擎缺失时，`vision_ocr` 会降级到视觉模型。

## 安装与生命周期

### 安装

普通 npm/npx 安装——一条命令：

```sh
npx @deepseek-ai/dsh plugin --profile web add dsh-vision-router
```

从 DeepSeek Harness 源码检出：

```sh
pnpm dsh plugin --profile web add dsh-vision-router
```

可选验证：

```sh
npx @deepseek-ai/dsh --profile web --dump-config | grep vision-router
# 源码检出：pnpm dsh --profile web --dump-config | grep vision-router
```

首次把插件加入一个已经长期运行的 Web profile 时，请让该 Web 进程重载插件包；宿主在启动时通过 `dsh.client` 发现浏览器包。**插件加载后，模型目录和包装器作用域的变更会热更新，无需重启。**

### Oh-DSH Desktop

[Oh-DSH Desktop](https://github.com/hust-open-atom-club/oh-dsh) 自带打包的 DSH 运行时和自己的 home 布局：桌面端在 `~/.ohdsh` 下运行 `desktop` profile，**不会**加载普通的 `~/.dsh` profile。因此上文的 `--profile web` 命令在该产品上会安装到错误的环境。

将 `DSH_HOME` 指向 Oh-DSH 的 home，即可安装到桌面 profile：

```sh
DSH_HOME=~/.ohdsh npx @deepseek-ai/dsh plugin --profile desktop add dsh-vision-router
```

（Windows PowerShell：先运行 `$env:DSH_HOME = "$env:USERPROFILE\.ohdsh"`，再执行同样的命令。）

> [!WARNING]
> Oh-DSH Desktop ≤ 0.1.5 内置 DSH `0.1.0-rc.5`。`dsh-vision-router` v1.4.1 及更早版本会在启动时使该运行时崩溃（`configurable provider "deepseek-official" is already declared`，表现为 `DSH runtime exited before readiness`）。请安装 v1.4.2+。

如果损坏的安装已经导致桌面端无法启动，请打开 `~/.ohdsh/profiles/desktop/package.json`，从 `dependencies` 和 `dsh.profile.bundles` 中移除 `dsh-vision-router` 条目，保存后重启桌面端。

一旦社区目录收录了本插件，Oh-DSH Desktop 内置的插件市场（搜索 → 准备 → 隔离预览 → 应用，并带 `previous` 快照用于恢复）也能使用；请勿将市场安装与上文的直接命令混用。内置的 `@oh-dsh/vision`（`view_image`）与本插件可以共存——工具名不会冲突。

### 禁用 / 重新启用

```yaml
- id: vision-router
  disabled: true
```

改回 `false` 即可重新启用。卸载会移除包装器路由、工具、技能和设置卡；已缓存的产物文件会保留。

### 升级

```sh
# 普通 npm/npx 安装 —— 显式安装目标版本；裸 `update` 会被 pnpm v11
# 静默拦下发布不足 24 小时的新版本
npx @deepseek-ai/dsh plugin --profile web add dsh-vision-router@<version>

# DeepSeek Harness 源码检出
pnpm dsh plugin --profile web add dsh-vision-router@<version>
```

设置保存在 profile 的设置提供方中，升级后仍然保留。设置卡的一键更新会显式安装注册表确认过的版本，并在之后校验已安装的 manifest——它绝不会仅凭包管理器的退出码就报告成功。只有当宿主 DSH CLI 能追溯到真正的 `@deepseek-ai/dsh` 包时，更新器才会运行；完整的安全模型见 [docs/update-check.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/update-check.md)。

> **新版本未生效（`downloaded 0` / `added 0`）：** pnpm v11 会扣住发布不足 24 小时的版本；按上文方式显式安装目标版本（pnpm 会自动豁免），或者运行 `npx dsh-vision-router repair` 修复过期的版本锁定 profile 豁免，让更新立即生效。

> **从 bundle 补丁之前的安装（v0.x）升级：** 现在软件包通过自己的 bundle 补丁挂载自身，因此 `~/.dsh/profiles/<profile>/cordis.patch.yml` 中残留的手动条目会与之重复，`dsh web` 启动时会以 `duplicate loader entry id: vision-router` 报错失败。删除旧块：
>
> ```yaml
> - insert:            # 删除整个块
>     - id: vision-router
>       name: dsh-vision-router
> ```
>
> 若想保留自定义设置，请换成普通的按 id 覆盖（不要 `insert`）：
>
> ```yaml
> - id: vision-router
>   config:
>     # 你的覆盖配置 …
> ```

> **从 v1.1.x 升级后，像素工具报 `colourspace: parameter space not set` 失败：** v1.1.0 时代遗留的旧版 sharp 0.34.0 仍留在 profile 中，其 libvips DLL 与同一进程内宿主的 sharp 0.35.3 冲突（issue #42 / #75）。删除 `~/.dsh/profiles/<profile>/node_modules/sharp` 和 `~/.dsh/profiles/<profile>/node_modules/@img` 后重启，或在 profile 内运行 `pnpm install`。自 v1.2.2 起，插件会在运行时检测旧版本并自行打印同样的指引。

### 卸载

```sh
# 普通 npm/npx 安装
npx @deepseek-ai/dsh plugin --profile web remove dsh-vision-router

# DeepSeek Harness 源码检出
pnpm dsh plugin --profile web remove dsh-vision-router
```

这会移除依赖和 bundle 层。如果你曾手动禁用自带的 DeepSeek 行，请在你的 profile patch 中重新启用它。

### 恢复：doctor / repair

如果启动因 profile manifest 损坏而失败，或更新静默无效，独立的 `doctor` / `repair` CLI 可以在无需先启动 DSH 的情况下诊断并修复。参见 [故障排查 → Doctor / repair CLI](Troubleshooting.zh#doctor--repair-cli)。
