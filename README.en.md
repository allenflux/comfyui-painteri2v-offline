# PainterI2V

[简体中文](README.md) · English

## About

Prepare conditioning and latents for image-to-video sampling. Set the canvas size, frame count, batch size, and motion amplitude in one node.

**Features**

- Condition on an optional start image and CLIP vision features
- Set motion strength with `motion_amplitude`
- Receive positive and negative conditioning alongside the video latent

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Set the starting frame and motion amplitude</summary>

Nodes · [PainterI2V](#node-1)

![Set the starting frame and motion amplitude (Chinese diagram)](docs-cn/art/workflow.svg)

![PainterI2V wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [PainterI2V](#node-1).

1. Connect the first frame and conditioning.
2. Set dimensions and frame count.
3. Adjust the motion amplitude.
4. Output conditioning and latents.

[Generate an 81-frame clip from one image · JSON](workflows.json)

<a name="install"></a>

## Installation

The standalone 1.0.3 package remains in the Registry for installations without PainterNodes. The default image uses PainterNodes 1.4.11 to register `PainterI2V`. Existing workflows keep their `class_type` and connections. Do not install both packages together.

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-painteri2v-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `PainterI2V`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>PainterI2V</summary>

Workflow ID `PainterI2V` · Menu `conditioning/video_models`

![PainterI2V · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 16 to 4096 |
| Required | `height` | `INT` | 16 to 4096 |
| Required | `length` | `INT` | 1 to 4096 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `motion_amplitude` | `FLOAT` | 1.0 to 2.0 |
| Optional | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| Optional | `start_image` | `IMAGE` | Image batch |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
