# 《浮匣：生态裂变棋》（TERRA-CHAIN）首发角色 2D 拆件骨骼清单与动作参数表（M1/M2）

> **文档版本**：v1.1（候选交付规范 · 已按 2026-12-19 美术评审意见修订对齐）  
> **生产策略**：**先小样、后量产**。首批仅交付 **Batch 0（标准绒绒羊 `fluffy_sheep` + 熔岩替换包 `mut_charred_lava`）** 验证回拼、镜像、接地与局部顿帧，验收通过后再批量生产主角、紫晶蚀鼠、孢子跳蛙与其余变异件。  
> **数据强绑定**：所有角色 ID、技能 ID、变异 ID 与挂点严格对齐 `data/creatures.json`、`data/mutations.json` 与 `docs/TERRA_CHAIN_美术方案与视觉规范.md`（v1.3）；**不修改现有四表配置与 M1 工单授权边界**。

---

## 一、全局拆件、元数据与骨骼通用标准

| 规范项 | 统一标准 | 评审修订要点 |
| :--- | :--- | :--- |
| **标准视角与镜像** | 首版仅做正面斜 45° 一套（默认朝右）+ 水平镜像 | 明确区分远近腿、前后耳与角的 Z-Order；单侧装备与项圈铭牌需单独做镜像校验；朝向后排时辅以脚下方向箭头 |
| **透明交付与画布** | 最终交付为**透明底 PNG**（灰底 `#8E99A8` 仅作生成对照）；基础角色参考画布 `512 × 512 px` | 脚底中心对齐 `(256, 440)`（`Root` 锚点，无图像）；地面接触阴影与环境反光单独制作，绝不画进角色贴图 |
| **随图元数据（必交）** | 每套拆件附元数据记录 | 必须注明：**统一画布尺寸、脚底原点、像素密度、父节点名、旋转轴心、裁边偏移量（Trim Offset）、互斥隐藏声明** |
| **关节补全规则** | 所有活动肢体根部多画 `10–14 px` 圆角重叠区，补全关节内侧被遮住的形体 | 低头、抬蹄、翻滚各停 1 帧检查，确保颈、肩、髋部零露洞 |
| **接触阴影规则** | `GroundShadow` 紧贴棋盘平面，**跟随身体水平投影实时移动** | 离地越高越小、越淡；**仅原地起跳时阴影保持在原地** |
| **四足骨架关系** | 四足动物**共用命名、挂点与动作事件**，但**分物种独立校准骨长、重心、步幅与落地节奏** | 羊强调重心起伏与耳朵滞后回弹；鼠强调贴地疾跑与长尾急停；常规用拆件，极端翻滚与受击允许少量替换画 |
| **部件计数口径** | 严格区分**逻辑节点**、**基础可见件**与**表情/角/替换件** | 例如标准四足骨架 `Root` 无图像，基础可见件为 9 件（躯干、头、双耳、尾、四肢），眼/嘴/角与替换件另列 |

### 资源目录命名参考（交付示例，按里程碑建目录）
```text
# 命名示例（对应资产入库规范，暂不强建未授权目录）
sheep/base/torso.png
sheep/base/leg_fl.png
sheep/magma/torso.png
sheep/magma/head_horns.png

# 与 data/mutations.json 对应的挂件逻辑路径
res://assets/parts/
├── part_lava_crust.png    # mut_charred_lava (slot_back + 轮廓替换件)
├── part_shroom_cap.png    # mut_shroom_cap (slot_head)
├── part_crystal_horns.png # mut_stasis_horns (slot_head，隐藏基础卷角)
├── collar_charge.png      # collar_ram_charge (slot_neck)
├── collar_portal.png      # collar_portal_weaver (slot_neck)
└── collar_clock.png       # collar_clockwork_echo (slot_neck)
```

---

## 二、分批交付排期（严格执行先小样后放量）

