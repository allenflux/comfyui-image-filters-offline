# Image Filters · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [ConditioningSubtract](#node-1) | `ConditioningSubtract` | 3 / 0 | `CONDITIONING` |
| [Inpaint Condition Apply](#node-2) | `InpaintConditionApply` | 4 / 1 | `CONDITIONING` · `LATENT` |
| [Inpaint Condition Encode](#node-3) | `InpaintConditionEncode` | 3 / 0 | `INPAINT_CONDITION` |
| [IP2P Conditioning Advanced](#node-4) | `InstructPixToPixConditioningAdvanced` | 6 / 0 | `CONDITIONING` · `LATENT` |
| [AdaIN (Image)](#node-5) | `AdainImage` | 3 / 0 | `IMAGE` |
| [Alpha Clean (DEPRECATED, use MaskClean)](#node-6) | `AlphaClean` | 5 / 0 | `IMAGE` |
| [Alpha Matte (DEPRECATED, use ImageMatting)](#node-7) | `AlphaMatte` | 7 / 0 | `IMAGE` |
| [Batch Align (RAFT)](#node-8) | `BatchAlign` | 4 / 0 | `IMAGE` |
| [Batch Average Image](#node-9) | `BatchAverageImage` | 2 / 0 | `IMAGE` |
| [Batch Normalize (Image)](#node-10) | `BatchNormalizeImage` | 2 / 0 | `IMAGE` |

<a name="node-1"></a>

### ConditioningSubtract

Workflow ID `ConditioningSubtract` · Menu `Image-Filters/conditioning`

![ConditioningSubtract · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cond_orig` | `CONDITIONING` | Conditioning |
| Required | `cond_subtract` | `CONDITIONING` | Conditioning |
| Required | `subtract_strength` | `FLOAT` | Float |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-2"></a>

### Inpaint Condition Apply

Workflow ID `InpaintConditionApply` · Menu `Image-Filters/conditioning`

![Inpaint Condition Apply · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `inpaint_condition` | `INPAINT_CONDITION` | — |
| Required | `noise_mask` | `BOOLEAN` | Boolean |
| Optional | `latents_optional` | `LATENT` | Latent samples |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-3"></a>

### Inpaint Condition Encode

Workflow ID `InpaintConditionEncode` · Menu `Image-Filters/conditioning`

![Inpaint Condition Encode · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `pixels` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Output 1 | `inpaint_condition` | `INPAINT_CONDITION` | — |

<a name="node-4"></a>

### IP2P Conditioning Advanced

Workflow ID `InstructPixToPixConditioningAdvanced` · Menu `Image-Filters/conditioning`

![IP2P Conditioning Advanced · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `new` | `LATENT` | Latent samples |
| Required | `new_scale` | `FLOAT` | 0.01 to 100.0 |
| Required | `original` | `LATENT` | Latent samples |
| Required | `original_scale` | `FLOAT` | 0.01 to 100.0 |
| Output 1 | `cond1` | `CONDITIONING` | Conditioning |
| Output 2 | `cond2` | `CONDITIONING` | Conditioning |
| Output 3 | `negative` | `CONDITIONING` | Conditioning |
| Output 4 | `latent` | `LATENT` | Latent samples |

<a name="node-5"></a>

### AdaIN (Image)

Workflow ID `AdainImage` · Menu `Image-Filters/image`

![AdaIN (Image) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `reference` | `IMAGE` | Image batch |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-6"></a>

### Alpha Clean (DEPRECATED, use MaskClean)

Workflow ID `AlphaClean` · Menu `Image-Filters/image`

![Alpha Clean (DEPRECATED, use MaskClean) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `radius` | `INT` | 1 to 64 |
| Required | `fill_holes` | `INT` | 0 to 16 |
| Required | `white_threshold` | `FLOAT` | 0.01 to 1.0 |
| Required | `extra_clip` | `FLOAT` | 0.01 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-7"></a>

### Alpha Matte (DEPRECATED, use ImageMatting)

Workflow ID `AlphaMatte` · Menu `Image-Filters/image`

![Alpha Matte (DEPRECATED, use ImageMatting) · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `alpha_trimap` | `IMAGE` | Image batch |
| Required | `preblur` | `INT` | 0 to 256 |
| Required | `blackpoint` | `FLOAT` | 0.0 to 0.99 |
| Required | `whitepoint` | `FLOAT` | 0.01 to 1.0 |
| Required | `max_iterations` | `INT` | 100 to 10000 |
| Required | `estimate_fg` | `COMBO` | Dropdown |
| Output 1 | `alpha` | `IMAGE` | Image batch |
| Output 2 | `fg` | `IMAGE` | Image batch |
| Output 3 | `bg` | `IMAGE` | Image batch |

<a name="node-8"></a>

### Batch Align (RAFT)

Workflow ID `BatchAlign` · Menu `Image-Filters/image`

![Batch Align (RAFT) · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `ref_frame` | `INT` | Integer |
| Required | `direction` | `COMBO` | `forward` / `backward` |
| Required | `blur` | `INT` | Integer |
| Output 1 | `aligned` | `IMAGE` | Image batch |
| Output 2 | `flow` | `IMAGE` | Image batch |

<a name="node-9"></a>

### Batch Average Image

Workflow ID `BatchAverageImage` · Menu `Image-Filters/image`

![Batch Average Image · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `operation` | `COMBO` | `mean` / `median` |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-10"></a>

### Batch Normalize (Image)

Workflow ID `BatchNormalizeImage` · Menu `Image-Filters/image`

![Batch Normalize (Image) · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
