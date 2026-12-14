<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Image Filters · 清理透明边缘并匹配前后景色调"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/043-constant-rgb.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

对图像、蒙版和潜变量执行滤波、归一化与颜色匹配。合成前可以先清理透明边缘，再匹配前景与背景的色调，最后添加胶片颗粒。

## 使用示例

![接入前景与背景图 → 清理透明边缘 → 匹配两张图的颜色 → 检查合成后的色差](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**61** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-image-filters-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **ConditioningSubtract**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ConditioningSubtract](docs-cn/ports-01.md#node-1) | `ConditioningSubtract` | 3 / 0 | `CONDITIONING` |
| [Inpaint Condition Apply](docs-cn/ports-01.md#node-2) | `InpaintConditionApply` | 4 / 1 | `CONDITIONING` · `LATENT` |
| [Inpaint Condition Encode](docs-cn/ports-01.md#node-3) | `InpaintConditionEncode` | 3 / 0 | `INPAINT_CONDITION` |
| [IP2P Conditioning Advanced](docs-cn/ports-01.md#node-4) | `InstructPixToPixConditioningAdvanced` | 6 / 0 | `CONDITIONING` · `LATENT` |
| [AdaIN (Image)](docs-cn/ports-01.md#node-5) | `AdainImage` | 3 / 0 | `IMAGE` |
| [Alpha Clean (DEPRECATED, use MaskClean)](docs-cn/ports-01.md#node-6) | `AlphaClean` | 5 / 0 | `IMAGE` |
| [Alpha Matte (DEPRECATED, use ImageMatting)](docs-cn/ports-01.md#node-7) | `AlphaMatte` | 7 / 0 | `IMAGE` |
| [Batch Align (RAFT)](docs-cn/ports-01.md#node-8) | `BatchAlign` | 4 / 0 | `IMAGE` |
| [Batch Average Image](docs-cn/ports-01.md#node-9) | `BatchAverageImage` | 2 / 0 | `IMAGE` |
| [Batch Normalize (Image)](docs-cn/ports-01.md#node-10) | `BatchNormalizeImage` | 2 / 0 | `IMAGE` |
| [Better Film Grain](docs-cn/ports-02.md#node-11) | `BetterFilmGrain` | 6 / 0 | `IMAGE` |
| [Bilateral Filter Image](docs-cn/ports-02.md#node-12) | `BilateralFilterImage` | 4 / 0 | `IMAGE` |
| [Blur Image (Fast)](docs-cn/ports-02.md#node-13) | `BlurImageFast` | 3 / 0 | `IMAGE` |
| [Clamp Image](docs-cn/ports-02.md#node-14) | `ClampImage` | 3 / 0 | `IMAGE` |
| [Color Match Image](docs-cn/ports-02.md#node-15) | `ColorMatchImage` | 5 / 0 | `IMAGE` |
| [Convert Normals](docs-cn/ports-02.md#node-16) | `ConvertNormals` | 6 / 1 | `IMAGE` |
| [Depth To Normals](docs-cn/ports-02.md#node-17) | `DepthToNormals` | 3 / 0 | `IMAGE` |
| [Difference Checker](docs-cn/ports-02.md#node-18) | `DifferenceChecker` | 4 / 0 | `IMAGE` |
| [Enhance Detail](docs-cn/ports-02.md#node-19) | `EnhanceDetail` | 5 / 0 | `IMAGE` |
| [Exposure Adjust](docs-cn/ports-02.md#node-20) | `ExposureAdjust` | 6 / 0 | `IMAGE` |
| [Frequency Combine](docs-cn/ports-03.md#node-21) | `FrequencyCombine` | 4 / 0 | `IMAGE` |
| [Frequency Separate](docs-cn/ports-03.md#node-22) | `FrequencySeparate` | 4 / 0 | `IMAGE` |
| [Game Of Life](docs-cn/ports-03.md#node-23) | `GameOfLife` | 6 / 1 | `IMAGE` · `MASK` |
| [Guided Filter Image](docs-cn/ports-03.md#node-24) | `GuidedFilterImage` | 4 / 0 | `IMAGE` |
| [Image Constant Color (HSV)](docs-cn/ports-03.md#node-25) | `ImageConstantHSV` | 6 / 0 | `IMAGE` |
| [Image Constant Color (RGB)](docs-cn/ports-03.md#node-26) | `ImageConstant` | 6 / 0 | `IMAGE` |
| [Image Matting](docs-cn/ports-03.md#node-27) | `ImageMatting` | 7 / 0 | `MASK` · `IMAGE` |
| [Keyer](docs-cn/ports-03.md#node-28) | `Keyer` | 6 / 0 | `IMAGE` · `MASK` |
| [Median Filter Image](docs-cn/ports-03.md#node-29) | `MedianFilterImage` | 2 / 0 | `IMAGE` |
| [Normal Map (Simple)](docs-cn/ports-03.md#node-30) | `NormalMapSimple` | 2 / 0 | `IMAGE` |
| [Poisson Noise Image](docs-cn/ports-04.md#node-31) | `PoissonNoise` | 7 / 0 | `IMAGE` |
| [Relight (Simple)](docs-cn/ports-04.md#node-32) | `RelightSimple` | 6 / 0 | `IMAGE` |
| [Remap Range](docs-cn/ports-04.md#node-33) | `RemapRange` | 3 / 0 | `IMAGE` |
| [Restore Detail](docs-cn/ports-04.md#node-34) | `RestoreDetail` | 6 / 0 | `IMAGE` |
| [Shuffle Channels](docs-cn/ports-04.md#node-35) | `ShuffleChannels` | 5 / 0 | `IMAGE` |
| [Tonemap](docs-cn/ports-04.md#node-36) | `Tonemap` | 4 / 0 | `IMAGE` |
| [UnTonemap](docs-cn/ports-04.md#node-37) | `UnTonemap` | 4 / 0 | `IMAGE` |
| [Extract N Frames](docs-cn/ports-04.md#node-38) | `ExtractNFrames` | 1 / 2 | `LIST` · `IMAGE` · `MASK` |
| [Merge Frames By Index](docs-cn/ports-04.md#node-39) | `MergeFramesByIndex` | 3 / 2 | `IMAGE` · `MASK` |
| [Batch Average Un-Jittered](docs-cn/ports-04.md#node-40) | `BatchAverageUnJittered` | 2 / 0 | `IMAGE` |
| [Jitter Image](docs-cn/ports-05.md#node-41) | `JitterImage` | 2 / 0 | `IMAGE` |
| [Un-Jitter Image](docs-cn/ports-05.md#node-42) | `UnJitterImage` | 3 / 0 | `IMAGE` |
| [AdaIN (Latent)](docs-cn/ports-05.md#node-43) | `AdainLatent` | 3 / 0 | `LATENT` |
| [AdaIN Filter (Latent)](docs-cn/ports-05.md#node-44) | `AdainFilterLatent` | 4 / 0 | `LATENT` |
| [Batch Normalize (Latent)](docs-cn/ports-05.md#node-45) | `BatchNormalizeLatent` | 2 / 0 | `LATENT` |
| [Clamp Outliers](docs-cn/ports-05.md#node-46) | `ClampOutliers` | 2 / 0 | `LATENT` |
| [LatentNormalizeShuffle](docs-cn/ports-05.md#node-47) | `LatentNormalizeShuffle` | 4 / 0 | `LATENT` |
| [Offset Latent Image](docs-cn/ports-05.md#node-48) | `OffsetLatentImage` | 7 / 0 | `LATENT` |
| [RandnLikeLatent](docs-cn/ports-05.md#node-49) | `RandnLikeLatent` | 2 / 0 | `LATENT` |
| [Sharpen Filter (Latent)](docs-cn/ports-05.md#node-50) | `SharpenFilterLatent` | 3 / 0 | `LATENT` |
| [Upscale Hunyuan3Dv2 Latent By](docs-cn/ports-06.md#node-51) | `Hunyuan3Dv2LatentUpscaleBy` | 2 / 0 | `LATENT` |
| [Blur Mask (Fast)](docs-cn/ports-06.md#node-52) | `BlurMaskFast` | 3 / 0 | `MASK` |
| [Dilate/Erode Mask](docs-cn/ports-06.md#node-53) | `DilateErodeMask` | 3 / 0 | `MASK` |
| [Mask (Alpha) Clean](docs-cn/ports-06.md#node-54) | `MaskClean` | 5 / 0 | `MASK` |
| [Pack Video Mask](docs-cn/ports-06.md#node-55) | `PackVideoMask` | 4 / 0 | `MASK` |
| [CustomNoise](docs-cn/ports-06.md#node-56) | `CustomNoise` | 1 / 0 | `NOISE` |
| [Latent Stats](docs-cn/ports-06.md#node-57) | `LatentStats` | 1 / 0 | `STRING` · `FLOAT` |
| [Model Test](docs-cn/ports-06.md#node-58) | `ModelTest` | 2 / 0 | 执行终点 |
| [Print Sigmas](docs-cn/ports-06.md#node-59) | `PrintSigmas` | 1 / 0 | `SIGMAS` |
| [Show Sigmas](docs-cn/ports-06.md#node-60) | `ShowSigmas` | 1 / 0 | `SIGMAS` |
| [Visualize Latents](docs-cn/ports-07.md#node-61) | `VisualizeLatents` | 1 / 0 | `IMAGE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
