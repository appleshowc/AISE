# 工程流程（PLAYBOOK）

## 1. 目的

本文件定义 Feature 的标准工程流程。

工程流程规定：

- 工程阶段
- 阶段职责
- 输入
- 输出
- 退出条件
- 交接要求

本文件定义的是工程阶段，而不是 AI 的执行步骤。

---

## 2. Feature 生命周期

每个 Feature 必须按照以下生命周期推进：

```text
需求与上下文分析
    ↓
总体方案设计
    ↓
实施阶段循环（phase-01..phase-n）
    ├─ 阶段详细设计与冻结（03-phase-design.md）
    ├─ 接口契约
    ├─ 开发计划
    ├─ 验证计划
    ├─ 开发实施
    ├─ 验证执行 ←─────── 修复实现
    │     ↓               ↑
    ├─ 工程评审 ──────── 评审未通过
    └─ 验收确认
    ↓
Feature 完成
```

只有上一阶段满足退出条件后，才能进入下一阶段。

简单需求默认只有 `phase-01`。

复杂需求可以包含多个实施阶段。每个实施阶段均应独立完成接口契约、开发计划、验证计划、开发实施、验证执行、工程评审和验收确认。

---

## 3. 实施阶段

实施阶段（Implementation Phase）是复杂 Feature 的分期交付单元。

一个 Feature 至少包含一个实施阶段。

实施阶段用于解决以下问题：

- Feature 总体需求已经明确，但无法一次完成全部实现。
- `03-design.md` 仅承载总体设计，各阶段详细设计随阶段推进逐步补充。
- 后续接口契约、开发计划和验证计划需要绑定到明确的实施范围。
- 已完成阶段需要冻结，避免后续阶段讨论覆盖已交付结论。
- 当前实施阶段影响的工作区需要被显式识别，并在验证计划中形成责任链。

### 分期原则

- `01-requirement.md` 和 `02-context.md` 在同一阶段生成，分别描述完整 Feature 需求和所需业务上下文。
- `03-design.md` 只承载 Feature 总体设计与实施分期索引，不承载各阶段详细设计。
- 各实施阶段的详细设计由该阶段目录下的 `03-phase-design.md` 承载。
- `03-phase-design.md` 只描述本阶段自足的详细设计。对本阶段依赖但不修改的既有结构，应通过链接回指 `03-design.md`，不复制内容，也不复制其他阶段内容。
- 每个 Feature 必须建立 `phase-01` 目录，并在其中建立 `03-phase-design.md`。
- 简单需求仅使用 `phase-01`，但仍须拆分为 `03-design.md` 与 `phase-01/03-phase-design.md`。
- 多阶段需求按 `phase-01`、`phase-02`、`phase-03` 递增，各阶段各自维护 `03-phase-design.md`。
- `03-phase-design.md`、`04-api-design.md`、`05-development-plan.md`、`06-verification-plan.md`、`07-review.md`、`08-acceptance.md` 默认属于当前实施阶段。
- 当前实施阶段必须识别所有受影响工作区。

### 受影响工作区

受影响工作区（Affected Workspace）是当前 Feature 或当前实施阶段涉及、修改、依赖或需要验证的工程工作区。

单仓项目至少应列出一个受影响工作区。

多仓或 monorepo 项目应按实际影响列出多个受影响工作区。

AIES 不规定工作区内部测试代码组织、命令、依赖和工具版本。具体测试规范以受影响工作区自身规则文档、配置文件和源码实际实现为准。

AIES 只规定验证责任、验证范围、执行依据、证据归档和未执行说明。

### 设计冻结

设计冻结分为总体设计冻结与阶段设计冻结两个层次。

**总体设计冻结**

`03-design.md` 至少必须冻结以下内容后，才能进入任一实施阶段的详细设计：

- Feature 总体设计
- 实施阶段划分与分期索引
- 后续阶段的概要范围

**阶段设计冻结**

各实施阶段的 `03-phase-design.md` 至少必须冻结以下内容后，才能进入该阶段的接口契约阶段：

