# Codex 分阶段启动指令手册（直接复制粘贴）

使用原则：**每次只发一段给 Codex，验收通过（测试全绿 + Godot F5 无红字报错）后再发下一段。**

---

## 第 1 轮：核心骨架与多米诺战斗引擎（工单 T0 + T1）

```text
请先阅读根目录的 AGENTS.md、docs/GDD_TERRA_CHAIN.md 和 docs/TICKETS_M1.md，严格遵守所有约束。
现在只执行工单 T0 与 T1（先不要写 3D 渲染与 UI）：

1. 检查 res://data/ 下已有的 4 份 JSON（tiles.json、creatures.json、mutations.json、laws.json），保持字段向后兼容；初始化 Godot 4.3+ 的 project.godot（配置主场景预留与窗口 1280x720），建立 res://core/ 与 res://tests/ 目录。
2. 在 res://core/ 下实现纯 RefCounted 数据与逻辑层（零 Node 依赖）：
   - core/data_registry.gd：加载并校验 4 份 JSON，提供按 ID 查询接口。
   - core/state/unit_instance.gd：个体实例（id、species_id、faction、grid_pos、hp、max_hp、ap、mp、statuses、bounce_count、duplicate_deep）。
   - core/state/box_state.gd：7x7 网格状态（tiles、tile_countdowns、units、eco_balance [-100..100]、active_laws、duplicate_deep）。
   - core/protocol/visual_step.gd：强类型动画指令类（PUSH_MOVE、BOUNCE_ARC、COLLIDE_HIT、DETONATE_AOE、TILE_CONVERT、STATUS_APPLIED、UNIT_DOWN、CHAIN_SUMMARY）。
   - core/sim/chain_resolver.gd：基于 FIFO 事件队列（MAX_CHAIN_STEPS = 24）的确定性连锁结算器，支持推击、弹跳菇二次弹飞3格、撞墙/撞单位双伤害、紫晶簇撞击/倒计时归零殉爆（范围1格伤害+2格击退+周围草地转 stasis_crust+eco_balance偏移）、独立 chain_tag 翻倍共振倍率 2^(tags-1)。
3. 编写 res://tests/run_tests.gd（extends SceneTree），覆盖 4 个自动化断言测试：
   - JSON 加载完整性测试
   - 链式多米诺测试（主角推怪 → 踩弹跳菇飞3格 → 撞紫晶簇引爆 → 连锁伤害与草地转紫晶，断言 multiplier >= 4）
   - 预览隔离测试（duplicate_deep() 跑完 ChainResolver 后，原 BoxState 坐标/血量/地块零变化）
   - 死循环熔断测试（两棵弹跳菇面对面互弹，断言在 24 步内安全终止）

完成后执行 headless 测试命令验证全部 PASS，并汇报变更文件清单与测试输出。
```

---

## 第 2 轮：3D 移轴白盒棋盘 + 真·沃土活体表现与 3 拍打击演出（工单 T2）

```text
请阅读 AGENTS.md 与 docs/TICKETS_M1.md 中的工单 T2。
注意：美术路线已升级为【真·沃土 2D 拆件骨骼活体动画】（彻底废弃木底座与硬纸板立牌）。
现在执行工单 T2（3D 移轴白盒表现层与 VisualStep 动画播放器）：

1. 创建极简 res://main.tscn（仅 1 个 Node3D 根节点挂载 res://view/tabletop_scene.gd）并在 project.godot 中设为主场景。
2. 程序化构建 3D 场景：
   - 暖木桌面底板、黄铜玻璃匣外框白模、7x7 立体切面方块网格（顶面按 tile 类型着色，侧面深褐土层切面）。
   - 斜 45° 远距 Camera3D（FOV = 25.0），开启 CameraAttributesPractical 微缩景深，配置温暖方向光与柔和环境光。
   - 鼠标射线检测（Raycast / 平面求交）精准高亮当前悬停格。
3. 实现 res://view/creature_actor.gd（无木底座的活体角色表现节点，M1 使用分层程序化多部件白盒 + 地面柔化接触阴影，预留 M2 接入 2D 拆件骨骼 SubViewport 的统一接口）：
   - 具备常驻呼吸起伏、颠步跳格走位、左右镜像翻转朝向与落地烟尘反馈。
   - 严格实现“3 拍法漫出招演出”：0.15s 低头/后仰蓄力（带烟尘） → 0.10s 拉伸残影突进 → 命中触发 60ms 顿帧（hitstop）、相机微震、法漫星形冲击波 VFX 与 3D 漫画跳字（如 "-24 +BOUNCE!"）。
   - 消费 VisualStep 队列：BOUNCE_ARC 时目标四脚朝天沿抛物线空中翻滚弹飞。
4. 在默认开局棋盘中放置 1 名主角、2 只紫晶蚀鼠、1 只绒绒羊、2 棵弹跳菌菇、2 颗倒计时紫晶簇，点击网格可移动主角或施放【生态飞踹】触发完整连锁演出。

保证旧 headless 测试依然全绿，并确保 F5 启动零报错。
```

