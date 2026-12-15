# Image Filters

[简体中文](README.md) · English

## About

Filter images, masks and latents. Clean up transparent edges, match foreground and background colors and add film grain.

**Features**

- Clean transparent edges and refine foreground mattes
- Match reference colors with adjustable blur and blend strength
- Add film grain and normalize latents

<a name="catalog"></a>

[Browse all 61 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Clean alpha edges and match foreground colors</summary>

1. Connect foreground and background images.
2. Clean up transparent edges.
3. Match colors between images.
4. Check the composite for color shifts.

Nodes · [Alpha Clean (DEPRECATED, use MaskClean)](docs-en/ports-01.md#node-6) · [Color Match Image](docs-en/ports-02.md#node-15)

![Clean alpha edges and match foreground colors (Chinese diagram)](docs-cn/art/workflow.svg)

![Alpha Clean (DEPRECATED, use MaskClean) wiring diagram](docs-cn/art/node-006.svg)

</details>

<details>
<summary>Solid RGB swatch</summary>

A single solid image uses red, green and blue values of `0.1`, `0.3` and `0.7`.

Example node · [Image Constant Color (RGB)](docs-en/ports-03.md#node-26)

![Solid RGB swatch](docs-cn/art/node-026.svg)

</details>

## ComfyUI workflow

[Solid RGB swatch · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/043-constant-rgb.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-image-filters-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Color Match Image`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