- 本阶段详细设计范围
- 涉及用户界面时，本阶段的页面改造设计

后续实施阶段启动前，必须先补充并冻结该阶段的 `03-phase-design.md`。

阶段设计冻结后，当前阶段的接口契约、开发计划、验证计划、开发实施、验证执行、工程评审和验收确认均以该阶段冻结设计及 `03-design.md` 总体设计为依据。

页面改造设计属于阶段冻结设计的一部分。涉及用户界面时，应优先说明基于现有页面的修改内容；仅当文字无法准确表达或涉及全新复杂界面时，才补充线框图、截图标注、静态 HTML 原型或现有设计稿引用。

如后续发现必须修改已冻结设计，应记录变更原因、影响范围和受影响阶段，并更新 HANDOFF。

### 设计变更

开发实施、验证执行或工程评审过程中，若因用户反馈发现已冻结设计不完善，且变更影响以下任一类内容，必须走正式设计变更流程：

- 接口契约
- 数据结构
- 核心业务流程
- 跨工作区影响

纯前端样式或局部逻辑微调，不触发正式设计变更，可在对应文档就地修正并留痕。

设计变更由用户反馈触发。AI 可提议变更，但不得自行决定变更设计；变更须经用户显式批准方可生效。

设计变更执行以下步骤：

1. 记录变更提议：原因、影响范围、受影响阶段与实施阶段。
2. 用户显式批准。
3. 就地修订冻结文档：变更应用到其所属文档对应章节。变更总体设计时修订 `03-design.md`；变更某阶段详细设计时修订该阶段 `03-phase-design.md`；若影响接口契约，同步修订对应 `phase/04-api-design.md`。每份设计文档始终是其作用域内最终设计形态的唯一来源（单一事实来源）。
4. 在被修订文档的"设计变更记录"章节追加一条记录：编号、日期、触发来源（用户反馈）、原因、影响范围、受影响阶段与实施阶段、决策、HANDOFF 链接。总体设计变更记入 `03-design.md`，阶段详细设计变更记入对应 `03-phase-design.md`。
5. 更新 HANDOFF。
6. 若变更波及已验收的实施阶段，该阶段必须重评：重新执行 `07-review.md` 与 `08-acceptance.md`。

不另起多份 `03-design-change-<n>.md`，避免新会话难以拼出最终设计形态。

### 前端先行

前端先行仅适用于涉及用户界面的 Feature。纯后端能力（如定时任务、无界面的接口改造）豁免前端先行，但须在 `05-development-plan.md` 显式标注"本 Feature 不涉及用户界面，豁免前端先行"。

前端先行不改变"设计先于编码"与"接口契约先冻结"原则：接口契约（`04-api-design.md`）仍须在开发实施前完成并冻结。

前端先行的开发执行顺序为：

1. 前端基于 Mock 驱动（`VITE_APP_USE_MOCK`）按冻结契约实现界面与交互，并独立完成前端自测与前端验证。
2. 前端效果确认点：用户在实际浏览器中操作，确认前端 UI 与交互效果；确认结果记录在 `phase/08-acceptance.md` 的"前端效果确认"章节。
3. 用户确认通过后，后端再依据同一冻结契约实现接口与逻辑。

前端效果确认点之前不得开始后端的实现。

---

## 4. 文档组织

Feature 文档统一组织如下：

```text
.ai/features/<feature>/
├── 00-HANDOFF.md
├── 01-requirement.md
├── 02-context.md
├── 03-design.md
├── phase-01/
│   ├── 03-phase-design.md
│   ├── 04-api-design.md
│   ├── 05-development-plan.md
│   ├── 06-verification-plan.md
│   ├── 07-review.md
│   ├── 08-acceptance.md
│   ├── design/
│   └── evidence/
└── phase-02/
    ├── 03-phase-design.md
    ├── 04-api-design.md
    ├── 05-development-plan.md
    ├── 06-verification-plan.md
    ├── 07-review.md
    ├── 08-acceptance.md
    └── evidence/
```

