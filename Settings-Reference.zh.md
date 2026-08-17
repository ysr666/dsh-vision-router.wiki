# 配置参考

中文 · [English](Settings-Reference)

> Web 入口：**Settings → Plugins → Plugin config → 视觉路由（自动识图）**。普通用户通常只需要选择 `+ Auto Vision`；其余配置用于后端、性能、隐私和高级路由。

## Web 设置

Web profile 在 **Settings → Plugins → Plugin config** 下注册了一张**视觉路由（自动识图）**设置卡。卡片顶部的说明写明了大多数用户唯一需要的一步：**返回聊天 → 右下角模型选择器 → 选择「+ 自动识图」模型组 → 发送图片**。其余控件属于高级定制：

- **自动创建「+ 自动识图」模型组**：默认开启；实时跟随模型目录，无需重启；
- **手动自动识图范围（可选）**：仅用于禁用自动包装或限定选定模型；
- **视觉后端链**：`vision_describe` 等工具真正使用的具备图片能力的模型；内置的免费 Qwen 通常已足够，纯文本模型不应放在这里；
- 旧版整轮路由、视觉工具、图片块重写和隐身模式（仅官方 DeepSeek 路由）的开关；
- 超时、包装/链路路由名、代理等高级参数；
- 每个字段都会显示「已覆盖」徽标，支持一键重置，另有放弃/保存；
- **Test connection（测试连接）**按钮优先探测已启用的本地后端，验证其配置的模型出现在 `/v1/models` 中，否则探测第一个可用的视觉供应商；
- **Check for updates（检查更新）**按钮（另有自动非阻塞检查）可提供经过验证的一键更新；参见 [docs/update-check.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/update-check.md)；
- 产出产物的工具会渲染专属调用卡，展示结果事实和打开文件按钮。

> 「+ 自动识图」背后的模型组机制、`autoWrapProviders` / `wrappedProviders` 与隐身模式在[路由机制](Routing.zh)页面有详细说明。

<p align="center">
  <img src="https://raw.githubusercontent.com/ysr666/dsh-vision-router/main/assets/vision-settings.png" width="72%" alt="The vision-router card in Settings > Plugins > Plugin config." />
</p>

