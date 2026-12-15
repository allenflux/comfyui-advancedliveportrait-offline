# AdvancedLivePortrait · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Advanced Live Portrait (PHM)](#node-1) | `AdvancedLivePortrait` | 7 / 3 | `IMAGE` |
| [ExpData](#node-2) | `ExpData` | 10 / 1 | `EXP_DATA` |
| [Expression Editor (PHM)](#node-3) | `ExpressionEditor` | 16 / 4 | `IMAGE` · `EDITOR_LINK` · `EXP_DATA` |
| [Load Exp Data (PHM)](#node-4) | `LoadExpData` | 2 / 0 | `EXP_DATA` |
| [PrintExpData:](#node-5) | `PrintExpData:` | 1 / 1 | `EXP_DATA` |
| [Save Exp Data (PHM)](#node-6) | `SaveExpData` | 1 / 1 | `STRING` |

<a name="node-1"></a>

### Advanced Live Portrait (PHM)

Workflow ID `AdvancedLivePortrait` · Menu `AdvancedLivePortrait`

![Advanced Live Portrait (PHM) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `retargeting_eyes` | `FLOAT` | 0 to 1 |
| Required | `retargeting_mouth` | `FLOAT` | 0 to 1 |
| Required | `crop_factor` | `FLOAT` | 1.5 to 2.5 |
| Required | `turn_on` | `BOOLEAN` | Boolean |
| Required | `tracking_src_vid` | `BOOLEAN` | Boolean |
| Required | `animate_without_vid` | `BOOLEAN` | Boolean |
| Required | `command` | `STRING` | Text |
| Optional | `src_images` | `IMAGE` | Image batch |
| Optional | `motion_link` | `EDITOR_LINK` | — |
| Optional | `driving_images` | `IMAGE` | Image batch |
| Output 1 | `images` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-2"></a>

### ExpData

Workflow ID `ExpData` · Menu `AdvancedLivePortrait`

![ExpData · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `code1` | `INT` | Integer |
| Required | `value1` | `FLOAT` | -100 to 100 |
| Required | `code2` | `INT` | Integer |
| Required | `value2` | `FLOAT` | -100 to 100 |
| Required | `code3` | `INT` | Integer |
| Required | `value3` | `FLOAT` | -100 to 100 |
| Required | `code4` | `INT` | Integer |
| Required | `value4` | `FLOAT` | -100 to 100 |
| Required | `code5` | `INT` | Integer |
| Required | `value5` | `FLOAT` | -100 to 100 |
| Optional | `add_exp` | `EXP_DATA` | — |
| Output 1 | `exp` | `EXP_DATA` | — |

<a name="node-3"></a>

### Expression Editor (PHM)

Workflow ID `ExpressionEditor` · Menu `AdvancedLivePortrait`

![Expression Editor (PHM) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `rotate_pitch` | `FLOAT` | -20 to 20 |
| Required | `rotate_yaw` | `FLOAT` | -20 to 20 |
| Required | `rotate_roll` | `FLOAT` | -20 to 20 |
| Required | `blink` | `FLOAT` | -20 to 5 |
| Required | `eyebrow` | `FLOAT` | -10 to 15 |
| Required | `wink` | `FLOAT` | 0 to 25 |
| Required | `pupil_x` | `FLOAT` | -15 to 15 |
| Required | `pupil_y` | `FLOAT` | -15 to 15 |
| Required | `aaa` | `FLOAT` | -30 to 120 |
| Required | `eee` | `FLOAT` | -20 to 15 |
| Required | `woo` | `FLOAT` | -20 to 15 |
| Required | `smile` | `FLOAT` | -0.3 to 1.3 |
| Required | `src_ratio` | `FLOAT` | 0 to 1 |
| Required | `sample_ratio` | `FLOAT` | -0.2 to 1.2 |
| Required | `sample_parts` | `COMBO` | Dropdown |
| Required | `crop_factor` | `FLOAT` | 1.5 to 2.5 |
| Optional | `src_image` | `IMAGE` | Image batch |
| Optional | `motion_link` | `EDITOR_LINK` | — |
| Optional | `sample_image` | `IMAGE` | Image batch |
| Optional | `add_exp` | `EXP_DATA` | — |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `motion_link` | `EDITOR_LINK` | — |
| Output 3 | `save_exp` | `EXP_DATA` | — |

This node can serve as a workflow output.

<a name="node-4"></a>

### Load Exp Data (PHM)

Workflow ID `LoadExpData` · Menu `AdvancedLivePortrait`

![Load Exp Data (PHM) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `file_name` | `COMBO` | Dropdown |
| Required | `ratio` | `FLOAT` | 0 to 1 |
| Output 1 | `exp` | `EXP_DATA` | — |

<a name="node-5"></a>

### PrintExpData:

Workflow ID `PrintExpData:` · Menu `AdvancedLivePortrait`

![PrintExpData: · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `cut_noise` | `FLOAT` | 0 to 100 |
| Optional | `exp` | `EXP_DATA` | — |
| Output 1 | `exp` | `EXP_DATA` | — |

This node can serve as a workflow output.

<a name="node-6"></a>

### Save Exp Data (PHM)

Workflow ID `SaveExpData` · Menu `AdvancedLivePortrait`

![Save Exp Data (PHM) · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `file_name` | `STRING` | Text |
| Optional | `save_exp` | `EXP_DATA` | — |
| Output 1 | `file_name` | `STRING` | Text |

This node can serve as a workflow output.

[Node index](nodes.md)