| 批次 | 包含资产 | 验收关卡 |
| :--- | :--- | :--- |
| **Batch 0（P0 先行小样）** | `fluffy_sheep` 完整可回拼基础件 + 表情切图 + `mut_charred_lava` 熔岩替换件（头/火角/厚重躯干/裂纹遮罩） | 原姿重叠回拼、低头嚼草蹄不滑、左右镜像无穿帮、关节不露洞、熔岩冲锋火纹不错位 |
| **Batch 1（P1 样片连锁）** | `hero_explorer`（主角）+ `stasis_gnawer`（紫晶蚀鼠）+ 连续地形拼接包 | 跑通《视觉规范》第 7 节单段 5 格连锁样片（待机/瞄准/执行三态），同格距对照羊鼠步态 |
| **Batch 2（P2 正式扩展）** | `spore_hopper`（孢子跳蛙）+ `mut_shroom_cap` / `mut_stasis_horns` + 3 枚职业项圈 + M2 盖盖生态动作 | 按 M2/M3 里程碑顺序推进，不扩大 M1 白盒范围 |

---

## 三、首发 4 名角色逐部件拆件清单与骨骼层级

---

### 角色 01（Batch 0 先行母版）：绒绒羊（`fluffy_sheep`）

* **角色定位**：牧场基石食草生物、第一只可诱导变异的验证母版，圆润、轻弹、性格温顺。
* **主配色**：奶白卷毛 `#FFF6E0`、暖杏阴影 `#E5D2B5`、卷角与四蹄浅焦糖 `#A47751`、三叶草 `#6ED452`。
* **对应技能**：`skill_sheep_nudge`（绵羊顶撞，推击 1 格）。

#### 1. 部件交付清单（9 基础可见件 + 独立角/表情/叼草件）
| 分类 | 序号 | 建议文件名 | Z-Order | 所属骨骼 | 设计与防穿帮要点 |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **基础可见件（9 件）** | 1 | `sheep/base/leg_bl.png` | -15 | `Bone_LegBL` | 远侧后蹄（略压暗，根部留圆角重叠区） |
| | 2 | `sheep/base/leg_fl.png` | -12 | `Bone_LegFL` | 远侧前蹄（刨地蓄力辅助腿） |
| | 3 | `sheep/base/tail.png` | -8 | `Bone_Tail` | 圆球短尾，待机与跑动微抖 |
| | 4 | `sheep/base/ear_back.png` | -5 | `Bone_EarBack` | 远侧软垂耳，带滞后摆动 |
| | 5 | `sheep/base/torso.png` | 0 | `Bone_Torso` | 饱满卷毛躯干；**独立着色区保护羊毛明度** |
| | 6 | `sheep/base/leg_br.png` | +5 | `Bone_LegBR` | 近侧后蹄，起跳蹬地主视觉腿 |
| | 7 | `sheep/base/leg_fr.png` | +8 | `Bone_LegFR` | 近侧前蹄，蓄力刨地主视觉腿 |
| | 8 | `sheep/base/head.png` | +12 | `Bone_Head` | 暖杏圆脸 + 头顶毛簇（无五官与羊角，便于独立替换） |
| | 9 | `sheep/base/ear_front.png` | +18 | `Bone_EarFront` | 近侧软垂耳，跳跃落地明显回弹 |
| **附加/可替换件** | 10 | `sheep/base/horns.png` | +14 | `Bone_Head` | 基础卷角（**装配熔岩火角/紫晶角时显式隐藏**） |
| | 11 | `sheep/base/eyes_set` | +16 | `Bone_Head` | 独立眼部切图：`eye_open`、`eye_blink`、`eye_effort`、`eye_shock`（独立着色区，禁滤镜压暗） |
| | 12 | `sheep/base/mouth_set` | +16 | `Bone_Head` | 独立嘴型切图：`mouth_idle`、`mouth_chew_clover`、`mouth_effort`、`mouth_dizzy` |

#### 2. 骨骼层级与挂点
```text
Root (无图像落地锚点, 脚底中心)
└── Bone_Torso (重心起伏与呼吸主体)
    ├── slot_back  [Z: +3]  ← 挂载背甲/菌丛/背晶
    ├── slot_neck  [Z: +11] ← 挂载职业项圈（需检低头不遮嘴）
    ├── Bone_Tail
    ├── Bone_LegBL / Bone_LegFL / Bone_LegBR / Bone_LegFR
    └── Bone_Head
        ├── slot_head [Z: +20] ← 挂载替换角/头顶菌盖
        ├── Bone_EarBack
        └── Bone_EarFront
```