> PR [#8](https://github.com/ysr666/dsh-vision-router/pull/8) 升级了面板：目录驱动的模型下拉框、可增删的降级行和代理设置。

## 配置

所有配置均为可选；默认值开箱即用。可通过 Web 设置卡或 profile 补丁修改：

| 字段 | 默认值 | 含义 |
|---|---|---|
| `provider` / `model` | `vision-http` / `ovh/Qwen2.5-VL-72B-Instruct` | **视觉后端**简写路由（由适配器支持的供应商 + 真正接受图片的模型） |
| `fallbacks` | `[]` | 简写视觉供应商的备用图片模型 |
| `providers` | 内置免费 `vision-http` 对 | 多供应商**视觉后端**链 `{ provider, model, fallbacks[] }`，按顺序尝试；不要在此放置纯文本模型 |
| `httpProviders` | 内置 OVH 条目 | 直连 OpenAI 兼容端点 `{ name, baseURL, model, apiKeyEnv, maxTokens }`；通用端点无需预设 —— 参见 [HTTP 供应商兼容性](Vision-Providers.zh#http-provider-compatibility) |
| `autoWrapProviders` | `true` | 发现已启用的供应商/模型，并实时同步同名的「+ 自动识图」模型组；原模型组保持不变 |
| `wrappedProviders` | `[{ provider: 'deepseek-official', models: [] }]` | 可选的手动包装范围 `{ provider, models[] }`，在禁用自动包装后使用，或用于把某个供应商限定为选定模型；修改实时生效，无需重启 |
| `routing` | `false` | 旧版整轮链路路由（一次性回答）。`false` = 工具优先流程（推荐） |
| `reverseRouting` | `true` | 配合 `routing: true`，把文本轮路由回 `textProvider` |
| `wrapperRoute` / `chainRoute` | `deepseek-vision` / `vision-chain` | 准入包装（路由）路由名 / 降级链路由名（留空禁用） |
| `stealth` | `false` | 接管官方 `deepseek-official` 路由（仅官方行；自定义路由默认自动包装） |
| `textProvider` | `deepseek-official` / `deepseek-v4-pro` | 负责推理的模型（你的日常模型） |
| `tool` / `progressiveTools` / `autoActivateOnImage` | `true` / `false` / `true` | 视觉工具开关 / 渐进式挂载（默认关闭，以保持工具表稳定）/ 开启渐进模式后图片轮自动挂载；`progressiveTools` 为启动时配置 |
| `rewriteImages` | `true` | 重写模型输入中的图片块（缓存描述或工具提示标记）；UI 日志保留图片 |
| `desktopScreenshot` | `false` | 可被模型调用的 `vision_screenshot` 桌面截图工具的隐私开关；每次截图前实时检查 |
| `freeFallback` | `true` | 在显式的本地/自定义 HTTP 后端之后追加匿名 OVH 模型；关闭此项绝不会禁用显式配置的本地后端 |
| `localOllama` | `{ enabled: false, baseURL: 'http://127.0.0.1:11434/v1', model: 'qwen2.5vl', format: 'openai' }` | **本地视觉后端（合并自 dsh-vision）**：启用后 `local-ollama` 领跑 HTTP 视觉链；Ollama 不在线时自动跳过；`format` 选择 `openai`（`/chat/completions`）或 `anthropic`（`/messages`）；可选的 `temperature` / `top_p` 仅在显式设置时才发送，否则遵循本地服务器默认值 |
| `localLmStudio` | `{ enabled: false, baseURL: 'http://localhost:1234/v1', model: '', format: 'openai' }` | **本地 LM Studio 后端（合并自 dsh-vision）**：排在 Ollama 之后、自定义/云端 HTTP 后端之前；启用它需要填写 LM Studio Developer 中显示或 `/v1/models` 返回的真实模型标识符；支持同样的可选采样字段，而 `format: 'anthropic'` 需要 LM Studio 0.4.1+ |
| `instantDescribe` | `false` | **即时本地翻译（合并自 dsh-vision）**：开启且至少一个本地后端可用时，未缓存的图片块会在首个模型步骤之前完成识别；先试 Ollama 再试 LM Studio，共享超时预算，多图批次并发执行（最多 3 张），失败时回退到静态工具提示标记 |
| `localDescribeStyle` | `plain` | **本地识别输出风格（合并自 dsh-vision）**：`plain` = 平铺描述；`structured` = 结构化识别（【初步判断】/【细节】/【空间结构】/【原图尺寸】），更适合截图分析 |
| `downscale` / `downscaleMaxPixels` | `true` / `4000000` | 调用前自动缩放及其像素预算（延迟保护） |
| `cache` / `cacheTtlSeconds` / `cacheMaxEntries` | `true` / `3600` / `200` | 视觉答案缓存 |
| `timeoutMs` | `120000` | 每次视觉调用的超时上限 |
| `artifactsDir` | `.dsh-vision-router/artifacts` | 产物目录（相对于会话工作区） |
| `proxy` / `proxyHosts` | `''` / openrouter hosts | 可选的代理，仅作用于视觉供应商主机 |
| `catalogCorrections` | `true` | 内置目录路由修正：当已安装的 pi-ai 目录把某个已知模型路由到错误的线路协议时（例如把 `opencode-go/qwen3.6-plus` 路由到 OpenAI chat completions，而 OpenCode Go 仅在 `/v1/messages` 上提供该模型），插件会改用修正后的协议直接应答该后端。每条修正在目录上游修复后自动失效 |

### 本地 Ollama 视觉后端（合并自 dsh-vision）

> **增量作者**：[shaoqiuyuavailable](https://github.com/shaoqiuyuavailable)（路由器本地视觉增量）
>
> **设计致谢**：本地视觉后端（Ollama / LM Studio 双后端、即时识别、结构化输出、截图识别、同图记忆去重、失败回退占位、并发防雪崩、超时保护）的设计继承自
> [dsh-vision](https://github.com/shaoqiuyuavailable/text-llm-vision/tree/dsh-vision) ——
> 在此合并进 HTTP 视觉链，并补充了逐级降级与双协议支持。

一条可选的免 Key、本地优先的视觉路径，用于私密、免费、离线的识别。它以 `local-ollama` 的身份接入现有 HTTP 视觉链；若它失败，仍可继续尝试已配置的云端后端，除非你刻意配置了仅本地的链路。

**1. 安装 Ollama 并拉取视觉模型**

```sh
# https://ollama.com —— 然后：
ollama pull qwen2.5vl
```

**2. 启用它** —— 在设置卡的「Local vision（本地视觉）」组中开启，或通过 profile 补丁：

```yaml
- id: vision-router
  config:
    localOllama:
      enabled: true
      baseURL: 'http://127.0.0.1:11434/v1'   # OpenAI 兼容端点
      model: 'qwen2.5vl'
      temperature: 0.5                        # 可选；低温度识别更稳定
      top_p: 0.8                              # 可选；不设置 = 服务器默认值
    instantDescribe: true                     # 在首个模型步骤识别图片
    localDescribeStyle: 'structured'          # 'plain' | 'structured'
```

**3. 会发生什么**

- 启用后，`local-ollama` 领跑 HTTP 视觉链。若要严格只走本地，删除云端视觉行/自定义 HTTP 端点并关闭 `freeFallback`。
- **LM Studio 用法相同** —— 在同一个「Local vision（本地视觉）」组中启用 `localLmStudio`，填入其 OpenAI 兼容端点（默认 `http://localhost:1234/v1`），并输入 Developer 或 `/v1/models` 中显示的精确模型标识符。它排在 `local-ollama` 之后、自定义/云端 HTTP 后端之前。
- 每个本地后端都能通过 `format` 使用 **OpenAI 或 Anthropic 格式**（默认 `openai`）。Anthropic 模式路由到 `/v1/messages`，携带 `anthropic-version` 与 base64 图片源；`x-api-key` 仅在配置了 Key 时才发送。该端点要求 LM Studio 0.4.1 或更高版本。
- 若本地后端不在线或调用超时，会自动跳过该项，链路下落到云端后端 —— 任何调用都不会中断。
- `instantDescribe` 会在首个模型步骤之前按顺序尝试已启用的本地后端（先 Ollama，后 LM Studio）。多张未缓存图片并发执行（最多 3 张）；单张失败不会阻塞其他图片，附件记忆命中则直接复用，不再发起本地请求。
- `vision_screenshot` 默认禁用。单独开启桌面截图后，`identify=true` 会使用相同的 Ollama → LM Studio 降级。
- 可在日志中用 `image turn — instantDescribe=… localBackends=…` 核对运行时决策，用 `instant local describe recognized N/M uncached image(s), C cached, F failed attempts` 核对识别结果。
