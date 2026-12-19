# Milestone 1（第 1 周）原子工单清单（T0 – T5）

严格按顺序逐单执行，每单完成后必须通过对应验收红线（DoD），绝不跨单堆积未验证代码。

---

## 工单 T0：工程初始化、JSON 加载器与自动化测试底座
- **目标**：建立 Godot 4.3+ 项目底座，接通 `res://data/*.json` 读取，建立 headless 自动化测试入口。
- **产出文件**：
  - `project.godot`
  - `core/data_registry.gd`（`class_name DataRegistry extends RefCounted`）
  - `tests/run_tests.gd`（`extends SceneTree`）
- **逻辑要点**：
  - `DataRegistry.load_all()` 读取 `tiles.json`、`creatures.json`、`mutations.json`、`laws.json`，构建字典索引，提供 `get_tile(id)`、`get_creature(id)`、`get_skill(id)`、`get_mutation(id)`、`get_law(id)`。
- **验收红线（DoD）**：
  - 无主场景、无编辑器缓存时执行 `godot --headless --path . --script res://tests/run_tests.gd` 返回 `exit code 0`。四表的地块、生物、技能、变异、项圈、法则集合均非空，按记录类型校验必填字段、类型、范围、枚举、唯一 ID 与跨表引用。整数须先验证再转换。
  - 允许符合字段定义的 `null`、空容器、缺省值、`0` 和 `false`。仅 `collar_portal_weaver.granted_skill` 引用尚未定义的 `place_linked_portal_pair` 时告警放行。其他无效引用必须失败，记录错误须定位文件、记录和字段。
  - 负例仅使用内存副本。上述命令追加 `-- --invalid-fixture` 时应打印 `FAIL` 并返回 `exit code 1`。

---

## 工单 T1：纯逻辑核心（`BoxState` + `ChainResolver` 多米诺引擎）
- **目标**：在零 `Node` 依赖下，跑通推击、弹跳菇、碰撞双伤害、倒计时紫晶簇殉爆与共振倍率计算。
- **产出文件**：
  - `core/state/unit_instance.gd`
  - `core/state/box_state.gd`
  - `core/protocol/visual_step.gd`
  - `core/sim/chain_resolver.gd`
- **核心结算规则**：
  1. **FIFO 队列 + 熔断**：`MAX_CHAIN_STEPS := 24`，防止两棵弹跳菇无限互弹。
  2. **推击（PUSH）**：沿单位向量逐格推进 `distance` 格：
     - 越界（撞玻璃匣边缘）：触发撞墙伤害（`wall_collision_base_damage`），停止移动。
     - 撞到不可通行/可推动地块（如 `stasis_crystal_mine`）：触发碰撞，立即将该紫晶簇倒计时归零并推入 `DETONATE` 事件。
     - 撞到另一单位：双方各受 `collision_base_damage`，若被撞单位未被击倒则继承剩余惯性（或至少 1 格）触发二次 `PUSH`。
     - 踏入带 `trigger_on_enter` 的地块（如 `bouncy_shroom`）：立即中断当前滑行，施加 `spore_coated` 并推入同方向 `distance = 3` 的 `BOUNCE` 位移事件，记录 `chain_tag = "mushroom_bounce"`。
  3. **引爆（DETONATE）**：紫晶簇对周围曼哈顿/切比雪夫 1 格内所有单位造成 `base_damage` 并向外推击 `push_force` 格；将范围内可转化地块变为 `stasis_crust`；减少 `eco_balance`；触发 `chain_tag = "crystal_detonate"`。
  4. **共振倍率**：单次 `resolve()` 结束后，按去重后的 `chain_tags.size()` 计算 `multiplier = int(pow(2, max(0, chain_tags.size() - 1)))`，写入末尾 `CHAIN_SUMMARY` 指令。
- **验收红线（DoD）**：
  - `run_tests.gd` 4 个用例全部 `PASS`：JSON 加载、多米诺连锁（断言 `multiplier >= 4` 且紫晶扩散）、`duplicate_deep()` 预览零污染、双弹跳菇 24 步安全熔断。

---

## 工单 T2：3D 移轴白盒棋盘 + 真·沃土活体表现与 3 拍打击演出
- **目标**：F5 一键跑出“3D 微缩生态匣 + 真·沃土活体战斗演出”白盒场景，并按顺序演出 `VisualStep`（彻底去除木底座与硬纸板立牌）。
- **产出文件**：
  - `main.tscn`（极简单节点）
  - `view/tabletop_scene.gd`
  - `view/terrarium_box.gd`
  - `view/creature_actor.gd`