---

### 角色 02（Batch 1）：生态探险家（`hero_explorer`）

* **角色定位**：玩家操控的核心主角，2.5 头身法漫研究员剪影。
* **主配色**：护目镜降亮黄铜 `#B88B3A`、生态斗篷青绿 `#3BA87A`、亚麻服 `#F3E7D2`、暖棕皮靴 `#6B4226`、手杖翠绿晶球 `#7CFF6B`。
* **对应技能（M1 四槽）**：`skill_ram_kick`（飞踹）、`skill_toss_shroom`（播种）、`skill_shift_countdown`（拨快）、`skill_capture_net`（捕获，M1 锁定）。

#### 1. 部件交付清单（11 基础可见件 + 表情/发饰/手部道具）
| 分类 | 序号 | 建议文件名 | Z-Order | 所属骨骼 | 设计与防穿帮要点 |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **基础可见件** | 1 | `hero/cloak_back.png` | -20 | `Bone_CloakBack` | 短款圆弧斗篷后片，奔跑与腾空滞后飘动 |
| | 2 | `hero/arm_back.png` | -15 | `Bone_ArmBack` | 远侧手臂与黄铜护腕 |
| | 3 | `hero/leg_back.png` | -10 | `Bone_LegBack` | 远侧腿与翻边皮靴 |
| | 4 | `hero/satchel.png` | -5 | `Bone_Satchel` | 腰后标本袋（**单侧饰品，需确认镜像不穿帮**） |
| | 5 | `hero/torso.png` | 0 | `Bone_Torso` | 亚麻上衣 + 斜背皮带 |
| | 6 | `hero/leg_front.png` | +5 | `Bone_LegFront` | 近侧腿与皮靴；飞踹主发力腿 |
| | 7 | `hero/scarf.png` | +10 | `Bone_Torso` | 颈部领巾，遮挡颈关节旋转 |
| | 8 | `hero/head.png` | +15 | `Bone_Head` | 圆润头型 + 后发（无五官） |
| | 9 | `hero/bangs.png` | +18 | `Bone_Head` | 独立前刘海，落地微弹 |
| | 10 | `hero/hat_goggles.png` | +22 | `Bone_Hat` | 探险帽与黄铜护目镜 |
| | 11 | `hero/arm_front.png` | +25 | `Bone_ArmFront` | 近侧持杖手，简化手掌几何防止小图粘连 |
| **附加/表情件** | 12 | `hero/face_set`（3 张） | +20 | `Bone_Head` | `face_idle` / `face_effort` / `face_dizzy`（独立着色区） |
| | 13 | `hero/staff.png` | +28 | `Bone_Weapon` | 生态手杖/多功能镊杖 |
| | 14 | `hero/prop_cast.png` | +30 | `Bone_PropHand` | 施放播种时的种子包（捕网留 M3 启用） |

---

### 角色 03（Batch 1）：紫晶蚀鼠（`stasis_gnawer`）

* **角色定位**：异化侧侵略性捕食怪，低伏、尖锐、疾跑型啮齿兽，与绒绒羊形成“尖锐冷紫 vs 圆润暖白”轮廓反差。
* **步态校准**：**不直接套用绵羊曲线**——重心更低、步频更快、停下时由长尾甩动完成急停。
* **对应技能**：`skill_crystal_bite`（蚀晶啃咬，将目标格侵蚀为 `stasis_crust`）。

