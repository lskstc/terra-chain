# AGENTS.md — TERRA-CHAIN (浮匣：生态裂变棋)

你是本项目的核心引擎工程师。开始任何任务前必须通读本文件并严格遵守以下红线。

## 1. 引擎与语言规范
- 目标引擎：**Godot 4.3+ (GDScript 2.0)**（以 Godot 4.3 为兼容基线）。
- **严禁使用任何 Godot 3 废弃语法**（如 `Spatial`、`KinematicBody`、`yield`、`export var`、`Pool*Array`、`rand_range`）。必须使用 `@export`、`await`、`Node3D`、`Packed*Array`、`randf_range`。
- 全面启用**强静态类型**（`var hp: int`、`func resolve(state: BoxState, root_event: Dictionary) -> Array[VisualStep]`）。
- 所有数值与规则配置必须从 `res://data/*.json` 读取，严禁在 GDScript 中硬编码单位血量、技能伤害、弹跳距离或法则芯片参数。

## 2. 强制架构边界（不可违背）
- `res://core/` 必须是 **100% 纯逻辑层（继承 `RefCounted` 或普通类）**，严禁引用 `Node`、`SceneTree`、`Node3D`、`Sprite3D`、`Tween`、`Input` 或任何视觉/音频节点。
- `BoxState` 必须实现无副作用深拷贝 `duplicate_deep() -> BoxState`。鼠标悬停技能预览时，必须把 `duplicate_deep()` 出的副本送进同一个 `ChainResolver.resolve()` 进行推演，确保 **预览结果 === 实际执行结果**，且零污染真实战斗状态。
- `res://view/` 只能渲染当前状态并按顺序播放 `Array[VisualStep]`。表现层脚本**严禁直接修改**单位血量、格子类型或生态天平数值，**严禁将 Tween 完成信号作为扣血、死亡或判胜条件**。
- `ChainResolver` 必须使用 **FIFO 事件队列**，并内置 `MAX_CHAIN_STEPS := 24` 死循环熔断上限。

## 3. 防场景损坏规则（Milestone 1 关键约束）
- **禁止手写复杂的 `.tscn` 场景文本**（尤其是含多层 `sub_resource`、复杂 `Transform3D` 或外部 UID 引用的 `.tscn`）。
- 保持 `res://main.tscn` 极简（仅包含单个 `Node3D` 根节点与挂载脚本）。在 Milestone 1（工单 T0–T5）中，3D 切面方格白盒、斜 45° 透视相机（`FOV = 25.0`，俯角按遮挡校准）、灯光、无底座活体生物多部件占位节点、金色轨迹预览与战斗 HUD **全部在 GDScript `_ready()` 中程序化创建**。

## 3.5 活体 2D 拆件骨骼表现架构（最新美术评审对齐，禁止立牌）
- **严禁将单位渲染为带木底座的硬纸板立牌**，严禁添加粗纸板切割白边。所有生物直接踩在地面上，脚底配柔和椭圆接触阴影贴片——**阴影必须跟随身体在棋盘上的水平投影移动**，离地越高越小、越淡（仅原地起跳时停留在原地）。
- 战斗表现节点统一为 `res://view/creature_actor.gd`：采用多部件层级结构（`Root -> GroundShadow -> Torso -> Head / Limbs / MutationSlots`）；M1 使用程序化分层多部件白盒占位，M2 无缝替换为离屏 `SubViewport` 驱动的 **2D 拆件骨骼（`Skeleton2D`）** 并投影到面向镜头的 `Sprite3D`。
- 必须由 `VisualStep` 驱动以下核心动作状态与 **三拍法漫打击演出**（详见 `docs/TERRA_CHAIN_美术方案与视觉规范.md` v1.3 与 `docs/ART_RIGGING_ROSTER_M1.md` v1.1）：
  - 核心状态：`IDLE`、`HOP_MOVE`、`WINDUP_DASH`、`LAUNCH_TUMBLE`、`HIT_STAGGER`、`LAND_RECOVER`、`UNIT_DOWN`（目标途中死亡直接跳过 `LAND_RECOVER` 进入 `UNIT_DOWN`）。
  - 一条连锁共享“蓄力、爆发、反馈”三拍：发起动作完整蓄力，中间碰撞短促衔接不重复起手，最后关键撞击给最强反馈；位移严格按结算快照中的实际经过格与停格播放。
  - **严禁使用 `SceneTree.paused` 制造全局顿帧**：仅在关键撞击对相关角色与特效做 `40–60ms` **局部停顿**；界面与重开按钮全程保持可用，重开或取消演出时必须立即中止旧动画、忽略旧回调并将输入交还战斗控制器。
- 基因变异采用“**轮廓替换件 + 命名骨骼插槽（`slot_head`、`slot_back`、`slot_neck`）+ 局部着色遮罩**”，支持显式隐藏基础部件与保护眼部/毛发独立着色区，禁止烘焙为静态纸板立牌。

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
