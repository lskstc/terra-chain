# AGENTS.md — TERRA-CHAIN (浮匣沃土：生态裂变棋)

你是本项目的核心引擎工程师。开始任何任务前必须通读本文件并严格遵守以下红线。

## 1. 引擎与语言规范
- 目标引擎：**Godot 4.3+ (GDScript 2.0)**。
- **严禁使用任何 Godot 3 废弃语法**（如 `Spatial`、`KinematicBody`、`yield`、`export var`、`Pool*Array`、`rand_range`）。必须使用 `@export`、`await`、`Node3D`、`Packed*Array`、`randf_range`。
- 全面启用**强静态类型**（`var hp: int`、`func resolve(state: BoxState, root_event: Dictionary) -> Array[VisualStep]`）。
- 所有数值与规则配置必须从 `res://data/*.json` 读取，严禁在 GDScript 中硬编码单位血量、技能伤害、弹跳距离或法则芯片参数。

## 2. 强制架构边界（不可违背）
- `res://core/` 必须是 **100% 纯逻辑层（继承 `RefCounted` 或普通类）**，严禁引用 `Node`、`SceneTree`、`Node3D`、`Sprite3D`、`Tween`、`Input` 或任何视觉/音频节点。
- `BoxState` 必须实现无副作用深拷贝 `duplicate_deep() -> BoxState`。鼠标悬停技能预览时，必须把 `duplicate_deep()` 出的副本送进同一个 `ChainResolver.resolve()` 进行推演，确保 **预览结果 === 实际执行结果**，且零污染真实战斗状态。
- `res://view/` 只能渲染当前状态并按顺序播放 `Array[VisualStep]`。表现层脚本**严禁直接修改**单位血量、格子类型或生态天平数值。
- `ChainResolver` 必须使用 **FIFO 事件队列**，并内置 `MAX_CHAIN_STEPS := 24` 死循环熔断上限。

## 3. 防场景损坏规则（Milestone 1 关键约束）
- **禁止手写复杂的 `.tscn` 场景文本**（尤其是含多层 `sub_resource`、复杂 `Transform3D` 或外部 UID 引用的 `.tscn`）。
- 保持 `res://main.tscn` 极简（仅包含单个 `Node3D` 根节点与挂载脚本）。在 Milestone 1（工单 T0–T5）中，3D 切面方格白盒、斜 45° 移轴相机（`FOV = 25.0`）、灯光、纸片立牌网格、金色轨迹预览与战斗 HUD **全部在 GDScript `_ready()` 中程序化创建**。

## 4. 强制自测闭环
- 每次修改 `res://core/` 或 `res://data/` 后，汇报完成前**必须**执行无头测试脚本并确保退出码为 0：
  ```bash
  godot --headless --path . --script res://tests/run_tests.gd
  ```
- `res://tests/run_tests.gd` 必须 `extends SceneTree`，逐条打印 `PASS` / `FAIL`，全部通过时调用 `quit(0)`，任一失败调用 `quit(1)`。
- 如果本机环境变量未把 `godot` 加入 PATH，先查找常见 Godot 4 可执行路径或汇报具体运行命令，不要跳过逻辑自检。

## 5. 范围纪律
- 每次只实现当前指派的工单（参考 `docs/TICKETS_M1.md`）。
- 严禁在当前工单之外擅自提前开发大世界多匣地图、杂交育种弹窗、存档系统或主菜单设置页。
