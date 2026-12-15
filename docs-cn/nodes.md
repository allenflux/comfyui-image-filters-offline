# Image Filters · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [Image-Filters/conditioning](#group-1) (4)
- [Image-Filters/image](#group-2) (33)
- [Image-Filters/image/frames](#group-3) (2)
- [Image-Filters/image/jitter](#group-4) (3)
- [Image-Filters/latent](#group-5) (9)
- [Image-Filters/mask](#group-6) (4)
- [Image-Filters/sampling](#group-7) (1)
- [Image-Filters/utils](#group-8) (5)

</details>

<a name="group-1"></a>

### Image-Filters/conditioning

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ConditioningSubtract](ports-01.md#node-1) | `ConditioningSubtract` | 3 / 0 | `CONDITIONING` |
| [Inpaint Condition Apply](ports-01.md#node-2) | `InpaintConditionApply` | 4 / 1 | `CONDITIONING` · `LATENT` |
| [Inpaint Condition Encode](ports-01.md#node-3) | `InpaintConditionEncode` | 3 / 0 | `INPAINT_CONDITION` |
| [IP2P Conditioning Advanced](ports-01.md#node-4) | `InstructPixToPixConditioningAdvanced` | 6 / 0 | `CONDITIONING` · `LATENT` |

<a name="group-2"></a>

### Image-Filters/image

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [AdaIN (Image)](ports-01.md#node-5) | `AdainImage` | 3 / 0 | `IMAGE` |
| [Alpha Clean (DEPRECATED, use MaskClean)](ports-01.md#node-6) | `AlphaClean` | 5 / 0 | `IMAGE` |
| [Alpha Matte (DEPRECATED, use ImageMatting)](ports-01.md#node-7) | `AlphaMatte` | 7 / 0 | `IMAGE` |
| [Batch Align (RAFT)](ports-01.md#node-8) | `BatchAlign` | 4 / 0 | `IMAGE` |
| [Batch Average Image](ports-01.md#node-9) | `BatchAverageImage` | 2 / 0 | `IMAGE` |
| [Batch Normalize (Image)](ports-01.md#node-10) | `BatchNormalizeImage` | 2 / 0 | `IMAGE` |
| [Better Film Grain](ports-02.md#node-11) | `BetterFilmGrain` | 6 / 0 | `IMAGE` |
| [Bilateral Filter Image](ports-02.md#node-12) | `BilateralFilterImage` | 4 / 0 | `IMAGE` |
| [Blur Image (Fast)](ports-02.md#node-13) | `BlurImageFast` | 3 / 0 | `IMAGE` |
| [Clamp Image](ports-02.md#node-14) | `ClampImage` | 3 / 0 | `IMAGE` |
| [Color Match Image](ports-02.md#node-15) | `ColorMatchImage` | 5 / 0 | `IMAGE` |
| [Convert Normals](ports-02.md#node-16) | `ConvertNormals` | 6 / 1 | `IMAGE` |
| [Depth To Normals](ports-02.md#node-17) | `DepthToNormals` | 3 / 0 | `IMAGE` |
| [Difference Checker](ports-02.md#node-18) | `DifferenceChecker` | 4 / 0 | `IMAGE` |
| [Enhance Detail](ports-02.md#node-19) | `EnhanceDetail` | 5 / 0 | `IMAGE` |
| [Exposure Adjust](ports-02.md#node-20) | `ExposureAdjust` | 6 / 0 | `IMAGE` |
| [Frequency Combine](ports-03.md#node-21) | `FrequencyCombine` | 4 / 0 | `IMAGE` |
| [Frequency Separate](ports-03.md#node-22) | `FrequencySeparate` | 4 / 0 | `IMAGE` |
| [Game Of Life](ports-03.md#node-23) | `GameOfLife` | 6 / 1 | `IMAGE` · `MASK` |
| [Guided Filter Image](ports-03.md#node-24) | `GuidedFilterImage` | 4 / 0 | `IMAGE` |
| [Image Constant Color (HSV)](ports-03.md#node-25) | `ImageConstantHSV` | 6 / 0 | `IMAGE` |
| [Image Constant Color (RGB)](ports-03.md#node-26) | `ImageConstant` | 6 / 0 | `IMAGE` |
| [Image Matting](ports-03.md#node-27) | `ImageMatting` | 7 / 0 | `MASK` · `IMAGE` |
| [Keyer](ports-03.md#node-28) | `Keyer` | 6 / 0 | `IMAGE` · `MASK` |
| [Median Filter Image](ports-03.md#node-29) | `MedianFilterImage` | 2 / 0 | `IMAGE` |
| [Normal Map (Simple)](ports-03.md#node-30) | `NormalMapSimple` | 2 / 0 | `IMAGE` |
| [Poisson Noise Image](ports-04.md#node-31) | `PoissonNoise` | 7 / 0 | `IMAGE` |
| [Relight (Simple)](ports-04.md#node-32) | `RelightSimple` | 6 / 0 | `IMAGE` |
| [Remap Range](ports-04.md#node-33) | `RemapRange` | 3 / 0 | `IMAGE` |
| [Restore Detail](ports-04.md#node-34) | `RestoreDetail` | 6 / 0 | `IMAGE` |
| [Shuffle Channels](ports-04.md#node-35) | `ShuffleChannels` | 5 / 0 | `IMAGE` |
| [Tonemap](ports-04.md#node-36) | `Tonemap` | 4 / 0 | `IMAGE` |
| [UnTonemap](ports-04.md#node-37) | `UnTonemap` | 4 / 0 | `IMAGE` |

<a name="group-3"></a>

### Image-Filters/image/frames

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Extract N Frames](ports-04.md#node-38) | `ExtractNFrames` | 1 / 2 | `LIST` · `IMAGE` · `MASK` |
| [Merge Frames By Index](ports-04.md#node-39) | `MergeFramesByIndex` | 3 / 2 | `IMAGE` · `MASK` |

<a name="group-4"></a>

### Image-Filters/image/jitter

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Batch Average Un-Jittered](ports-04.md#node-40) | `BatchAverageUnJittered` | 2 / 0 | `IMAGE` |
| [Jitter Image](ports-05.md#node-41) | `JitterImage` | 2 / 0 | `IMAGE` |
| [Un-Jitter Image](ports-05.md#node-42) | `UnJitterImage` | 3 / 0 | `IMAGE` |

<a name="group-5"></a>

### Image-Filters/latent

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [AdaIN (Latent)](ports-05.md#node-43) | `AdainLatent` | 3 / 0 | `LATENT` |
| [AdaIN Filter (Latent)](ports-05.md#node-44) | `AdainFilterLatent` | 4 / 0 | `LATENT` |
| [Batch Normalize (Latent)](ports-05.md#node-45) | `BatchNormalizeLatent` | 2 / 0 | `LATENT` |
| [Clamp Outliers](ports-05.md#node-46) | `ClampOutliers` | 2 / 0 | `LATENT` |
| [LatentNormalizeShuffle](ports-05.md#node-47) | `LatentNormalizeShuffle` | 4 / 0 | `LATENT` |
| [Offset Latent Image](ports-05.md#node-48) | `OffsetLatentImage` | 7 / 0 | `LATENT` |
| [RandnLikeLatent](ports-05.md#node-49) | `RandnLikeLatent` | 2 / 0 | `LATENT` |
| [Sharpen Filter (Latent)](ports-05.md#node-50) | `SharpenFilterLatent` | 3 / 0 | `LATENT` |
| [Upscale Hunyuan3Dv2 Latent By](ports-06.md#node-51) | `Hunyuan3Dv2LatentUpscaleBy` | 2 / 0 | `LATENT` |

<a name="group-6"></a>

### Image-Filters/mask

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Blur Mask (Fast)](ports-06.md#node-52) | `BlurMaskFast` | 3 / 0 | `MASK` |
| [Dilate/Erode Mask](ports-06.md#node-53) | `DilateErodeMask` | 3 / 0 | `MASK` |
| [Mask (Alpha) Clean](ports-06.md#node-54) | `MaskClean` | 5 / 0 | `MASK` |
| [Pack Video Mask](ports-06.md#node-55) | `PackVideoMask` | 4 / 0 | `MASK` |

<a name="group-7"></a>

### Image-Filters/sampling

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [CustomNoise](ports-06.md#node-56) | `CustomNoise` | 1 / 0 | `NOISE` |

<a name="group-8"></a>

### Image-Filters/utils

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Latent Stats](ports-06.md#node-57) | `LatentStats` | 1 / 0 | `STRING` · `FLOAT` |
| [Model Test](ports-06.md#node-58) | `ModelTest` | 2 / 0 | 执行终点 |
| [Print Sigmas](ports-06.md#node-59) | `PrintSigmas` | 1 / 0 | `SIGMAS` |
| [Show Sigmas](ports-06.md#node-60) | `ShowSigmas` | 1 / 0 | `SIGMAS` |
| [Visualize Latents](ports-07.md#node-61) | `VisualizeLatents` | 1 / 0 | `IMAGE` |