#### 1. 部件交付清单（9 基础可见件 + 独立下颌/脊背光/表情）
| 分类 | 序号 | 建议文件名 | Z-Order | 所属骨骼 | 设计与防穿帮要点 |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **基础可见件（9 件）** | 1 | `gnawer/leg_bl.png` | -15 | `Bone_LegBL` | 远侧尖爪后肢 |
| | 2 | `gnawer/leg_fl.png` | -12 | `Bone_LegFL` | 远侧尖爪前肢 |
| | 3 | `gnawer/tail.png` | -6 | `Bone_Tail` | 长锯齿尾 + 尾端紫晶，急停与甩击重心所在 |
| | 4 | `gnawer/ear_back.png` | -4 | `Bone_EarBack` | 远侧尖折耳 |
| | 5 | `gnawer/torso.png` | 0 | `Bone_Torso` | 弓背低伏流线躯干 |
| | 6 | `gnawer/leg_br.png` | +5 | `Bone_LegBR` | 近侧强健后腿 |
| | 7 | `gnawer/leg_fr.png` | +8 | `Bone_LegFR` | 近侧利爪前肢 |
| | 8 | `gnawer/head.png` | +12 | `Bone_Head` | 尖嘴上颌头型（重心前探） |
| | 9 | `gnawer/ear_front.png` | +18 | `Bone_EarFront` | 近侧带缺口尖耳 |
| **附加/动态件** | 10 | `gnawer/jaw_fangs.png` | +14 | `Bone_Jaw` | 独立下颌与发光紫晶大门牙（啃咬张合 `42°`） |
| | 11 | `gnawer/spine_glow.png` | +3 | `Bone_Torso` | 脊背半透明霓虹紫晶脉络层（可独立脉冲闪烁） |
| | 12 | `gnawer/face_set`（3 张） | +16 | `Bone_Head` | `face_idle` / `face_effort` / `face_dizzy`（独立着色区） |

---

### 角色 04（Batch 2）：孢子跳蛙（`spore_hopper`）

* **角色定位**：孢子湿林拉拽型生物，圆润弹性两栖骨架（`rig_hopper_base`），主打喉囊鼓胀与超长弹力舌头。
* **对应技能**：`skill_tongue_pull`（长舌拉拽）。

#### 1. 部件交付清单（8 基础可见件 + 弹力舌/表情）
| 分类 | 序号 | 建议文件名 | Z-Order | 所属骨骼 | 设计与防穿帮要点 |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **基础可见件（8 件）** | 1 | `hopper/leg_hind_back.png` | -12 | `Bone_LegHindBack` | 远侧折叠长蛙腿 |
| | 2 | `hopper/arm_back.png` | -8 | `Bone_ArmBack` | 远侧短蹼手 |
| | 3 | `hopper/torso.png` | 0 | `Bone_Torso` | 水滴形青绿蛙身，背脊预留 `slot_back` |
| | 4 | `hopper/throat_sac.png` | +4 | `Bone_Throat` | 独立发光鼓气喉囊 |
| | 5 | `hopper/arm_front.png` | +8 | `Bone_ArmFront` | 近侧短蹼手 |
| | 6 | `hopper/leg_hind_front.png` | +10 | `Bone_LegHindFront` | 近侧粗壮折叠后腿 |
| | 7 | `hopper/eye_bulge_back.png` | +12 | `Bone_HeadTop` | 远侧顶部凸眼眶 |
| | 8 | `hopper/eye_bulge_front.png` | +15 | `Bone_HeadTop` | 近侧顶部凸眼眶（两眼间预留 `slot_head`） |
| **附加/动态件** | 9 | `hopper/tongue.png` | +22 | `Bone_Tongue` | 施法时激活的可拉伸粉红长舌与黏液舌尖 |
| | 10 | `hopper/face_set`（3 张） | +18 | `Bone_HeadTop` | `face_idle` / `face_effort` / `face_dizzy` |

---

## 四、四种绵羊变异形态、替换件与互斥隐藏表

大型变异**不只靠小贴片叠加**，而是采用“**轮廓替换件 + 挂点装备 + 局部材质遮罩**”三层组合，并显式声明隐藏基础件与保护独立着色区：

