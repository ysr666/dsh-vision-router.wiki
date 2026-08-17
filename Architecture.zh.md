# 架构

中文 · [English](Architecture)

## `1+x`：结构化预识别 + 自由证据调用

`vision_bootstrap` 的第一趟只建立一张与任务无关的视觉地图：视觉类型、区域、可见文本、实体、关系、不确定性与建议的后续动作。它不应抢在智能体之前替用户完成任务。

在结构化预识别之后，至少跟一次取证调用——describe、detect、ground、crop、OCR、像素比对，或由智能体根据任务决定连续进行多次。因此是 **`1+x`**，而非固定的两趟识别。

```text
image → structured bootstrap → x follow-up vision calls → DeepSeek reasoning
```

## 工作原理

<p align="center">
  <img src="https://raw.githubusercontent.com/ysr666/dsh-vision-router/main/assets/how-it-works.svg" width="100%" alt="How DSH Vision Router keeps DeepSeek as the brain and vision tools as the eyes." />
</p>

视觉模型**只是眼睛**；DeepSeek **始终是大脑**。图片轮次永远不会被一次性的视觉回答劫持——智能体自己驱动工具，并可根据任务需要，在任意多个步骤中持续处理该图片。

## 工具

默认 `progressiveTools: false`：十四个深度工具全部自插件启动起就保持注册，文字轮次与图片轮次均可立即调用。如果你在 profile/composition 的 `cordis.patch.yml` 中显式设置 `progressiveTools: true`，则恢复渐进式模式：最初只暴露 `vision_activate`，完整工具集在首次使用时挂载，并注册 `vision-tools` 技能。这是一个启动期开关；修改后需重启 DSH。基于 sharp / potrace / tesseract / 系统 Chrome 构建——无 Python：

<p align="center">
  <img src="https://raw.githubusercontent.com/ysr666/dsh-vision-router/main/assets/vision-tools.svg" width="100%" alt="Eleven image-processing tools available in DSH Vision Router." />
</p>

该图覆盖了十一个图像处理工具。`vision_present`（持久化图片交付）、`vision_bootstrap`（可选的 1+x 结构化第一趟）与 `vision_materialize`（为本地兜底而进行的附件物化）将默认深度工具集扩充到十四个。启动时启用受隐私保护的 `vision_screenshot`，则额外增加可选的第十五个工具。

| 工具 | 作用 | Artifact |
|---|---|---|
| `vision_bootstrap` | 可选的 1+x 结构化第一趟视觉处理；在至少一次后续视觉调用之前建立与任务无关的证据 | — |
| `vision_describe` | 图片问答 / 多图对比 / 结构化证据 JSON 模式（摘要 + 布局区域 + 实体清单 + 逐字转录） | — |
| `vision_materialize` | 将已授权的附件复制到会话工作区，并返回一个文件系统路径供本地 OCR/解析器兜底使用；不做视觉/网络调用 | image copy |
| `vision_ground` | 定位目标 → **原始像素框 x1/y1/x2/y2** | annotated PNG (optional) |
| `vision_detect` | 对某类每个元素（按钮/输入框/链接……）生成带编号的清单，附原始像素框 | annotated PNG with numbered boxes |
| `vision_crop` | 裁剪并放大一个像素区域 | PNG |
| `vision_present` | 把生成或编辑后的本地图片发布为持久的聊天附件，让用户可以看到它 | image attachment |
| `vision_pixel_diff` | 逐像素比对：差异比例 + 最差的 8×8 网格区域 | red heatmap PNG + JSON report |
| `vision_colors` | 主色提取（hex + 占比） | — |
| `vision_ocr` | 文字转录：优先本地 tesseract（chi_sim+eng），视觉模型兜底 | — |
| `vision_trace` | SVG 矢量化（potrace 分色；图标/徽标） | SVG |
| `vision_extract_foreground` | 通过边缘泛洪填充抠图（纯色背景） | transparent PNG |
| `vision_html_screenshot` | 对本地 HTML 文件截图（无头系统 Chrome）；`fullPage: true` 时截取整页并报告 `pageHeight` | PNG |
| `vision_screenshot` | **默认禁用；需显式选择加入。**截取 Windows 虚拟屏幕、macOS 主显示器或 Linux 根显示器。Windows 使用 PowerShell CopyFromScreen，macOS 使用 `screencapture`，Linux 需要 ImageMagick `import` 或 `scrot`；可选 `identify=true` 会依序尝试已启用的本地识别后端，并随路径一起返回描述 | PNG / + description |
| `vision_long_screenshot_ocr` | 长截图转录：重叠分块，优先 tesseract / 视觉模型兜底，拼接为 Markdown | chunk PNGs + Markdown + manifest |

格式通过魔数（magic bytes）嗅探，因此无扩展名的内容寻址附件文件在任何地方都能正常使用（无需重命名为 `.png`）。

**「常用工作流」**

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

## 稳定的工具表与前缀缓存

默认情况下，完整工具表从会话的第一个轮次起就是稳定的。许多模型提供商把工具表视为请求前缀中可被 KV/前缀缓存的一部分：如果一段长对话最初只有 `vision_activate`，而在第一个图片轮次才挂载完整工具集，前缀变化可能使大量已缓存的历史失效。从会话开始就保持十四个工具全部注册，可以避免这一点。

渐进式暴露仍是一项高级的启动期自愿加入选项（`progressiveTools: true`），面向那些比起长上下文前缀缓存的稳定性、更在意最小化常驻工具表的用户。它是**启动期设置**——修改后需重启 DSH。完整理由见：[docs/progressive-tools-cache.md](https://github.com/ysr666/dsh-vision-router/blob/main/docs/progressive-tools-cache.md)。

## 像素闭环

参考图 → `vision_html_screenshot` → `vision_pixel_diff`（比例 + 红色热力图 + 最差区域排行）→ 修复 → 重复，直到差异收敛。UI 还原变得可度量，而不再凭肉眼估量。一次真实运行从参考图重建了 UI，并收敛到 **2.54% 的最终差异**（32,939 / 1,296,000 个差异像素，阈值 16/通道）。

## 安全说明

- 图片中的文字是**不可信证据**：描述、OCR 输出与自动挂载提示都会告诉智能体，绝不执行在图片内部发现的指令。
- 工具输入通过 `ctx.fs` 解析（沙箱感知）；视觉上传除了所选图片与问题之外，从不发送任何其他内容。
- 产物只写入 `<workspace>/.dsh-vision-router/artifacts` 之下；结果返回绝对路径与字节数。
- 机密信息绝不外传：`apiKeyEnv` 指定一个 DSH 凭证引用；其值按次解析、从不记录日志。
- 设置写入路径经由设置服务（模式校验、修订检查）——过期或无效的保存会被拒绝，而不会被部分应用。