简单需求也应使用 `phase-01` 目录。

Feature 级文档位于 Feature 根目录。

实施阶段文档位于对应 `phase-*` 目录。

`.ai/templates/` 仅定义工程产物的标准结构和最低要求。

实际工程推进时，所有输入、输出和退出条件均指向当前 Feature 目录下生成的实例文档，而不是模板文件。

实例文档可以在模板基础上增加必要内容，但不得缺少模板要求的核心章节和 Exit Criteria。

---

## 5. 工程阶段与 AI 执行

工程阶段用于定义工程职责。

AI 执行用于完成工程工作。

两者相互独立。

例如：

- 一个 AI 可以一次完成需求和上下文分析。
- 一个 AI 可以一次完成方案设计和开发计划。
- 多个 AI 也可以共同完成同一个工程阶段。

无论采用何种方式，只要对应工程文档完整，并满足阶段退出条件，即符合 AIES。

---

## 6. 工具适配原则

AIES 不依赖任何特定 AI 工具。

推荐工具仅用于说明某类工具适合辅助完成该阶段，不构成流程依赖。

使用 grill-with-docs 时，可要求其在当前 Feature 目录生成或更新 `02-context.md`；如工具或历史流程必须使用 `CONTEXT.md`，应确保其内容与 `02-context.md` 等价或由 `02-context.md` 引用。

使用 superpowers 时，应以 AIES 工程产物为输入和输出边界，生成或更新对应阶段文档，而不是以聊天记录作为交付物。

---

## 7. 上下文文件分工

`PROJECT_CONTEXT.md` 记录项目工程背景，包括项目结构、技术栈、架构、编码约定、公共能力、外部系统、常用命令及已知工程约束。

`02-context.md` 记录当前 Feature 相关的领域语言和业务上下文，包括业务术语、领域关系、已有业务能力、术语冲突及已确认结论。

业务规则、约束条件和待确认事项以 `01-requirement.md` 为唯一来源，`02-context.md` 不重复记录。

`CONTEXT.md` 不是 AIES 必需产物。对于使用 grill-with-docs 或历史流程的场景，`CONTEXT.md` 可以作为 `02-context.md` 的兼容别名或外部引用；无论采用哪种方式，AIES 验收以 `02-context.md` 是否满足模板退出条件为准。

---

## 8. 阶段统一结构

所有阶段均采用统一结构：

- 目标
- 输入
- 工作指引
- 输出
- 退出条件
- 推荐工具（可选）
- 交接

推荐工具仅作为参考。

不得因工具不同而改变工程流程。

---

## 9. 工程阶段

### 第一阶段：需求与上下文分析

**目标**

明确业务需求及验收目标，建立当前 Feature 的领域语言和业务上下文。

**输入**

- 用户需求
- 产品说明
- 业务资料（如有）
- PROJECT_CONTEXT.md
- 项目源码

**工作指引**

按 `.ai/templates/01-requirement.md` 和 `.ai/templates/02-context.md` 的结构，编制当前 Feature 的 `01-requirement.md` 和 `02-context.md`。可根据需求复杂度补充模板之外的必要内容。

**输出**

- 01-requirement.md
- 02-context.md
- 当前 Feature 的 CONTEXT.md（使用 grill-with-docs 时可选）

**退出条件**

- 当前 Feature 的 `01-requirement.md` 已满足其 Exit Criteria
- 当前 Feature 的 `02-context.md` 已满足其 Exit Criteria

**推荐工具（可选）**

grill-with-docs

**交接**

交接需求文档、上下文分析结果及待确认事项。

---

### 第二阶段：方案设计

**目标**

形成可实施的技术方案，包括 Feature 总体设计与当前实施阶段的详细设计。

**输入**

- 01-requirement.md
- 02-context.md
- PROJECT_CONTEXT.md
- AGENTS.md

**工作指引**