| 形态 / ID | 批次 | 轮廓替换件 | 挂点装备（`slot_*`） | 显式隐藏基础件 | 局部着色与遮罩约束 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **绒绒羊（基础）** | Batch 0 | 无 | 无 | 无 | 保护奶白卷毛与眼部高对比 |
| **熔岩羊（`mut_charred_lava`）** | Batch 0 | `sheep/magma/torso.png`（厚重低重心躯干）+ `sheep/magma/head.png`（低头轮廓）+ `sheep/magma/horns.png`（火角） | `slot_back`: `part_lava_crust.png` | 隐藏 `sheep/base/torso`、`head`、`horns` | 裂纹用局部自发光遮罩，火纹不跨关节错位；**眼部保留亮金/橘红独立着色区** |
| **菌菇羊（`mut_shroom_cap`）** | Batch 2 | 可选苔藓毛色遮罩（局部渐变） | `slot_head`: `part_shroom_cap.png`；`slot_back`: 背部小菌丛 | 无（或覆盖顶毛） | 菌柄根部紧跟躯干；菌盖带轻微滞后回弹，不误触发地面弹跳视觉 |
| **紫晶羊（`mut_stasis_horns`）** | Batch 2 | `sheep/crystal/horns.png`（晶角替换件） | `slot_head`: `part_crystal_horns.png`；`slot_back`: 背晶；`slot_neck`: 职业项圈 | 隐藏 `sheep/base/horns` | 项圈宝石与眼睛独立着色；低头不遮嘴、镜像不出现双套角 |

### 三枚职业项圈（均挂于 `slot_neck`，`256×256` 透明 PNG，Batch 2 交付）
* `collar_charge.png`（`collar_ram_charge`）：深棕皮革项圈 + 前端黄铜公牛角徽章（**镜像检查铭牌对称性**）。
* `collar_portal.png`（`collar_portal_weaver`）：深蓝星纹小围巾 + 胸前青金发光小圆环。
* `collar_clock.png`（`collar_clockwork_echo`）：降亮黄铜齿轮项圈 + 领口发光怀表挂坠。

---

## 五、统一动作状态机与三拍法漫参数表（Godot 4.3 基准）

> **核心原则**：一条连锁共享“蓄力、爆发、反馈”三拍；逻辑先完成结算，表现层只消费步骤快照。**严禁全局暂停 `SceneTree` 制造顿帧**，仅在关键撞击对相关角色与特效做 **`40–60ms` 局部停顿**；**禁止以 Tween 完成信号作为扣血或判胜依据**。

### 5.1 战斗必做 7 组核心状态 + M2 生态 2 组状态
| 动画状态名 | 阶段 | 循环 | 试拍时长 | 关键帧与骨骼演出规范 | 阴影与特效联动 |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`IDLE`**（待机） | M1/M2 | 是 | `1.20s` | 轻微呼吸缩放 `(1.05, 0.94)`，耳/尾慢摆 `±6°`，跳蛙喉囊微鼓 | 阴影 `1.0x` 原地轻呼吸；`eye_open` |
| **`HOP_MOVE`**（移格） | M1/M2 | 否 | `0.24–0.30s` | **按物种校准**：羊做明显弧线起伏与落地回弹；鼠做贴地快跑与尾巴急停 | 阴影**随水平投影移动**，最高点缩至 `0.55x`；起落微尘 |
| **`WINDUP_DASH`**（首击发起） | M1/M2 | 否 | 首击 `0.36–0.42s` | **拍 1 蓄力 (`0.12–0.18s` 首击试拍值)**：压低/刨地、切 `effort` 脸；<br>**拍 2 爆发 (`0.08–0.12s` 首击试拍值)**：按物种调拉伸与残影（密集时减残影）；<br>**拍 3 反馈**：关键撞击触发 **`40–60ms` 局部停顿** + 弹性回位 | 拍 1 蹄底烟尘；拍 3 炸出星形冲击波与漫画跳字；**后续连锁撞击不重复起手蓄力** |
| **`LAUNCH_TUMBLE`**（击退/弹飞） | M1/M2 | 否 | 按实际格距动态缩放 | 切 `dizzy/shock` 表情 + 局部闪白；按结算快照中的**实际途经格与停格**抛物线翻滚（极端姿态允许切 1–2 张替换画），受阻即停 | 阴影**沿棋盘水平投影跟随**并随高度缩小变淡；弧线不暗示越过障碍 |
| **`HIT_STAGGER`**（短受击） | M1/M2 | 否 | `0.16s` | 沿受击方向短促后仰压扁 `(1.18, 0.85)` + 切 `shock` 表情并迅速回正 | 配合局部亮边与伤害飘字 |
| **`LAND_RECOVER`**（落地恢复） | M1/M2 | 否 | `0.18s` | 砸地压扁 `(1.25, 0.75)` 后弹性回正站起，抖耳复位（**若途中已死亡，跳过本状态直接进 `UNIT_DOWN`**） | 脚底喷 1 团落地烟尘，阴影恢复 `1.0x` |
| **`UNIT_DOWN`**（倒下退场） | M1/M2 | 否 | `0.32s` | 眩晕翻倒 + 快速淡出/化烟退场，同步清空格子占用表现 | 阴影同步淡出；每名单位单次结算仅触发 1 次 |
| **`GRAZE_IDLE`**（啃草） | M2 | 是 | `2.40s` | 低头 `Bone_Head` 下倾至嘴触草面，咀嚼 3 次，**四蹄严格接地不滑动** | 触发草叶摇曳粒子；仅盖盖休整态播放 |
| **`SLEEP_DOZE`**（打盹） | M2 | 是 | `2.00s` | 伏地慢呼吸，双耳垂落 | 头顶手绘 `Zzz` 气泡；仅盖盖休整态播放 |

