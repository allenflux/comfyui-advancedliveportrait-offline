# AdvancedLivePortrait

编辑肖像的头部姿态与面部表情，并把调整结果保存为可复用的表情数据。制作系列镜头时，可载入同一份数据，再逐张微调。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/140-expression-compose.json)　·　[打包说明](PACKAGING.md)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入正面肖像"] --> B["调整头部转角"] --> C["微调笑容和眼神"] --> D["导出表情数据"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.3**　·　**6** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-advancedliveportrait-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Advanced Live Portrait (PHM)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Advanced Live Portrait (PHM)](docs-cn/ports-01.md#node-1) | `AdvancedLivePortrait` | 7 / 3 | `IMAGE` |
| [ExpData](docs-cn/ports-01.md#node-2) | `ExpData` | 10 / 1 | `EXP_DATA` |
| [Expression Editor (PHM)](docs-cn/ports-01.md#node-3) | `ExpressionEditor` | 16 / 4 | `IMAGE` · `EDITOR_LINK` · `EXP_DATA` |
| [Load Exp Data (PHM)](docs-cn/ports-01.md#node-4) | `LoadExpData` | 2 / 0 | `EXP_DATA` |
| [PrintExpData:](docs-cn/ports-01.md#node-5) | `PrintExpData:` | 1 / 1 | `EXP_DATA` |
| [Save Exp Data (PHM)](docs-cn/ports-01.md#node-6) | `SaveExpData` | 1 / 1 | `STRING` |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-advancedliveportrait-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-AdvancedLivePortrait](https://github.com/PowerHouseMan/ComfyUI-AdvancedLivePortrait) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`1` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
