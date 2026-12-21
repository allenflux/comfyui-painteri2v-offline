# PainterI2V

简体中文 · [English](README.en.md)

## 简介

把起始图像、正负条件和 VAE 整理为图生视频所需的条件与潜变量。

**主要功能**

- 可选首帧和 CLIP 视觉编码结果作为参考
- 用 `motion_amplitude` 调整运动幅度
- 同时返回正向条件、负向条件和视频潜变量

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>设置首帧与运动幅度</summary>

相关节点　[PainterI2V](#node-1)

![设置首帧与运动幅度](docs-cn/art/workflow.svg)

![PainterI2V 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [PainterI2V](#node-1)。

从起始图像和正反向条件构建视频采样输入。先设定画幅和帧数，再用同一张首帧比较不同运动幅度下的画面变化。

[用首帧生成 81 帧视频 · JSON](workflows.json)

<a name="install"></a>

## 安装

独立包 1.0.3 保留在 Registry，供未安装 PainterNodes 的环境使用。默认镜像由 PainterNodes 1.4.11 注册 `PainterI2V`，旧工作流的 `class_type` 和接线无需修改。请勿同时安装两个包。

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-painteri2v-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `PainterI2V`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>PainterI2V</summary>

工作流标识 `PainterI2V`　·　菜单 `conditioning/video_models`

![PainterI2V · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 16 ～ 4096 |
| 必填 | `height` | `INT` | 16 ～ 4096 |
| 必填 | `length` | `INT` | 1 ～ 4096 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `motion_amplitude` | `FLOAT` | 1.0 ～ 2.0 |
| 可选 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 可选 | `start_image` | `IMAGE` | 图像批次 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-painteri2v-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-PainterI2V](https://github.com/princepainter/ComfyUI-PainterI2V.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`5` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