---

## 六、Batch 0 先行小样与后续角色出图要求

> **重要提醒**：灰底（`#8E99A8`）仅用于出图阶段轮廓对照；**入库交付必须是透明底 PNG，绝无地景、木底座、地面投影或白色贴纸边**。关节内侧必须补全被遮住的形体，确保回拼旋转无破绽。

### 1. Batch 0（优先制作）：绒绒羊完整件 + 熔岩羊替换包
```text
2D game creature modular rigging production sheet in vibrant French comic hand-drawn cel-shaded style, clean bold dark-brown ink outlines (#2B1B17), crisp two-tone anime shading, top-left 45-degree warm lighting, flat uniform mid-gray review background (#8E99A8, to be delivered with clean alpha transparency), zero ground shadow, no wooden base, no white sticker border, no text. Consistent orthographic front 3/4 isometric view and scale across all pieces. Top-left: complete adorable round meadow sheep (#FFF6E0 cream wool, caramel curling horns, floppy ears, four tiny hooves, chewing a clover). Right: neatly separated non-overlapping re-assemblable parts with complete rounded inner joint overlaps so limbs never show gaps when rotated — fluffy torso, blank head without face/horns, curling horns, left ear, right ear, four individual legs (far legs slightly darker), cotton tail, plus separate eye decals (open, blink, determined, shocked) and mouth decals (idle, chewing, dizzy). Bottom row: matching-scale magma variant replacement parts for the same rig — heavier crouched dark basalt-wool torso with cracked orange ember mask (#FF6B2B), lowered fierce head silhouette, jagged flame horns, and a volcanic back shell. Clear separate color regions protecting bright eyes and wool readability.
```

### 2. Batch 1：主角（`hero_explorer`）与紫晶蚀鼠（`stasis_gnawer`）
* **主角**：同一斜前视角与线宽规范；拆出斗篷后片、远近四肢、腰包（标注单侧镜像校验）、躯干、领巾、无五官头、前刘海、降亮黄铜护目镜帽、手杖与 3 组独立表情，关节内侧补全。
* **紫晶蚀鼠**：同一斜前视角与线宽规范；低伏弓背剪影、远近尖爪四肢、独立可张合下颌紫晶门牙、锯齿晶尾、脊背独立发光脉络层与 3 组眼神切图，无地景无底座无投影。

### 3. Batch 2：孢子跳蛙（`spore_hopper`）与 3 枚职业项圈
* **孢子跳蛙**：水滴形青绿蛙身、独立鼓气喉囊、远近折叠长蛙腿、短蹼手、顶部双凸眼眶、可拉伸粉红长舌与 3 组表情；另附 3 枚对称可镜像校验的职业项圈（冲锋角、传送门围巾、黄铜发条怀表）。
