# 《浮匣：生态裂变棋》（TERRA-CHAIN）

Godot 4.3+ 微缩玻璃生态匣 × 弹射多米诺战棋肉鸽 × 战伤变异育种独立游戏。

---

## 一、角色阅读入口（单一真相源，无重复文档）

全仓库只保留 **5 份有效规范文档 + 4 份静态配置表**，按角色直接阅读即可：

| 角色 | 必读文档（按顺序） | 用途说明 |
| :--- | :--- | :--- |
| **主策划** | 1. `docs/TERRA_CHAIN_完整设计方案与技术评审书.md`（v1.2）<br>2. `docs/TERRA_CHAIN_美术方案与视觉规范.md`（v1.3） | 完整世界观、五大玩法系统、已定案的 8 项战斗规则与视觉/演出验收标准 |
| **主开发** | 1. `AGENTS.md`<br>2. `docs/TICKETS_M1.md`（v1.2）<br>3. `data/*.json`（4 份配置表） | 架构红线、Godot 4.3 基线、T0–T5 原子工单与验收红线（DoD） |
| **美术 / 动画** | 1. `docs/TERRA_CHAIN_美术方案与视觉规范.md`（v1.3）<br>2. `docs/ART_RIGGING_ROSTER_M1.md`（v1.1） | 镜头构图、连续地形拆层、三拍演出规范、Batch 0 绒绒羊与熔岩件拆件交付标准 |

---

## 二、当前开发进度与边界

* **已完成**：`T0` 工程数据层与无头校验已验收（B01–B03；Godot 4.3 / 4.4.1 各 44 项无头测试通过，退出码 `0`）。
* **下一阶段**：待主策划确认方案后，按 `docs/TICKETS_M1.md` 授权启动 **`T1`（纯逻辑核心与多米诺结算引擎）**，严格按 `T1 → T2 → T3 → T4 → T5` 逐单推进。
* **静态配置表**：`data/tiles.json`、`data/creatures.json`、`data/mutations.json`、`data/laws.json`（当前 29 条记录，唯一放行告警为 `collar_portal_weaver.granted_skill` 指向预留技能 `place_linked_portal_pair`）。

---

## 三、目录结构

```text
.
├── README.md                                  # 项目总索引（本文件）
├── AGENTS.md                                  # 工程宪法与架构红线
├── data/                                      # 静态 JSON 配置表（策划与程序唯一数值源）
│   ├── tiles.json
│   ├── creatures.json
│   ├── mutations.json
│   └── laws.json
└── docs/                                      # 全部有效设计文档（共 4 份）
    ├── TERRA_CHAIN_完整设计方案与技术评审书.md   # 总策划案 + 技术架构 + 8项定案规则（v1.2）
    ├── TICKETS_M1.md                          # Milestone 1（T0–T5）工单与 DoD（v1.2）
    ├── TERRA_CHAIN_美术方案与视觉规范.md        # 候选视觉基准与单段连锁样片验收（v1.3）
    └── ART_RIGGING_ROSTER_M1.md               # 首发角色 2D 拆件骨骼清单与动作参数（v1.1）
```

## 四、无头测试命令

```bash
godot --headless --path . --script res://tests/run_tests.gd
```