- **表现要点**：
  - 程序化生成 7×7 切面方块（顶面按 JSON `color_hex` 着色，侧面深褐泥土切面），包裹半透明玻璃匣边框与胡桃木桌面。
  - 斜 45° `Camera3D`（`fov = 25.0`），启用景深柔化边缘。
  - `creature_actor.gd`：**无木底座、直接踩在地面并带柔和接触阴影**的活体角色白盒（M1 用程序化分层多部件/头身分离节点占位，预留 M2 接入 2D 拆件骨骼 `SubViewport` 的挂点接口）；支持呼吸起伏、颠步跳格、左右镜像翻转、3 拍法漫出招演出（0.15s 蓄力刨地烟尘 → 0.10s 拉伸突进 → 60ms 顿帧 + 法漫星形冲击波 + 相机微震 + 3D 漫画跳字）以及 `BOUNCE_ARC` 空中翻滚弹飞。
- **验收红线（DoD）**：
  - F5 启动无任何 Debugger 红字；点击主角移动与施放【生态飞踹】能完整播放 3 拍出招、连锁翻滚与爆炸动画。

---

## 工单 T3：100% 精准金色弹射轨迹预览系统
- **目标**：实现 *Into the Breach* 级“所见即所得”悬停预告。
- **产出文件**：
  - `view/preview_overlay.gd`
- **逻辑要点**：
  - 悬停合法目标格时，调用 `real_state.duplicate_deep()` → `ChainResolver.resolve()`，解析返回的 `Array[VisualStep]`。
  - 用亮金色 `#FFE44D` 3D 弧线/箭头依次连出每段推击与弹跳轨迹，标出碰撞目标、紫晶爆炸范围与浮动 `预计 ×N 共振` 角标。
- **验收红线（DoD）**：
  - 悬停预览显示的每一段落点、伤害与倍率，与点击确认后的真实结算 100% 一致；移开鼠标后预览完全清除且不污染真实状态。

---

## 工单 T4：`ModifierBus` 与黄铜法则芯片接入
- **目标**：验证架构扩展性——不修改核心推撞公式，靠插拔芯片直接改写战棋物理与生态规则。
- **产出文件**：
  - `core/sim/modifier_bus.gd`
  - 更新 `core/sim/chain_resolver.gd`、`tests/run_tests.gd`、调试 UI 勾选框
- **落地芯片（读取 `data/laws.json`）**：
  - `law_gravity_invert`（重力反转片）：拦截 `PUSH`，将同排其余单位全部拉向目标格并触发碰撞。
  - `law_malignant_bloom`（恶性增殖片）：监听 `UNIT_DOWN`，在倒下非 Boss 单位原地立刻生成 `bouncy_shroom`，允许后续推撞踩上新蘑菇继续连弹。
- **验收红线（DoD）**：
  - `run_tests.gd` 新增 2 个法则芯片断言全绿；F5 勾选芯片后，悬停金色预览线立即按新法则实时变化。

---

## 工单 T5：生态紫晶渐变 Shader + 3 回合完整遭遇战闭环
- **目标**：补齐核心视觉卖相与完整回合制可玩闭环，达到可录屏宣传与内部试玩标准。
- **产出文件**：
  - `view/shaders/tile_eco_blend.gdshader`
  - `view/shaders/mushroom_jelly.gdshader`
  - `ui/hud_battle.gd`
- **要点**：
  - `tile_eco_blend.gdshader`：支持 `stasis_ratio`（0.0~1.0）与程序化裂纹噪点，紫晶爆破后地面实时渐变出紫晶发光裂纹。
  - `mushroom_jelly.gdshader`：弹射触发果冻形变回弹。
  - `hud_battle.gd`：顶部生态双极天平进度条、回合计数、共振弹出条；底部 AP/MP、4 技能卡牌槽与“结束回合 / 重开本局”按钮。
  - 极简敌方回合：紫晶簇倒计时 `-1`（归零走 `ChainResolver` 自动殉爆），紫晶蚀鼠与孢子跳蛙移动并施放技能；敌方全灭/主角倒下弹出结算并支持一键重开。
- **验收红线（DoD）**：
  - Headless 测试全绿；F5 启动可无报错完整打完 3 回合遭遇战，且能录出一条 15 秒高燃多米诺弹射实机视频。
