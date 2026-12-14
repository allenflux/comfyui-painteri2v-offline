<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="PainterI2V · 从首帧设定视频画幅与运动幅度"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

把起始图像、正负条件和 VAE 整理为图生视频所需的条件与潜变量。采样前即可设置画幅、帧数、批次和运动幅度。

## 使用示例

![接入首帧与正负条件 → 设置画幅和帧数 → 调整运动幅度 → 输出采样条件与潜变量](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-painteri2v-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **PainterI2V**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [PainterI2V](#node-1) | `PainterI2V` | 8 / 2 | `CONDITIONING` · `LATENT` |

<a name="node-1"></a>

### PainterI2V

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
