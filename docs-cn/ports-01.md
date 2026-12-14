# ComfyUI-AdvancedLivePortrait · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Advanced Live Portrait (PHM)](#node-1) | `AdvancedLivePortrait` | 7 / 3 | `IMAGE` |
| [ExpData](#node-2) | `ExpData` | 10 / 1 | `EXP_DATA` |
| [Expression Editor (PHM)](#node-3) | `ExpressionEditor` | 16 / 4 | `IMAGE` · `EDITOR_LINK` · `EXP_DATA` |
| [Load Exp Data (PHM)](#node-4) | `LoadExpData` | 2 / 0 | `EXP_DATA` |
| [PrintExpData:](#node-5) | `PrintExpData:` | 1 / 1 | `EXP_DATA` |
| [Save Exp Data (PHM)](#node-6) | `SaveExpData` | 1 / 1 | `STRING` |

<a name="node-1"></a>

### Advanced Live Portrait (PHM)

工作流标识 `AdvancedLivePortrait`　·　菜单 `AdvancedLivePortrait`

```mermaid
flowchart LR
    N["Advanced Live Portrait (PHM)"]
    A["retargeting_eyes · FLOAT<br/>retargeting_mouth · FLOAT<br/>crop_factor · FLOAT<br/>turn_on · BOOLEAN<br/>另有 3 项"] -->|必填| N
    B["src_images · IMAGE<br/>motion_link · EDITOR_LINK<br/>driving_images · IMAGE"] -->|可选| N
    N -->|输出| Z["images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `retargeting_eyes` | `FLOAT` | 0 ～ 1 |
| 必填 | `retargeting_mouth` | `FLOAT` | 0 ～ 1 |
| 必填 | `crop_factor` | `FLOAT` | 1.5 ～ 2.5 |
| 必填 | `turn_on` | `BOOLEAN` | 布尔值 |
| 必填 | `tracking_src_vid` | `BOOLEAN` | 布尔值 |
| 必填 | `animate_without_vid` | `BOOLEAN` | 布尔值 |
| 必填 | `command` | `STRING` | 文本 |
| 可选 | `src_images` | `IMAGE` | 图像批次 |
| 可选 | `motion_link` | `EDITOR_LINK` | — |
| 可选 | `driving_images` | `IMAGE` | 图像批次 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-2"></a>

### ExpData

工作流标识 `ExpData`　·　菜单 `AdvancedLivePortrait`

```mermaid
flowchart LR
    N["ExpData"]
    A["code1 · INT<br/>value1 · FLOAT<br/>code2 · INT<br/>value2 · FLOAT<br/>另有 6 项"] -->|必填| N
    B["add_exp · EXP_DATA"] -->|可选| N
    N -->|输出| Z["exp · EXP_DATA"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `code1` | `INT` | 整数 |
| 必填 | `value1` | `FLOAT` | -100 ～ 100 |
| 必填 | `code2` | `INT` | 整数 |
| 必填 | `value2` | `FLOAT` | -100 ～ 100 |
| 必填 | `code3` | `INT` | 整数 |
| 必填 | `value3` | `FLOAT` | -100 ～ 100 |
| 必填 | `code4` | `INT` | 整数 |
| 必填 | `value4` | `FLOAT` | -100 ～ 100 |
| 必填 | `code5` | `INT` | 整数 |
| 必填 | `value5` | `FLOAT` | -100 ～ 100 |
| 可选 | `add_exp` | `EXP_DATA` | — |
| 输出 1 | `exp` | `EXP_DATA` | — |

<a name="node-3"></a>

### Expression Editor (PHM)

工作流标识 `ExpressionEditor`　·　菜单 `AdvancedLivePortrait`

```mermaid
flowchart LR
    N["Expression Editor (PHM)"]
    A["rotate_pitch · FLOAT<br/>rotate_yaw · FLOAT<br/>rotate_roll · FLOAT<br/>blink · FLOAT<br/>另有 12 项"] -->|必填| N
    B["src_image · IMAGE<br/>motion_link · EDITOR_LINK<br/>sample_image · IMAGE<br/>add_exp · EXP_DATA"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>motion_link · EDITOR_LINK<br/>save_exp · EXP_DATA"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `rotate_pitch` | `FLOAT` | -20 ～ 20 |
| 必填 | `rotate_yaw` | `FLOAT` | -20 ～ 20 |
| 必填 | `rotate_roll` | `FLOAT` | -20 ～ 20 |
| 必填 | `blink` | `FLOAT` | -20 ～ 5 |
| 必填 | `eyebrow` | `FLOAT` | -10 ～ 15 |
| 必填 | `wink` | `FLOAT` | 0 ～ 25 |
| 必填 | `pupil_x` | `FLOAT` | -15 ～ 15 |
| 必填 | `pupil_y` | `FLOAT` | -15 ～ 15 |
| 必填 | `aaa` | `FLOAT` | -30 ～ 120 |
| 必填 | `eee` | `FLOAT` | -20 ～ 15 |
| 必填 | `woo` | `FLOAT` | -20 ～ 15 |
| 必填 | `smile` | `FLOAT` | -0.3 ～ 1.3 |
| 必填 | `src_ratio` | `FLOAT` | 0 ～ 1 |
| 必填 | `sample_ratio` | `FLOAT` | -0.2 ～ 1.2 |
| 必填 | `sample_parts` | `COMBO` | 下拉选项 |
| 必填 | `crop_factor` | `FLOAT` | 1.5 ～ 2.5 |
| 可选 | `src_image` | `IMAGE` | 图像批次 |
| 可选 | `motion_link` | `EDITOR_LINK` | — |
| 可选 | `sample_image` | `IMAGE` | 图像批次 |
| 可选 | `add_exp` | `EXP_DATA` | — |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `motion_link` | `EDITOR_LINK` | — |
| 输出 3 | `save_exp` | `EXP_DATA` | — |

可作为工作流执行终点。

<a name="node-4"></a>

### Load Exp Data (PHM)

工作流标识 `LoadExpData`　·　菜单 `AdvancedLivePortrait`

```mermaid
flowchart LR
    N["Load Exp Data (PHM)"]
    A["file_name · COMBO<br/>ratio · FLOAT"] -->|必填| N
    N -->|输出| Z["exp · EXP_DATA"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file_name` | `COMBO` | 下拉选项 |
| 必填 | `ratio` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `exp` | `EXP_DATA` | — |

<a name="node-5"></a>

### PrintExpData:

工作流标识 `PrintExpData:`　·　菜单 `AdvancedLivePortrait`

```mermaid
flowchart LR
    N["PrintExpData"]
    A["cut_noise · FLOAT"] -->|必填| N
    B["exp · EXP_DATA"] -->|可选| N
    N -->|输出| Z["exp · EXP_DATA"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `cut_noise` | `FLOAT` | 0 ～ 100 |
| 可选 | `exp` | `EXP_DATA` | — |
| 输出 1 | `exp` | `EXP_DATA` | — |

可作为工作流执行终点。

<a name="node-6"></a>

### Save Exp Data (PHM)

工作流标识 `SaveExpData`　·　菜单 `AdvancedLivePortrait`

```mermaid
flowchart LR
    N["Save Exp Data (PHM)"]
    A["file_name · STRING"] -->|必填| N
    B["save_exp · EXP_DATA"] -->|可选| N
    N -->|输出| Z["file_name · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file_name` | `STRING` | 文本 |
| 可选 | `save_exp` | `EXP_DATA` | — |
| 输出 1 | `file_name` | `STRING` | 文本 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)
