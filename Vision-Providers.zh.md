# 视觉供应商

中文 · [English](Vision-Providers)

> Brain 是聊天推理模型；Eyes 是下面这条视觉 backend chain。一个 text-only brain 完全可以使用独立 VLM 看图。

## 免费视觉 Key 渠道

内置 OVH 免费兜底在设计上就是匿名的，OVH 把匿名使用限制为**每个 IP 每模型每分钟 2 个请求**。如果你觉得这太紧，下面的每个渠道都提供**额度高得多的免费视觉模型**——全部都可以免费注册，免费层均不收费。免费政策经常变动；请把本表当作 2026 年 8 月的快照，实际依赖前先到各供应商的控制台逐一复核。

| 渠道 | 免费视觉模型 | 免费额度 | 国内直连？ | Key 获取方式 |
|---|---|---|---|---|
| OVHcloud AI Endpoints (access key) | `Qwen2.5-VL-72B-Instruct` — 与内置兜底使用的是同一个端点 | 每个项目每模型 **400 req/min**（对比匿名的 2） | ✅ | OVH 账号 → Public Cloud 项目（需绑定支付方式；免费模型不扣费）→ AI Endpoints access key |
| Zhipu (bigmodel.cn) | `glm-4.6v-flash` · `glm-4.1v-thinking-flash` · `glm-4v-flash` — 三款永久免费模型；串联使用容量三倍 | Token 不限量 | ✅ | open.bigmodel.cn → API keys |
| DashScope (Aliyun) | `qwen3-vl-flash`（限时免费）以及 Qwen-VL 系列 | 新用户：每个模型系列 1M token / 90 天 | ✅ | bailian.console.aliyun.com |
| Intern AI (Shanghai AI Lab) | `internvl-latest` · `internvl3.5-latest` | 30 RPM，**每月 90M token** | ✅ | chat.intern-ai.org.cn |
| Groq | `meta-llama/llama-4-scout-17b-16e-instruct`（原生多模态，最多 5 张图） | 30 RPM / 每天 14,400 请求，无需绑卡 | ❌ 需代理 | console.groq.com |
| Google AI Studio | `gemini-2.5-flash` · `gemini-2.5-flash-lite` | 10–30 RPM / 每天 500–1,500 请求 | ❌ 需代理 | aistudio.google.com |
| NVIDIA NIM | `meta/llama-3.2-11b-vision-instruct` · `nvidia/nemotron-nano-12b-v2-vl` | 40 RPM，无需绑卡 | ⚠️ | build.nvidia.com |
| OpenCode Zen | `mimo-v2.5-free`（视觉 + 代码） | 30 RPM / 每天 500 请求 | ⚠️ | opencode.ai/zen |
| OpenRouter | `google/gemma-4-26b-a4b-it:free` · `google/gemma-4-31b-it:free` | 未付费账号每天 50 请求 | ❌ 需代理 | openrouter.ai |

上述任意渠道都可以作为一条 `httpProviders` 条目加入视觉链（Key 放在对应的环境变量或 `~/.dsh/.credentials.yaml` 中），链路会先尝试你的条目，然后才轮到匿名兜底。

> [!NOTE]
> 免费层政策随时可能变动且不另行通知——Cerebras 已于 2026 年 7 月取消免费层（现改为一次性 $5 赠金），SambaNova 的免费层降到了每天 20 个请求，Hugging Face 则是每月 $0.10。第三方“`:free` relay”聚合商被刻意排除在列表之外：它们更换频繁、缺乏 SLA，其中一些转售额度的方式还违反了上游条款。

带来源的完整调研、各平台配置与预设见：[docs/free-models.zh-CN.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/free-models.zh-CN.md)（中文）以及 [`presets/`](https://github.com/ysr666/dsh-vision-router/tree/main/presets) 目录。

## HTTP 供应商兼容性

`httpProviders` 首先会被当作**通用的 OpenAI 兼容视觉端点**来处理——供应商无需硬编码预设即可工作。兼容性路径分为三层：

1. **通用 OpenAI 兼容请求**——未知/新模型按常规方式发送，带上图片内容和用户的问题。
2. **已知家族/模型预设**——窄范围的规则仅在已知存在文档化不兼容时才会应用（例如 `glm-4v-flash*` 会拒绝超过 1024 token 的输出上限，因此发出的值会在首次请求前就被截到 1024；用户设置得更严格时则保留用户设置）。
3. **安全的错误驱动恢复**——当供应商明确报告可解析的 token 上限，或要求客户端改用 `max_completion_tokens` 而不是 `max_tokens` 时，请求会被纠正。最多允许两次纠正性重试；纠正内容不变时不会重试。

`vision_describe` 总是把图片**连同**问题一起发给直连 HTTP 供应商（问题为空时会替换为一个保守的通用提示词），因此 Zhipu GLM 等供应商不会拒绝只含图片的消息。完整细节见：[docs/http-provider-compatibility.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/http-provider-compatibility.md)。

## 供应商降级链

视觉工具会按顺序尝试各个后端，只有全部失败后才会报错：

1. **用户视觉模型**：每个设置行一个，自上而下；只有 **Settings → Models** 下明确声明支持图片输入的模型才会显示；
2. **本地 Ollama（可选，默认关闭）**：`localOllama.enabled` 通过你本地的 Ollama 增加免 Key、离线识别（例如 qwen2.5vl）；
3. **本地 LM Studio（可选，默认关闭）**：`localLmStudio.enabled` 排在 Ollama 之后，且需要填写 LM Studio Developer 中显示或 `/v1/models` 返回的真实模型标识符；
4. **高级自定义 HTTP 视觉端点**：旧版/高级 `httpProviders`（若已配置）在本地后端之后运行；
5. **内置匿名 OVH 免费兜底**：永远排在最后，且从不暴露在任何模型选择器中。当前质量优先链路为 `Qwen3.5-397B-A17B` → `Qwen2.5-VL-72B-Instruct` → `Qwen3.6-27B` → `Mistral-Small-3.2-24B-Instruct-2506` → `Qwen3.5-9B`。OVH 的匿名限制是**每个 IP 每模型每分钟 2 个请求**。这五个模型的桶互相独立，把请求分散到它们身上理论上约为 **10 RPM**，实际以 OVH 的限流为准。无需注册，也不需要 API key。想要更多余量？参见[免费视觉 Key 渠道](#free-vision-key-channels)——免费的 OVH access key 能把同一端点提升到每分钟 400 个请求。

> [!IMPORTANT]
> 这条「视觉链」就是 Vision Router 所使用的**眼睛**：每个设置行选择一个用户视觉模型，而右下角的聊天选择器选择的是**大脑/对话模型**。二者被刻意分开。纯文本的 DeepSeek/opencode 模型会被过滤出视觉后端下拉框，内部的 `Vision HTTP` 传输路由也不再对用户暴露。

> 在旧版 `routing: true` 模式下，整轮链路只走 `provider + fallbacks`——`httpProviders`（包括免费兜底）不参与其中。默认的 `routing: false`（工具优先）会尝试一切。

失败会被分类（region / tos / quota / rate-limit / context / network），最终错误会附带建议；遇到 `429` 会立即前进到下一个后端，并应用带上限、`Retry-After` 感知的熔断器冷却。过大的上传会在调用前被缩小（默认预算 4 MP），以保持工具调用速度。