---

## 第 3 轮：100% 精准金色弹射轨迹预览系统（工单 T3）

```text
请阅读 AGENTS.md 与 docs/TICKETS_M1.md 中的工单 T3。
现在执行工单 T3（所见即所得金色弹射预览系统）：

1. 创建 res://view/preview_overlay.gd，挂载在主场景下。
2. 当玩家选中技能（如【生态飞踹】【抛种弹跳菇】【拨快紫晶倒计时】）并悬停在合法目标格时：
   - 严禁另写一套简化预测公式！必须调用 real_state.duplicate_deep() 送进同一个 ChainResolver.resolve()，根据返回的 VisualStep 列表实时绘制预览。
   - 用高纯度亮金（#FFE44D）3D 抛物线箭头/折线画出所有推击段、弹跳菇二次弹射弧线、撞击落点红框、紫晶爆破范围预警，以及浮动的“预计伤害 / 预计 ×N 共振”标签。
3. 鼠标移开或确认施放后立即清空预览节点，确保内存无泄漏、无残留网格。

运行 headless 测试确认全绿，汇报验证要点。
```

---

## 第 4 轮：ModifierBus 与黄铜法则芯片（工单 T4）

```text
请阅读 AGENTS.md 与 docs/TICKETS_M1.md 中的工单 T4。
现在执行工单 T4（法则芯片钩子系统）：

1. 实现 res://core/sim/modifier_bus.gd（纯 RefCounted），接入 ChainResolver 的 before_event 与 after_event 钩子。
2. 基于 res://data/laws.json 完整落地前 2 张法则芯片：
   - law_gravity_invert（重力反转片）：拦截 PUSH，将同排所有单位朝目标格方向拉近并触发碰撞连锁。
   - law_malignant_bloom（恶性增殖片）：监听 UNIT_DOWN，在倒下非 Boss 单位的原地立刻生成 bouncy_shroom（弹跳菌菇），后续击退/连锁可直接踩上新蘑菇继续弹射。
3. 在 HUD 右侧增加 2 个即时开关复选框用于调试勾选法则芯片，勾选后下一帧鼠标悬停预览线与实际执行均同步按新规则生效。
4. 在 res://tests/run_tests.gd 中追加 2 个法则芯片单元测试，运行 headless 测试确保全绿。
```

---

## 第 5 轮：生态紫晶渐变 Shader + 完整 3 回合遭遇战闭环（工单 T5）

```text
请阅读 AGENTS.md 与 docs/TICKETS_M1.md 中的工单 T5。
现在执行工单 T5（核心 Shader 质感 + 战斗回合闭环）：

1. 编写 2 个 Godot 4 空间着色器（Spatial Shader）：
   - res://view/shaders/tile_eco_blend.gdshader：通过 uniform float stasis_ratio（0.0~1.0）与程序化噪点，将翠绿草地平滑侵蚀出霓虹紫晶裂纹与发光边缘；紫晶爆破后地块视觉同步转变。
   - res://view/shaders/mushroom_jelly.gdshader：弹跳菌菇被踩踏弹射时触发果冻挤压与弹性回荡形变。
2. 完善 res://ui/hud_battle.gd：
   - 顶部显示生态双极天平（生机 翠绿 ↔ 异化 紫晶）、当前回合数与共振倍率弹出条。
   - 底部显示主角 AP/MP、4 张卡牌式技能按钮（飞踹 / 抛种弹跳菇 / 拨快紫晶 / 捕兽网）与“结束回合”按钮。
3. 补齐极简敌人回合 AI 与紫晶倒计时递减：点击结束回合后，所有紫晶簇倒计时 -1（归零自动走 ChainResolver 引爆），敌人向主角靠近并攻击或啃蚀草地，支持胜利/失败提示与一键重置本局。

运行 headless 测试全绿，确认 F5 启动后可无报错打通完整 3 回合遭遇战。
```
