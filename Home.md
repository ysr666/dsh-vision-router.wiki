# dsh-vision-router Wiki

> 给 DeepSeek Harness 文本模型补上真正可迭代的视觉能力：**DeepSeek 负责推理，视觉后端负责看图。**

README 负责项目首页和快速介绍；Wiki 负责完整使用手册。

## 30 秒开始

```sh
npx @deepseek-ai/dsh plugin --profile web add dsh-vision-router
```

安装后回到聊天页，在右下角选择带 **`+ Auto Vision`** 的模型组，然后直接粘贴或上传图片。

> **记住：**聊天模型选择器选的是 brain；Settings 中的 Vision backend 选的是 eyes。两者相互独立。

## 文档导航

- **[Getting Started](Getting-Started)** — 安装、升级、卸载、Oh-DSH Desktop
- **[Settings Reference](Settings-Reference)** — 设置页与完整配置
- **[Vision Providers](Vision-Providers)** — 免费链、用户 VLM、本地与 fallback
- **[Troubleshooting](Troubleshooting)** — 常见安装、冲突与运行问题
- **[Architecture](Architecture)** — tools-first、`1+x`、工具层与 brain/eyes 分离

## 当前稳定架构

当前 `main` 已包含 `vision_bootstrap`：先做一次 task-independent 的结构化视觉预识别，再由 agent 根据不确定性和任务自由调用一个或多个后续视觉工具。也就是 **`1+x`，不是固定 `1+1`**。

实验性的 v2 capability-aware / scene routing 分支不会在稳定 Wiki 中提前承诺。

- [Repository](https://github.com/ysr666/dsh-vision-router)
- [中文 README](https://github.com/ysr666/dsh-vision-router/blob/main/README.zh.md)
- [Issues](https://github.com/ysr666/dsh-vision-router/issues)
- QQ 交流群：`1105463028`
