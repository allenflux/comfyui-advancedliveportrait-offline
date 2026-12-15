# AdvancedLivePortrait · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### AdvancedLivePortrait

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Advanced Live Portrait (PHM)](ports-01.md#node-1) | `AdvancedLivePortrait` | 7 / 3 | `IMAGE` |
| [ExpData](ports-01.md#node-2) | `ExpData` | 10 / 1 | `EXP_DATA` |
| [Expression Editor (PHM)](ports-01.md#node-3) | `ExpressionEditor` | 16 / 4 | `IMAGE` · `EDITOR_LINK` · `EXP_DATA` |
| [Load Exp Data (PHM)](ports-01.md#node-4) | `LoadExpData` | 2 / 0 | `EXP_DATA` |
| [PrintExpData:](ports-01.md#node-5) | `PrintExpData:` | 1 / 1 | `EXP_DATA` |
| [Save Exp Data (PHM)](ports-01.md#node-6) | `SaveExpData` | 1 / 1 | `STRING` |
