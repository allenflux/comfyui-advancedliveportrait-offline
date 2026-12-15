# AdvancedLivePortrait

简体中文 · [English](README.en.md)

## 简介

编辑肖像的头部姿态与面部表情，并把调整结果保存为可复用的表情数据。

**主要功能**

- 独立调节头部俯仰、偏转和侧倾
- 微调视线、眨眼、眉形与笑容
- 保存并重用表情数据

<a name="catalog"></a>

[查看全部 6 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>调整肖像姿态并保存表情</summary>

从一张正面肖像开始，先调整头部转角，再微调视线和笑容。将表情数据保存下来，制作后续镜头时可以直接载入并继续修改。

相关节点　[Expression Editor (PHM)](docs-cn/ports-01.md#node-3) · [Save Exp Data (PHM)](docs-cn/ports-01.md#node-6)

![调整肖像姿态并保存表情](docs-cn/art/workflow.svg)

![Expression Editor (PHM) 接线图](docs-cn/art/node-003.svg)

</details>

<details>
<summary>叠加两组表情参数</summary>

用 `add_exp` 叠加两组表情，其中编号 `202` 的权重分别为 `4` 和 `-4`。

示例节点　[ExpData](docs-cn/ports-01.md#node-2)

![叠加两组表情参数](docs-cn/art/node-002.svg)

</details>

<details>
<summary>用视频驱动人像并微调表情</summary>

![用视频驱动人像并微调表情](sample/workflow_basic_screenshot.png)

</details>

<details>
<summary>在指定帧切换表情</summary>

![在指定帧切换表情](sample/workflow_advanced_screenshot.png)

</details>

## ComfyUI 工作流

[叠加两组表情参数 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/140-expression-compose.json)

预览文本应包含 `ExpressionSet`。

[用视频驱动人像并微调表情 · JSON](sample/workflows/Bacis_Liveportrait_with_expression_editing.json) · [在指定帧切换表情 · JSON](sample/workflows/Advanced_Inserting_expressions_into_vid.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-advancedliveportrait-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Expression Editor (PHM)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
