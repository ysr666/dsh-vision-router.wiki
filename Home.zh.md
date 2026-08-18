# dsh-vision-router Wiki

中文 · [English](Home)

> 给 DeepSeek Harness 的纯文本 Agent 装上「眼睛」——**粘贴图片，直接能用。** DeepSeek 负责推理（大脑），内置免 Key 免费视觉链路与十四个深度工具负责看图（眼睛）。开箱免费：无需账号、无需 API Key、无需 Python，一条命令装好。

[README](https://github.com/ysr666/dsh-vision-router) 负责项目首页和快速介绍；Wiki 负责完整使用手册。

> [!NOTE]
> 📌 **当前稳定版本：v1.6.0** —— 视觉后端显式授权（仅在 DSH 里配置过的付费视觉模型不再可被调用、「DeepSeek + 自动识图」身份钉死官方 DeepSeek）、一键更新改为从运行中插件真实路径反查所属 profile（不确定即拒绝）、macOS/全页截图修复、rc.7 模型目录恢复、安装诊断修正、设置引导性能、Android/Termux 附件兼容，并消除每次安装的 pnpm peer 告警。详见 [CHANGELOG](https://github.com/ysr666/dsh-vision-router/blob/main/CHANGELOG.md) 与 [Releases](https://github.com/ysr666/dsh-vision-router/releases)。本 Wiki 只跟进稳定 `main`；实验性的 v2 capability-aware / scene routing 分支不会在稳定 Wiki 中提前承诺。

## 30 秒开始

```sh
npx @deepseek-ai/dsh plugin --profile web add dsh-vision-router
```

安装后回到聊天页，在右下角模型选择器里选择带 **`+ Auto Vision`**（自动识图）的模型组，然后直接粘贴或上传图片。

> **记住：**聊天模型选择器选的是 **brain**（负责推理的模型）；Settings 里的 Vision backend 链选的是 **eyes**（看图的后端）。两者相互独立——纯文本的 DeepSeek 大脑同样可以借独立视觉模型看图。

## 亮点

- **看原图像素，答真问题** —— 视觉链按原分辨率读图（仅为了保护延迟/额度才自动降采样）；你的问题随图片一起送达，回答针对的是*你的*问题。
- **失败自动切换 + 错误分类** —— 地区限制、ToS 风控、402 欠费、429 限流、上下文溢出、网络错误：链路逐个供应商尝试，全部失败后才报错，并给出可操作的修复建议。
- **图片记忆** —— 视觉答案按附件内容哈希缓存；之后的文字轮次能直接回忆起之前的图片，不重复消耗视觉调用。
- **可验证的像素闭环** —— 参考图 → 截图 → `vision_pixel_diff` → 修复 → 重来；UI 还原从「凭感觉」变成「可度量」。
- **稳定的工具表** —— 默认从会话开始就注册全部十四个深度工具，保护长会话的 KV/前缀缓存。
- **按需代理** —— 只有配置过的视觉供应商域名走本地代理；DeepSeek 保持直连。

## 文档导航

- **[Getting Started](Getting-Started) / [快速开始](Getting-Started.zh)** — 安装、快速上手、环境要求、升级、卸载、Oh-DSH Desktop
- **[Routing](Routing) / [路由机制](Routing.zh)** — 「+ 自动识图」模型组、手动包装范围、隐身模式、旧版整轮路由
- **[Settings Reference](Settings-Reference) / [配置参考](Settings-Reference.zh)** — Web 设置卡与完整配置项参考
- **[Vision Providers](Vision-Providers) / [视觉供应商](Vision-Providers.zh)** — 免费 Key 渠道、降级链、HTTP 供应商兼容性、本地 Ollama / LM Studio
- **[Architecture](Architecture) / [架构](Architecture.zh)** — `1+x` 结构化预识别、工具集、前缀缓存原理、像素闭环、安全说明
- **[Troubleshooting](Troubleshooting) / [故障排查](Troubleshooting.zh)** — 常见冲突、启动失败、`doctor` / `repair` 命令行
- **[Community & Comparison](Community) / [社区与对比](Community.zh)** — 方案对比、社区项目、设计来源、致谢

## 当前稳定架构

当前 `main` 已包含 `vision_bootstrap`：先做一次 task-independent 的结构化视觉预识别，再由 agent 根据不确定性和任务自由调用一个或多个后续视觉工具。也就是 **`1+x`，不是固定 `1+1`**。

## 社区

- [Repository](https://github.com/ysr666/dsh-vision-router)
- [README（中文）](https://github.com/ysr666/dsh-vision-router/blob/main/README.zh.md) · [README (English)](https://github.com/ysr666/dsh-vision-router/blob/main/README.md)
- [Issues](https://github.com/ysr666/dsh-vision-router/issues) · [Releases](https://github.com/ysr666/dsh-vision-router/releases)
- QQ 交流群：`1105463028`

## License

[MIT](https://github.com/ysr666/dsh-vision-router/blob/main/LICENSE)
