# 社区与对比

中文 · [English](Community)

## 方案对比

**一句话总结**：多数 dsh 视觉插件把图像转换成*文本描述*交给 DeepSeek（描述桥——有损）；本插件把含图的那一轮*直接交给视觉模型*（路由桥——像素保真），并内置免 Key 免费兜底。

| | 手动切换模型 | MCP 视觉桥 | dsh-vision-router |
|---|---|---|---|
| 像素保真度 | ✅ 完整（切换后） | ❌ 仅文本描述 | ✅ 完整，作用于含图的那一轮 |
| 自动 | ❌ | ✅ | ✅ |
| 日常模型不受影响 | ❌（整个会话被切换） | ✅ | ✅ |
| 供应商故障恢复 | ❌ | ❌ | ✅ 降级链 |
| 可复用的结构化查询 | — | 部分 | ✅ JSON 模式 + 缓存 |
| 开箱即用免费 | ❌ | ❌ | ✅ 内置免 Key 端点 |
| 契合 dsh 组合机制 | — | 外部服务器 | ✅ 一行插件行 |

## 社区项目

与现有 dsh 社区项目的差异（这些项目都很优秀，各有侧重；描述依据截至 2026-08 的各项目 README）：

| 项目 | 实现方式 | 本插件的差异 |
|---|---|---|
| [dsh-vision-sidecar](https://github.com/121103qwq/dsh-vision-sidecar) | 用外部 VLM 预先描述图片；描述作为一条消息进入会话交给 DeepSeek；默认使用 LLM7.io 匿名端点（OVHcloud 列为免 Key 备选） | 描述桥；本插件增加原始图像路由，`vision_describe` 按需提供描述 |
| [dsh-vision-proxy](https://github.com/Flyvhidbwo/dsh-vision-proxy) | 包裹一条供应商路由，在请求流中把图像转写为文本 | 转译桥；本插件不包裹任何供应商——它通过 `agent/request` 瀑布改写路由 |
| [dsh-vision-provider](https://github.com/libinyam/dsh-vision-provider) | 注册 `DeepSeek + Vision` 组合路由：图片在到达 DeepSeek 之前先由所选视觉模型描述 | 双模型桥思路；本插件在此基础上增加自动路由、降级链与工具 |
| [modlens](https://github.com/liustack/modlens) | 首个 dsh 视觉插件；复用本机 Claude Code/Codex/OpenCode/Pi 登录作为视觉引擎 | 引擎复用思路；本插件自带供应商链，不依赖任何其他本地 CLI |
| [dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) | 十个意图感知的视觉工具（Q&A/OCR/像素校验/UI 还原），按需显式调用 | 工具集更广；本插件增加整轮自动路由与免 Key 免费兜底 |
| [dsh-tool-vision](https://github.com/Scorp1o117/dsh-tool-vision) | 一个 `inspect_image` 工具加一个 `agent/pre-step` 瀑布桥（粘贴的图片在进入日志前变成工具提示） | 类似的瀑布桥；本插件增加整轮路由、降级链、缓存与免费端点 |

## 设计来源

本项目的 deep-vision 工具层与 UI 还原工作流参考了 [Anionex/agent-vision-toolkit](https://github.com/Anionex/agent-vision-toolkit) 及其 DSH 原生实现 [Anionex/dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit)。具体而言，本项目借鉴了它们的意图驱动的工具选择、渐进式工具暴露、像素差分校验闭环，以及视觉工具分解与命名的部分做法，包括长截图 OCR、前景提取和 HTML 截图工具。

`dsh-vision-router` 中所有代码均为独立实现。在上述所参考的设计思路之外，本项目独立开发了轮级/工具优先的视觉路由、DSH 准入/封装集成、多后端供应商与故障降级链、内置免费视觉链、附件/图像记忆处理、缓存以及相关的运行时韧性机制。

我们感谢 Anionex 此前的贡献以及更广泛的 DSH 社区。清晰的署名与独立迭代可以并存；二者都有助于保持 DSH 生态开放、协作与健康。

## 致谢

本项目借鉴了上述所有项目的思路——尤其是 [dsh-vision-sidecar](https://github.com/121103qwq/dsh-vision-sidecar) 对免 Key 免费端点的探索（LLM7.io 与 OVHcloud 匿名档）。感谢 [dsh-vision-proxy](https://github.com/Flyvhidbwo/dsh-vision-proxy)、[dsh-vision-provider](https://github.com/libinyam/dsh-vision-provider)、[modlens](https://github.com/liustack/modlens)、[dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) 与 [dsh-tool-vision](https://github.com/Scorp1o117/dsh-tool-vision) 的作者们。
