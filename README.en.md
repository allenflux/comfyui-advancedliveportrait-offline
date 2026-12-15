# AdvancedLivePortrait

[简体中文](README.md) · English

## About

Edit head pose, gaze and expression in portraits. Save the expression data and reuse it across shots.

**Features**

- Control head pitch, yaw and roll independently
- Adjust gaze, blinking, eyebrow position and smiles
- Save and reuse expression data

<a name="catalog"></a>

[Browse all 6 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Adjust head pose and save an expression</summary>

1. Load a frontal portrait.
2. Adjust the head angle.
3. Refine the smile and gaze.
4. Export the expression data.

Nodes · [Expression Editor (PHM)](docs-en/ports-01.md#node-3) · [Save Exp Data (PHM)](docs-en/ports-01.md#node-6)

![Adjust head pose and save an expression (Chinese diagram)](docs-cn/art/workflow.svg)

![Expression Editor (PHM) wiring diagram](docs-cn/art/node-003.svg)

</details>

<details>
<summary>Combine facial expressions</summary>

Two expression sets combine through `add_exp` with weights of `4` and `-4` for code `202`.

Example node · [ExpData](docs-en/ports-01.md#node-2)

![Combine facial expressions](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Edit expressions on a video-driven portrait</summary>

![Edit expressions on a video-driven portrait](sample/workflow_basic_screenshot.png)

</details>

<details>
<summary>Schedule expression changes by frame</summary>

![Schedule expression changes by frame](sample/workflow_advanced_screenshot.png)

</details>

## ComfyUI workflow

[Combine facial expressions · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/140-expression-compose.json)

The preview should contain `ExpressionSet`.

[Edit expressions on a video-driven portrait · JSON](sample/workflows/Bacis_Liveportrait_with_expression_editing.json) · [Schedule expression changes by frame · JSON](sample/workflows/Advanced_Inserting_expressions_into_vid.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-advancedliveportrait-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Expression Editor (PHM)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
