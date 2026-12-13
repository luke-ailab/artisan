# Artisan：个人 AI 产品交付工作流

> 改动背景、实践证据和验证记录见 [CHANGELOG.md](CHANGELOG.md)。

## 1. 目标与取舍

让完整产品功能从需求、方案、开发到验收**可交付、可接续、可迭代**。

从三套体系保留：
- **Osmani**：完整阶段视角、开工前验收标准、按风险配置门禁。
- **Matt Pocock**：先对齐再动手、纵向切片、单一负责人、从实践中改进环境。
- **Pstack**：真实运行证据、按依赖组织执行、可逆工作自主推进、经批准后沉淀规则。

低摩擦原则：**施工包一次审阅，长程自主执行，关键影响才重新确认；后续非冻结细节由主会话滚动校准。**小改与常规排错直接执行，不走完整流程。

## 2. 主流程与九个 Skill

完整功能从 **`deliver-feature`** 进入（主会话为唯一主负责人）。先做规模分流：单一业务目标直接交付；多独立能力先出浅层能力地图再拆交付；路线模糊先做研究/原型/探针收敛。

```text
1. define-feature      需求、范围、业务语义样例与 2–4 个关键业务验收场景（用户确认）
   └─ 按需风险验证：UI 交互 → prototype-ui｜算法数据 → plan-and-decide 无头探针｜AI+UI → 先探针后原型
2. plan-and-decide     总体技术方案 → 最高风险验证 → 按需 interrogate 独立评审 → 完整覆盖清单与分层施工包（一次确认）
3. build-slice         主会话管理，中大型切片落 slices/S<N>.md 交全新子 Agent 实施，主会话滚动校准并核验累计主链路
4. evidence-verifier   完整覆盖清单、端到端主链路、跨片衔接、边界回归与反向查漏 → 交用户最终业务验收
5. delivery-retro      事实下沉与先删后增、样本增量、完成处置与受控复盘（用户勾选后执行）
任意阶段主动学习：tech-mentor
```

| Skill | 唯一职责 |
| --- | --- |
| `deliver-feature` | 主入口与唯一主负责人，维护状态机、分派切片、滚动校准、核验累计链路、偏差分级与本地快照授权 |
| `define-feature` | 判断想法依据与取舍、规模分流、确认需求/范围/语义样例/关键业务场景与下一跳验证路径 |
| `prototype-ui` | 最低成本可点击原型验证交互与视觉，真实自验与用户走查后回写并回流 |
| `plan-and-decide` | 形成三级审阅总体方案、最高风险探针、完整覆盖清单与一次性可确认的分层切片施工包 |
| `interrogate` | 独立只读上下文对高风险方案或改动做 L1–L5 实证评审，只报告、不修改 |
| `build-slice` | 按已确认冻结契约与已校准切片单实施单个纵向切片并提交真实证据 |
| `evidence-verifier` | 区分三层验证，做覆盖追溯、真实表面验收与反向查漏，并交接用户业务验收 |
| `delivery-retro` | 统一提出事实下沉、样本增量、完成处置/机械屏蔽与受控复盘提案，批准后执行勾选项 |
| `tech-mentor` | 用户主动要求时提供低摩擦技术学习，不打断正常交付节奏 |

## 3. 体系内部的唯一主权分工（SSOT）

为了防止规则文件膨胀与多文件漂移，每类共享契约只在一个主权文件维护，其他文件仅做指针引用：

| 共享契约 | 唯一主权文件 |
| --- | --- |
| 沟通偏好、协作底线、全局任务路由 | `global/AGENTS.md` |
| 事实层级、团队规范解析优先级、角色映射与最小读取边界 | 项目根 `AGENTS.md`（模板：`skills/deliver-feature/references/PROJECT_AGENTS.md`） |
| 跨模块现行事实、核心词典与活跃导航 | `PROJECT_MAP.md`（模板：`skills/deliver-feature/references/PROJECT_MAP.md`） |
| 单次功能的阶段追加契约与精简 6 字段切片卡 | `FEATURE.md`（模板：`skills/deliver-feature/references/FEATURE.md`） |
| 六态状态机、子 Agent 切片外溢、偏差三级边界、本地切片快照预授权 | `skills/deliver-feature/SKILL.md` |
| 事实下沉、先删后增、物理归档与检索忽略（`.ignore`/`.cursorignore`）、四维归因 | `skills/delivery-retro/SKILL.md` |

## 4. 文档边界与物理渐进披露

- **三层事实源**：代码/配置/真实运行结果（第一事实源）→ 测试与黄金样本（可执行预期）→ living doc（代码无法可靠表达的业务口径、边界与导航）。
- **四桶心智模型**：规则与路由（根/嵌套 `AGENTS.md`）｜现行事实（`PROJECT_MAP.md` / 模块 doc）｜当前变更（`docs/active/<功能名>/FEATURE.md`）｜隔离与历史（仓外探索区 / `docs/archive/features/`）。项目已有团队规范时仅做角色映射，不另建体系、不预建空目录。
- **物理渐进披露**：
  - `FEATURE.md` 按阶段追加写入，禁止预置下游空标题。
  - **派发给独立执行子 Agent 的切片**，主会话直接将其 6 字段施工卡落为 `slices/S<N>.md`，让子 Agent 物理上只读最小上下文。
  - 默认归档时将 `docs/archive/**` 内联合并进项目检索忽略配置（优先 `.ignore` / `.cursorignore` / `.rgignore`），不靠散文劝告隔离历史噪声。

## 5. 安装与一键启动

9 个 Skill 通过软链安装到 `~/.agents/skills/`（指向本仓库 `skills/<Skill 名>/`），直接改源文件即同步生效：
- 全局规则：`global/AGENTS.md`
- 项目模板：`skills/deliver-feature/references/{PROJECT_AGENTS.md, PROJECT_MAP.md, FEATURE.md}`
- 观察区与候选池：`skills/delivery-retro/references/CANDIDATES.md`

新项目复制 `PROJECT_AGENTS.md` 为根目录 `AGENTS.md`（已有规范则只做角色映射合并），之后只需一句话启动：

> 用 `deliver-feature` 交付：[一句话描述业务想法]

---

**当前验证状态**：HA 迭代促成了 v0.2；v0.11–v0.14 属于静态评估、结构收口与去重瘦身，**下一步应立刻封板并跑通 2 个真实中大型功能做实证消融**，未救过真实交付的条款优先删减。