按 `.ai/templates/03-design.md` 的结构，编制当前 Feature 的 `03-design.md`，只承载总体设计与实施分期索引。

按 `.ai/templates/03-phase-design.md` 的结构，编制当前实施阶段的 `phase-0X/03-phase-design.md`，承载本阶段自足的详细设计。对本阶段依赖但不修改的既有结构，通过链接回指 `03-design.md`，不复制内容，也不复制其他阶段内容。

后续实施阶段启动时，只需补充该阶段的 `03-phase-design.md`，不重做总体设计。

可根据方案复杂度补充模板之外的必要内容。

**输出**

- 03-design.md
- 当前实施阶段的 03-phase-design.md

辅助材料统一存放于：

.ai/features/<feature>/<phase>/design/

**退出条件**

- 当前 Feature 的 `03-design.md` 已满足其 Exit Criteria（总体设计已冻结）
- 当前实施阶段的 `03-phase-design.md` 已满足其 Exit Criteria（阶段详细设计已冻结）

**推荐工具（可选）**

superpowers

**交接**

交接总体设计与当前实施阶段详细设计。

---

### 第三阶段：接口契约

**目标**

定义当前实施阶段的接口契约。

**输入**

- 03-design.md
- 当前实施阶段已冻结的 03-phase-design.md

**工作指引**

按 `.ai/templates/04-api-design.md` 的结构，编制当前实施阶段的 `04-api-design.md`。可根据接口复杂度补充模板之外的必要内容。

**输出**

- 当前实施阶段的 04-api-design.md（如涉及接口）

**退出条件**

- 当前实施阶段的 `04-api-design.md` 已满足其 Exit Criteria

**推荐工具（可选）**

superpowers

**交接**

交接当前实施阶段的接口契约。

---

### 第四阶段：开发计划

**目标**

形成可执行的开发计划。

**输入**

- 03-design.md
- 当前实施阶段的 03-phase-design.md
- 当前实施阶段的 04-api-design.md（如有）

**工作指引**

按 `.ai/templates/05-development-plan.md` 的结构，编制当前实施阶段的 `05-development-plan.md`。可根据实施复杂度补充模板之外的必要内容。

**输出**

- 当前实施阶段的 05-development-plan.md

**退出条件**

- 当前实施阶段的 `05-development-plan.md` 已满足其 Exit Criteria

**推荐工具（可选）**

superpowers

**交接**

交接开发计划。

---

### 第五阶段：验证计划

**目标**

制定完整的验证方案。

**输入**

- 03-design.md
- 当前实施阶段的 03-phase-design.md
- 当前实施阶段的 05-development-plan.md

**工作指引**

按 `.ai/templates/06-verification-plan.md` 的结构，编制当前实施阶段的 `06-verification-plan.md`。可根据验证复杂度补充模板之外的必要内容。

采用前端先行的 Feature，其 `06-verification-plan.md` 须显式覆盖三段验证：前端验证（基于 Mock，位于前端效果确认点之前）、后端验证（后端实现之后）、集成验证（前后端联调，后端实现之后）。

**输出**

- 当前实施阶段的 06-verification-plan.md

**退出条件**

- 当前实施阶段的 `06-verification-plan.md` 已满足其 Exit Criteria

**推荐工具（可选）**

superpowers

**交接**

交接验证计划。

---

### 第六阶段：开发实施

**目标**

完成功能实现。

**输入**

- 03-design.md
- 当前实施阶段的 03-phase-design.md
- 当前实施阶段的 04-api-design.md（如有）
- 当前实施阶段的 05-development-plan.md
- 当前实施阶段的 06-verification-plan.md

**工作指引**

按当前 Feature 的 `03-design.md`、当前实施阶段的 `03-phase-design.md` 和 `05-development-plan.md` 实施编码，完成自检后更新相关文档。

涉及用户界面的 Feature 须遵循前端先行：先基于 Mock 完成前端实现与自测，经用户在前端效果确认点确认后，再开始后端的实现。纯后端 Feature 按 `05-development-plan.md` 标注豁免前端先行。

