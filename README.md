# Image Filters

简体中文 · [English](README.en.md)

## 简介

对图像、蒙版和潜变量执行滤波、归一化与颜色匹配。

**主要功能**

- 清理透明边缘并细化前景蒙版
- 按参考图匹配颜色，可调模糊方式与强度
- 提供胶片颗粒与潜变量归一化工具

<a name="catalog"></a>

[查看全部 61 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>清理透明边缘并匹配前后景色调</summary>

合成前先清理前景的透明边缘，再用背景图作为参考匹配色调。检查交界处的色差后，可按需要添加胶片颗粒，让两部分的质感更接近。

相关节点　[Alpha Clean (DEPRECATED, use MaskClean)](docs-cn/ports-01.md#node-6) · [Color Match Image](docs-cn/ports-02.md#node-15)

![清理透明边缘并匹配前后景色调](docs-cn/art/workflow.svg)

![Alpha Clean (DEPRECATED, use MaskClean) 接线图](docs-cn/art/node-006.svg)

</details>

<details>
<summary>生成 RGB 色块</summary>

将红、绿、蓝通道分别设为 `0.1`、`0.3` 和 `0.7`，生成单张纯色图。

示例节点　[Image Constant Color (RGB)](docs-cn/ports-03.md#node-26)

![生成 RGB 色块](docs-cn/art/node-026.svg)

</details>

## ComfyUI 工作流

[生成 RGB 色块 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/043-constant-rgb.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-image-filters-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Color Match Image`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-image-filters-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Image-Filters](https://github.com/spacepxl/ComfyUI-Image-Filters) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`42` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