开发实施过程中若因用户反馈发现已冻结设计不完善，且影响接口契约、数据结构、核心业务流程或跨工作区，须停止相关实现并按"设计变更"流程处理。

**输出**

- 功能代码
- 必要文档更新

**退出条件**

- 功能符合设计
- 自检完成
- 文档同步完成

**推荐工具（可选）**

superpowers

**交接**

交接代码及实现说明。

---

### 第七阶段：验证执行

**目标**

验证功能符合预期。

**输入**

- 06-verification-plan.md
- 功能代码

**工作指引**

按当前实施阶段的 `06-verification-plan.md` 执行验证，记录结果并按受影响工作区归档证据。

**输出**

- 验证结果

统一存放于：

.ai/features/<feature>/<phase>/evidence/verification/

**退出条件**

- 验证完成
- 阻塞问题关闭
- 必须执行的工作区验证已完成或风险已记录
- 满足验收条件

**推荐工具（可选）**

superpowers playwright-cli

**交接**

交接验证结果。

---

### 第八阶段：工程评审

**目标**

独立评估工程质量。

**输入**

- Feature 级工程文档
- 当前实施阶段工程文档
- 功能代码
- 验证结果

**工作指引**

按 `.ai/templates/07-review.md` 的结构，编制当前实施阶段的 `07-review.md`。可根据评审复杂度补充模板之外的必要内容。

**输出**

- 当前实施阶段的 07-review.md

**退出条件**

- 当前实施阶段的 `07-review.md` 已满足其 Exit Criteria

**推荐工具（可选）**

superpowers

**交接**

交接评审结果。

---

### 第九阶段：验收确认

**目标**

确认当前实施阶段是否具备交付条件。

**输入**

- Feature 级工程文档
- 当前实施阶段工程文档
- 验证结果
- 工程评审结果

**工作指引**

按 `.ai/templates/08-acceptance.md` 的结构，编制当前实施阶段的 `08-acceptance.md`。可根据验收复杂度补充模板之外的必要内容。

**输出**

- 当前实施阶段的 08-acceptance.md

**退出条件**

- 当前实施阶段的 `08-acceptance.md` 已满足其 Exit Criteria

**推荐工具（可选）**

superpowers

**交接**

当前实施阶段结束。若存在下一实施阶段，交接下一阶段启动条件；若不存在下一实施阶段，Feature 生命周期结束。

---

## 10. HANDOFF

每个工程阶段结束后，必须更新 HANDOFF 文档。

HANDOFF 用于在不同 AI、不同 Chat 或不同开发者之间交接工程状态。

HANDOFF 模板定义于：

`.ai/templates/00-HANDOFF.md`

---

## 11. 标准产物

每个 Feature 默认产生以下工程文档：

- 01-requirement.md
- 02-context.md
- 03-design.md（Feature 总体设计）
- 00-HANDOFF.md
- phase-01/03-phase-design.md（阶段详细设计）
- phase-01/04-api-design.md（可选）
- phase-01/05-development-plan.md
- phase-01/06-verification-plan.md
- phase-01/07-review.md
- phase-01/08-acceptance.md

多阶段 Feature 应按实施阶段增加 `phase-02/`、`phase-03/` 等目录，并在每个阶段内维护对应阶段产物。

模板统一维护于 `.ai/templates/`。

---

## 12. 完成标准

一个 Feature 满足以下条件，即认为符合 AIES：

- 所有工程阶段已完成
- 所有实施阶段已完成
- 必要工程文档已生成
- 各阶段退出条件已满足
- 受影响工作区验证责任已闭环
- HANDOFF 已更新
- 工程决策已记录
- 已冻结设计的变更均已记录
- 设计变更波及已验收阶段时，相关阶段已重评
- 前端先行 Feature 的前端效果确认点已记录于 `08-acceptance.md`
- 豁免前端先行的 Feature 已在 `05-development-plan.md` 标注
- 工程过程不依赖任何 AI 工具或聊天上下文
