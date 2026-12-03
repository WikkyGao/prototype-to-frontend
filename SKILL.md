---
name: prototype-to-frontend
slug: prototype-to-frontend
displayName: prototype-to-frontend
version: 0.11.0
description: >
  从设计原型生成可运行的前端真实代码。四种输入方式：① .pen 设计文件（pen.dev，经 MCP 读取
  节点结构与交互 context，导出 HTML/截图作基线）；② PRD + 可交互 HTML 原型（含 prototype-designer
  导出的三栏原型与内嵌 `#prototype-manifest`、墨刀离线演示包、通用 HTML 原型目录）；③ Figma 文件（MCP 读侧优先、REST API
  兜底，席位限流自动探测降级）；④ 墨刀产物（离线包/预览链接/MCP 生成产物，均走方式2 通道）。
  生成前与用户确认目标位置、技术栈、代码规范、参考项目
  与页面范围——目标位置已有项目时自动探测并沿用其规范，新项目按场景给出选型推荐；参考项目支持
  本地索引清单 + 运行时指定。目标项目与参考项目均支持 GitLab 等远程仓库：克隆到本地学习规范或
  直接在代码库上调整，在特性分支上生成，验证通过后经用户确认提交/推送/建 MR。可选流程：从设计
  意图反推生成接口调用方式（api 函数 + 调用文档），对接 Apifox/YApi/PingCode/Swagger 等 API 工具时
  生成 OpenAPI 规范并导入。生成前先勘察目标项目（全局组件/黄金样例页/数据口径/引用可用性）并出
  《页面方案卡》给用户确认；生成后执行浏览器级验证：build/lint 通过 → dev server 启动 → Playwright
  逐页截图与原型基线对比 → 不一致自动修复
  （默认最多 2 轮）→ 最终截图展示给用户。用户提到 .pen 转代码、原型转前端、原型生成代码、根据
  PRD 生成页面、HTML 原型变真实项目、设计稿出前端代码、在 GitLab/远程仓库上生成或调整前端代码、
  生成接口调用方式、对接 Apifox/OpenAPI 时必须使用此 skill。
tags:
  - frontend
  - code-generation
  - pen
  - prototype
  - prd
  - gitlab
  - git
---

# 原型 → 前端真实代码

把设计产物变成能跑的前端工程。核心原则：

1. **先读懂再动手**——目标项目（或参考项目）的目录、全局组件、同类样例页、样式边界、数据口径，先勘察成摘要再谈生成（[references/project-recon.md](references/project-recon.md)）。
2. **先确认再生成**——技术栈、代码规范、目标目录、参考项目、页面范围、数据口径，缺一不可；出《页面方案卡》经用户确认后才写代码。
3. **不臆造**——页面结构来自原型，业务字段来自 PRD/context，原型和 PRD 都没写的字段标"待确认"，问过用户再实现；import 路径、素材、页面路径一律先核实存在，找不到就问。
4. **守项目规矩**——只用已声明依赖，不动全局样式与公共封装，复用既有组件并保持其默认外观（[references/code-discipline.md](references/code-discipline.md)）。
5. **必须验证**——产出的代码要 build 通过、浏览器里打开和原型长得一致，截图给用户看，才算交付。

## 0. 总流程

```
Step 0 勘察目标项目（读项目 → 规范摘要 + 环境基线 + 引用核查；目标未定时在 Step 3 定位后立即补做）
Step 1 输入识别与路由（.pen 文件 or PRD+HTML 原型）
Step 2 输入解析 → 统一「设计意图」（页面清单/结构/交互/字段 + 基线截图）
Step 3 生成前确认（分级定阵型：页面范围+模糊项 → 技术栈/规范/目标/参考项目/数据口径 → 《页面方案卡》门禁）
Step 4 参考项目学习（索引清单或用户指定仓库 → 规范摘要）
Step 5 代码生成（新项目脚手架 or 已有项目融入，按页推进 + 代码纪律）
Step 5.5 [可选] 接口调用方式生成 + Apifox 等工具导入 OpenAPI（用户要求时）
Step 6 浏览器级验证（build/lint → dev server → 截图对比 → 修复循环 → 提交前自检）
Step 7 交付（`report.md` 落盘 + 页面↔路由映射 + mock/待确认清单 + 最终截图）
```

目标项目与参考项目均可为 **GitLab 等远程仓库**：先按 [references/remote-repos.md](references/remote-repos.md) 克隆到本地（参考仓库浅克隆进缓存、目标仓库完整克隆，默认切特性分支、用户显式指定分支时从其指定），之后所有流程与本地项目完全相同；收尾的 commit/push/建 MR 逐步经用户确认。

## 1. 输入识别与路由

按用户提供的材料判断输入方式：

| 情况 | 路由 |
|---|---|
| 给了 `.pen` 文件（或说"从设计稿/Pen 文件生成代码"） | 方式1，读 [references/pen-extraction.md](references/pen-extraction.md) 后执行 |
| 给了 PRD（md 文件）+ HTML 原型（目录或单 html） | 方式2，读 [references/prototype-parsing.md](references/prototype-parsing.md) 后执行 |
| 给了 Figma 链接 / token（或说"从 Figma 生成"） | 方式3，读 [references/figma-extraction.md](references/figma-extraction.md) 后执行（只读，席位限流先探测） |
| 给了墨刀产物（离线演示包 / 预览链接 / MCP 生成产物） | 方式2 墨刀入口，读 [references/modao-extraction.md](references/modao-extraction.md) 后执行 |
| 提到 OpenDesign | **暂不支持（规划中）**：告知可请其导出 HTML 后走方式2；路线图见 README |
| `.pen` 和 PRD 都有 | 以 .pen 为视觉与结构准绳，PRD 只补充业务语义与字段 |
| 多来源混合（如 Figma + PRD） | 视觉与结构以设计工具为准，PRD 补业务语义与字段，冲突进 ambiguous |
| 什么都没给 | 在当前目录及上级找 `*.pen`、`PRD*.md`、原型 HTML 目录；找不到就问用户要路径，不要自行假设 |

> `.pen` 文件是加密的，**禁止用 Read/Grep 直接读取**，只能走 pen.dev MCP（见方式1参考文档）。

## 2. 输入解析 → 设计意图

两种方式最终都产出同一份**设计意图**（内存中的中间产物，不落盘）：

```
设计意图
├── 页面清单（每页一条）
│   ├── name          页面名（来自原型）
│   ├── route         建议路由（如 /users/list，生成前展示给用户）
│   ├── baseline      基线截图绝对路径（用于 Step 6 对比）
│   ├── structure     结构描述：布局分区、组件清单、层级
│   ├── interactions  交互列表：点击/跳转/弹窗/tab 切换/表单提交…
│   └── fields        数据字段：label、类型、必填、默认值（严格来自 PRD/context，不臆造）
├── 全局
│   ├── navigation    页面跳转关系（导航图）
│   ├── shared        跨页公共组件（顶栏/侧栏/页脚）
│   └── tokens        设计令牌：主色/辅色/圆角/字体（.pen 有变量则用变量，否则从截图取样）
└── ambiguous         待确认项：原型/PRD 中模糊或缺失的字段与交互（每条标注级别：数据契约 / 视觉示意）
```

解析时同步产出每页的**基线截图**：方式1 用 pen MCP 的 `TakeScreenshot`；方式2 用 Playwright 渲染原型页面截图；方式3 用 Figma `get_screenshot` 或 REST images 端点；墨刀 preview link 用 Playwright 渲染（详见各自参考文档）。

## 3. 项目勘察与生成前确认（先分级定阵型，问完即开工）

### 3.0 任务分级

确认密度与任务规模匹配，避免单页小改走全套仪式：

| 级别 | 判定 | 阵型 |
|---|---|---|
| 小任务 | 向**已有项目**融入 ≤2 个页面/局部组件，不动脚手架与全局配置 | 两轮并一轮：解析摘要+页面圈选+数据契约类待确认项一条消息给出，再用一次选择题式提问收齐剩余决策（无歧义时只剩目标位置与路由确认；**目标项目缺令牌文档时，令牌方案确认并入该次提问**）；跳过参考项目询问（以目标项目自身规范为准） |
| 增量任务 | 目标项目此前已由本技能生成过（发现生成痕迹：路由注册注释、PENDING-QUESTIONS/交付文档，或用户说明"之前生成过"） | 技术栈/规范/参考项目**沿用上次已确认结果，不重问**；只确认本次页面范围与新增待确认项；生成前重读项目当前状态（可能已有变化） |
| 标准任务 | 其余（新项目、多页面、该项目首次生成） | 完整两轮（3.2 → 3.3）+ 全量勘察 |

小任务与增量任务仍属"确认后生成"——只是确认密度与规模匹配，不违反下方红线。**所有级别都保留 3.1 勘察**，只是深度不同（小任务压到 5-6 个文件）。

### 3.1 项目勘察（写代码前必做，深度按 3.0 分级）

完整清单与《项目理解摘要》模板见 [references/project-recon.md](references/project-recon.md)。最低要求：

1. **读**：`package.json`/lockfile/构建配置 → 入口与全局注册 → 路由注册方式 → 目录与命名 → **同类黄金样例页 1-3 个（必读）** → 公共组件的 props/插槽 → 样式与主题边界 → 数据层现状（请求封装/mock 历史）
2. **出摘要**：《项目理解摘要》≤15 行（技术栈/全局组件/目录/样式边界/数据口径/环境与缺件），随 3.3 或方案卡给用户
3. **环境基线**：有 dev 脚本就先跑一次，记实际端口与地址（以启动输出为准）；起不来**先如实报告**并问"先修环境，还是先出代码不启动验证"，不顺手改项目
4. **引用核查**：写 `import` 前确认目标文件真实存在；缺的图/组件/工具/字段汇成**一张清单一次问**（禁止编路径、禁止 base64 或外链占位图）

红线：勘察没做完不出方案卡、不写代码；"一般项目都是这么写的"不算勘察结论。

### 3.2 第一轮（文本交互，等待用户回复）

向用户展示：

1. **解析摘要**——识别到的页面树、每页内容概要（文本/控件/交互数量）
2. **页面清单**（带序号），让用户圈选要实现的页面范围。选择语法与 prototypes-spec 一致：
   - `all` 全部；`1,3,5` 序号多选；`2-6` 闭区间范围；`概述` 按页面名；`1,3-5,概述` 混合
3. **待确认项**（设计意图的 `ambiguous`）——**分两级，不搞提问轰炸**：
   - **数据契约类**（字段名/类型/必填/枚举值/接口行为/权限）：逐条列出请用户补充；用户没答的按"占位实现 + 记入交付清单"处理，不要编
   - **视觉示意类**（间距/文案措辞/图标风格/动效细节）：默认按原型直译，不逐一打断用户，交付时集中标注

原型里常混着封面页、废弃草稿页，让用户先圈范围能省大量无效工作。**用户没圈选前不得进入生成**。

### 3.3 第二轮（选择题式提问，一次最多 5 问，问完即开工）

先确定目标位置。用户给的是仓库地址（GitLab/GitHub/自建 git 远程）时，按 [references/remote-repos.md](references/remote-repos.md) 检测认证并完整克隆到本地（默认当前工作目录下、切特性分支），之后把克隆目录当"用户指定目录"走同样探测；本地路径则直接探测目标目录：

- **已有前端项目**：规范结论取 3.1 勘察摘要，不重复全量读，只在缺口处补读（项目有 `design.md`/`variables.css`/`tokens.json` 则设计令牌以文档为准；**三件套缺失则触发下方令牌方案确认**）。摘要须含：框架、UI 库、样式方案、状态管理、请求层、命名习惯、设计令牌来源。
- **空目录/新项目**：读 [references/stack-recommendations.md](references/stack-recommendations.md) 按场景准备推荐。

然后用选择题式提问一次收齐（只问探测不到的）。工具名随 Agent 而异：Claude Code/ZCode 为 AskUserQuestion，其他 Agent 用等价的选项提问能力，最差用文本列表让用户回复序号：

| 问题 | 已有项目时 | 新项目时 |
|---|---|---|
| 目标位置 | 确认"融入 <path>（已探测到 X 项目）" | "新建于 <dir>？" / 远程仓库（克隆后生成）/ 让用户指定 |
| **业务页面路径与文件名** | **必问**：在 `<views 根>/<模块目录>/` 下给出候选——模块目录名、列表页文件名、详情页目录与文件名（如 `page/xxx-detail.vue`）；不得以"一般项目都这么放"自行决定 | 同左（新项目同样要问，不能默认 `src/pages/xxx/index.vue`） |
| 技术栈 | "沿用 <探测结果>？"（推荐）/ 更换 | 场景化推荐菜单，带理由 |
| 代码规范要点 | 展示探测摘要让用户确认/修正 | 样式方案、状态管理、TS 严格度（给默认推荐） |
| 参考项目 | 索引清单命中的仓库 / 无 / 用户另给路径 | 同左，新项目参考价值更大 |
| 数据口径 | 纯页面（mock + TODO，不写请求）/ 沿用既有请求层 / 反推接口（§5.4） | 同左（默认纯页面） |

**业务页面路径与文件命名（必问项，不得自行拍板）**：目标位置只回答"融入哪个工程 / 哪个 views 根"，**不等于**确定了页面放哪个模块目录、文件叫什么。必须按项目既有约定 + 参考样例整理出**具体候选路径**摆给用户确认，确认后才允许创建文件：

```
建议路径（按项目约定 + 参考样例整理）：
模块目录   src/views/<模块>/<功能>/
列表页     index.vue
详情页     page/<功能>-add.vue、page/<功能>-view.vue
```

- 选项形式：① 按建议路径（推荐）② 用户直接给路径 / 改名 ③ 用户另给模块目录或命名规范（如详情页统一 `page/detail.vue`）
- 若项目里同类页存在多种命名（如 `page/detail.vue` 与 `page/xxx-detail.vue` 并存），**必须列出两种并让用户选**，不得自行挑一个
- **用户未确认页面路径与文件名前，不得创建任何文件**（含 mock、样式、报告）

参考项目部分按 [references/reference-projects.md](references/reference-projects.md) 执行：先查 `~/.prototype-to-frontend/projects.json` 索引，没有命中再问；用户给了新仓库，学习完把规范摘要回写索引，下次不用重复读。参考项目支持本地路径和 GitLab 等远程仓库 URL——远程仓库浅克隆进缓存后学习，索引条目记录 `remote`/`cachePath`。

**令牌方案确认（规范三件套缺失时必做，生成前给用户过目样式）**：目标项目/新项目均无 `design.md`、`variables.css`、`tokens.json` 时，从基线截图取样产出「令牌方案表」，随 3.3 确认轮一起给用户确认后才落盘生成——

- **取样方法**：Read 基线截图，逐项取值：主色（主按钮/品牌强调区取样 hex）、页面背景、正文与次级文字、卡片圆角观感、字体栈；无截图依据的项用 UI 库默认值并在表内标注
- **方案表示例**（随确认轮展示，用户可直接改值）：`主色 #0f766e（原型主按钮取样）｜背景 #f4f6f8｜正文 #1f2937｜圆角 8px｜字体 PingFang SC 栈｜圆角/间距沿用 UI 库默认`
- **确认选项**：① 按取样方案生成（推荐）② 用户提供品牌规范（直接给值替换）③ 沿用 UI 库默认、不建令牌文档（探测摘要标注"无令牌文档"）
- 确认结果写入设计意图 `tokens`；生成阶段按 §5 据此落盘，未确认不得生成三件套

**红线**：不得跳过确认直接生成；**不得跳过「业务页面路径与文件名」确认**（目标位置 ≠ 页面路径，模块目录 / 列表页文件名 / 详情页目录与文件名必须由用户拍板）；不得连环多轮盘问（按 3.0 阵型问完即开工，生成中遇到小决策自行按规范摘要拍板并在交付时说明）。

### 3.4 《页面方案卡》门禁（确认前一行代码都不写）

把前几轮的结论收成一张卡给用户拍板，模板与示例见 [references/page-delivery.md](references/page-delivery.md) §1。必含：

- 页面类型与路由；页面清单（多页时逐页一条）
- **页面文件路径与命名（用户已确认）**：模块目录 + 列表页文件名 + 详情页目录与文件名，逐条列出；未经确认不得写代码
- 新增/改动文件清单（完整路径 + 每个文件的作用），含 mock 文件与交付报告
- 复用的既有组件（实名字）+ **原型元素 → 组件映射**（原型单元 → 用哪个组件 → 既有还是新增）
- 数据口径与 **mock 字段表**（字段 / 类型 / 示例 / 来源：原型、PRD 或待确认）
- 样式落点（页面 scoped 还是本页样式文件）、依赖变更（无 / 包名+用途+安装命令）
- 文档落盘（`report.md` 写本页目录 / 不写）与待拍板问题

用户确认后才进入 Step 5。确认后若需偏离（新增依赖、动全局样式、换目录、加页面），**停下来说明再继续**。

## 4. 参考项目学习

参考项目可为本地路径或 GitLab 等远程仓库 URL（远程的按 [references/remote-repos.md](references/remote-repos.md) 场景A 浅克隆进缓存；**与目标仓库同 URL 同 ref 时不重复克隆，直接学习目标克隆目录**）。对每个参考仓库执行 [references/reference-projects.md](references/reference-projects.md) 的提取清单（目录结构、路由注册、API 封装、代表性组件写法、样式方案、lint 配置），产出**规范摘要**：

- 已有项目融入：规范摘要与目标项目探测结果合并，冲突时**以目标项目为准**
- 新项目：规范摘要直接决定脚手架后的目录布局与封装写法
- 学习完回写索引清单（含 `extractedAt`），避免下次重复提取

## 5. 代码生成

### 5.0 代码纪律（所有场景通用，生成时同步遵守）

完整清单见 [references/code-discipline.md](references/code-discipline.md)。生成时逐条守：

- **依赖白名单**：只用 `package.json` 已声明的依赖；需新增走「说明理由 → 用户同意 → 安装 → 写进报告」，不改既有版本
- **样式边界**：不改全局样式/主题/布局/入口注册，不新增全局级覆盖；页面样式只落本页（scoped 优先），颜色优先用主题变量以保暗黑模式
- **深浅主题适配（死规定，不询问、直接执行）**：生成任何页面都要适配目标项目的深浅主题切换，**图表 / 看板 / 大屏页必查**。先读项目主题机制（本项目：`src/theme/**` + `src/stores/themeConfig.ts`——`themeConfig.isIsDark` 切 `<body data-theme="dark">`，`dark.scss` 覆盖 `--el-*` / `--next-*`）：表面色一律 `var(--el-*)`（禁写死 `#fff` / `#303133`）；图表 option / 专用组件内的坐标轴 / 网格 / 图例 / tooltip 颜色随 `isIsDark` 重算，并把 `isIsDark` 传给所用图表组件（专用组件优先：`PieChart` / `LineChart` / `barCharts`；`ChartUnit` 仅兜底）；自绘 SVG / 大屏背景同样给暗色分支。此项**不进「待确认」清单**，直接做
- **复用与外观**：项目有封装的组件必须用封装的，用法抄黄金样例；**原型外观与既有组件冲突时保持组件默认外观**，差异写进报告
- **图表组件优先级（硬规则）**：图表先按类型选项目 `src/components/echarts/` 的专用组件——饼图/环形 `PieChart`（内外环 `InPieChart`）、柱状/折线/面积/堆叠/多系列 `LineChart`、单系列柱 `barCharts`、水球 `LiquidFillChart`；**`ChartUnit` 仅在专用组件表达不了时兜底**，且须在方案卡与报告写明原因。禁止图省事一律 `ChartUnit` + 手写 option。详见 [references/code-discipline.md](references/code-discipline.md) §3.1.2
- **面包屑是硬性要求（死规矩，优先级高于原型头部设计）**：每个业务页面入口文件（`index.vue`、`page/*.vue`、看板/大屏入口页）的根容器，**第二个元素必须是 `<view-breadcrumb></view-breadcrumb>`**；**它下面的元素才是页面主内容**。原型若自绘了页面标题栏/顶部标题区，面包屑照样必须有，原型头部降级为面包屑下方的内容区标题。照 `src/views/compliance/comp-risk-detection/index.vue` 的写法（默认**不传 `:list`**、**不加包裹元素**、**不加业务样式类**，直接作为页面根的第二级子元素）：

  ```vue
  <!-- ✅ 页面根（第一级）→ 面包屑（第二级） -->
  <div class="table-container">
    <view-breadcrumb />
    <table-unit ... />
  </div>

  <!-- ❌ 传 :list + 外包 div + 业务类 -->
  <div class="table-container net-expose-board">
    <div class="breadcrumb-bar">
      <view-breadcrumb :list="breadcrumbList" />
    </div>
  </div>
  ```

  原型上面包屑带容器背景/描边/间距时，按外观纪律保持组件默认并写进报告；确需传 `:list` 或换结构，先问用户。其余全局组件的既定用法记在 [references/code-discipline.md](references/code-discipline.md) §3.1。
- **搜索区与表格组件是「定式调用」，参数键名不许换词（硬规则）**：
  - **`search-box`**：外面**必须**包一层 `<div class="form-container">`；`form` 数组元素只认 `label` / `type`（`FormItemType.*` 枚举）/ `prop` / `placeholder` 四个键，**下拉选项键是 `option`（单数，没有 s）**，值为 `[{ label, value }]`；`searchAction` 按钮只认 `mode` / `title` / `type`（`ButtonTypeEnum.*`）/ `plain` / `link` / `size`（`ButtonSizeEnum.*`）/ `icon` / `iconImage` / `handler`（点击事件固定叫 `handler`，按钮文字固定叫 `title`）；「重置/搜索」由组件自带，不再配。
  - **`table-unit`**：`columns` 用 `ref<any>` 数组，字段名固定 `dataIndex`、列名固定 `title`（不是 `prop` / `label`），可选 `width` / `fixed` / `align` / `cellSlot` / `headerSlot`；`cellSlot` 必须以 `_cell` 结尾、`headerSlot` 必须以 `_header` 结尾；操作列固定 `{ dataIndex: 'operate', title: '操作', width: 180, fixed: 'right' }` 并由默认插槽 `<template v-slot="{ record }">` 渲染；序号用 `:isIndex="true"`，不手写序号列。
  - 换词/错键名**组件不报错但会渲染失效**（列空白、插槽不生效、按钮点不动），属于交付前自检必查项。完整定式见 [references/code-discipline.md](references/code-discipline.md) §3.1.3 / §3.1.4。
- **mock 与接口口子**：纯页面口径不写任何请求代码；**mock 只能放在对应的业务页面目录里**（如 `src/views/<域>/<模块>/<页面>/data.ts` 或页面脚本顶部），**禁止上浮到模块目录 / 业务域目录 / 全局 mock 目录**——一次给整个模块原型时，模块级 mock 会被多页争用、互相覆盖字段。字段对齐原型列；待替换处统一标 `// TODO: 接口对接 —— GET /xxx`。详见 [references/code-discipline.md](references/code-discipline.md) §4.1
- **不越界**：不改与本任务无关的文件，不顺手"优化"项目，不碰本任务之外的历史代码

### 5.1 新项目：脚手架

用官方脚手架命令建项目（命令清单见 [references/stack-recommendations.md](references/stack-recommendations.md)），不要手写脚手架文件。然后：

1. 安装依赖（按 lockfile 优先级选包管理器：pnpm > yarn > npm）
2. 按参考项目规范摘要调整目录结构（`src/api`、`src/components`、`src/pages|views`、`src/router`、`src/types`）；**mock 不单独建目录**，跟随业务页面存放在页面目录内（见 code-discipline §4.1）
3. 落设计令牌并产出规范文档：Tailwind 方案进 `tailwind.config` 扩展；CSS 方案进 `src/styles/variables.css`；两种方案统一附机器可读 `src/styles/tokens.json` 与 `docs/design.md`（令牌取值与使用说明）——**取值以 Step 3.3 用户确认的令牌方案为准**；让下一个项目探测时有文档可依，形成闭环
4. 配置 lint（沿用参考项目的规则集，没有则用各框架官方推荐）

### 5.2 已有项目：融入（本地已有或从远程克隆）

- **规范三件套生成（仅当用户在 3.3 确认）**：目标项目缺 `design.md`/`variables.css`/`tokens.json` 且用户选择"按确认方案生成"时，以**新增文件**方式落盘（路径沿用目标项目目录约定，如 `src/styles/` + `docs/`），不改动既有主题/样式文件；用户选"沿用 UI 库默认"则不生成，探测摘要标注"无令牌文档"
- **交付提示（存在重复定义时必给）**：若项目已有内联/散落的令牌定义（如遗留样式文件里硬编码主题），交付总结须提示："三件套与既有定义存在重复，建议后续收敛到三件套单一来源（移除旧定义、改为引用 variables.css）"——只提示不代改，收敛动作经用户确认后另行执行
- 路由按目标项目既有方式注册（读它的 router 文件照抄模式）
- 页面/组件放进既有目录结构，**复用**它已装的 UI 库和请求层，不引入新依赖（确有必要先说明理由并征得同意）
- 公共组件（顶栏/侧栏/表格/搜索区等）先查项目里有没有现成的，有就复用并保持其默认外观（见 5.0 外观纪律）

### 5.3 按页推进（两种场景通用）

对用户圈选的每个页面：

0. **先判页面类型，再定布局基准**（原型不是逐像素合同）：
   - **列表页**（搜索 + 表格 + 分页 + 行操作）：布局照项目黄金样例 `src/views/compliance/comp-risk-detection/index.vue`——面包屑 → 搜索区 → 表格/分页 → 弹窗抽屉；原型只提供字段与交互
   - **详情页**（查看/新增/编辑）：布局照同目录 `page/comprisk-detail.vue` 或 `comp-assess-management/issue-management/page/detail.vue`——面包屑 → `dp` 详情外壳 → `dl.dl-container-position` 分区
   - **图表为主**（看板/大屏/报表）：图表形态与布局比例可沿用原型、也可按表达需要自由发挥（**图表按类型选专用组件**：`PieChart` / `LineChart` / `barCharts` / `LiquidFillChart`，`ChartUnit` 仅兜底；卡片样式沿用项目既有）；**但面包屑硬性要求与全局组件纪律不豁免**

1. **组件拆分**：按设计意图的 structure 拆成组件树，标注哪些映射到 UI 库组件、哪些自写
2. **实现页面**：布局 → 组件 → 样式（对齐 tokens）→ 交互（对齐 interactions）。列表页的搜索区、表格、分页一律走 `search-box` / `table-unit` 定式（见 5.0），参数键名照抄，不自造
3. **类型与数据**：fields → TS 类型 + 本页 mock（**只放该业务页面目录**，不上浮到模块目录，字段与原型/表格列对齐）；按 3.3 确认的数据口径决定是否落请求函数，待替换处统一标 TODO
4. **每完成 1-2 页就跑一次 Step 6 验证**，尽早暴露问题，不要全部写完才验证

禁止事项：不删改目标项目里与本任务无关的文件；不改既有全局样式/主题除非用户确认；mock 数据字段不得超出设计意图的 fields（缺字段问用户）；mock 文件不得放到模块/业务域/全局目录；同一页面内不重复实现两种表格/两种表单；不用手写 `el-table` 替代 `table-unit` 做业务列表。

### 5.4 可选：接口调用方式与 API 工具对接

**触发**：用户明确要求（"生成接口调用 / 对接文档 / api 层 / 导入 Apifox"），或交付收尾时用户选择开启；**默认不执行**。

按 [references/api-generation.md](references/api-generation.md) 执行，要点：

1. 接口清单从设计意图的 fields/interactions **反推**（method/path/请求响应结构），不臆造字段
2. 生成 `src/api/` 调用函数（沿用目标/参考项目的请求层模式）+ TS 类型 + mock 切换点，以及 `docs/api-usage.md`（每接口的用途、签名、参数表、页面调用示例）
3. 用户提供了 API 管理工具时：以 OpenAPI 3.1 为事实源，按工具导入——支持 **Apifox**（MCP/开放 API）、**YApi**（Swagger 通道或 /api/open/ 脚本化）、**PingCode**（知识库页面/Markdown 交付，无原生导入）、**Swagger 工具链**（直接消费 + 规范校验）；任一工具导入不可行则落盘 `openapi.json` 并给手动导入步骤，不阻塞交付

## 6. 浏览器级验证

完整流程见 [references/verification.md](references/verification.md)，要点：

1. **构建级门槛**：`build` 与 `lint`（如有脚本）必须通过，不过不算完成
2. **dev server**：后台启动，确认端口 ready
3. **逐页截图**：Playwright 对每个已实现路由截图（等异步数据渲染完成再截，细则见验证参考文档）；关键页另补交互态截图（tab 切换、弹窗、下拉）
4. **分级对比**（防成本失控，也防"自己生成自己评"的噪声）：
   - **关键页**＝入口/首屏页、含主要交互（表单提交、tab、弹窗）的页、用户圈选时标注重点的页 → 实现截图与基线**并排 Read**，按清单目视检查（布局结构、关键组件存在性、配色风格、文案内容；结构性一致，不是像素级复刻）
   - **长尾页**＝其余页面 → 只验"路由可渲染"（HTTP 200 + 截图留存），不做对比循环；交付时截图照常展示
5. **修复循环（仅关键页）**：不一致 → 修复 → 重截 → 再比，**默认最多 2 轮**；仍不一致的项列入交付时的待确认清单，附对比图说明差异原因
6. **uni-app/Taro**：编译到 H5 端做浏览器验证；**Flutter**：无浏览器验证条件，降级为 `flutter analyze` + `flutter build` 构建级验证并向用户说明降级
7. **深浅主题回归（硬性）**：切换 `themeConfig.isIsDark`，确认页面背景 / 卡片 / 文字 / 表格 / 表单 / 图表全部可读，且图表确实重绘（`ChartUnit` / 自绘图表走各自 `isDark` 分支，不靠 CSS 兜底）
8. **提交前自检**：按 [references/page-delivery.md](references/page-delivery.md) §3 逐条过一遍——import 是否都真实存在、mock 是否标注、全局层是否零改动、lint 是否通过

## 7. 交付

最终回复必须包含（截图用 Read 展示）：

1. **最终页面截图**（修复循环结束后的实现效果）
2. **页面↔路由映射表**与源文件路径
3. **技术栈与规范来源**：用了什么栈、规范摘自哪个参考项目/目标项目
4. **mock 与 TODO**：哪些数据是 mock、请求层待对接点；开启了 §5.4 时附接口清单、`docs/api-usage.md` 与 OpenAPI 产物的位置
5. **待确认清单**：模糊项的占位实现、2 轮修复后仍不一致的差异、建议用户复核的点
6. **git 收尾（目标为远程仓库克隆时）**：按 [references/remote-repos.md](references/remote-repos.md) §5 执行——展示分支与改动摘要，commit/push/建 MR 逐步经用户确认，默认只保持工作区改动并给出建议命令
7. 启动命令（如 `pnpm dev`）

**交付报告落盘**：按方案卡确认的「文档落盘」执行——默认在**页面自己的目录**写 `report.md`（与入口页同级；多页各一份），模板见 [references/page-delivery.md](references/page-delivery.md) §4；项目已有交付文档约定则沿用其文件名与位置；用户不要文档则改在对话内给同结构摘要，不落盘。对话里只回文件路径 + 3~5 行摘要，不把整篇报告贴一遍。

## 8. 边界与异常

| 情况 | 处理 |
|---|---|
| pen CLI 未安装/未登录（方式1） | 给出安装/登录步骤；用户不想装 → 请其用 Pen.app 手动导出 HTML，降级按方式2处理 |
| 原型 HTML 无法起服务渲染（方式2） | 直接读 HTML 源码推断结构；告知用户基线缺失，验证降级为构建级 |
| 目标目录非空但不是前端项目 | 列出现有内容问用户：清空 / 换目录 / 融入；**禁止直接覆盖** |
| 用户圈选页面语法无法识别 | 重新解释语法请用户再选，不要默认 all |
| 生成中想改技术栈 | 停止生成，回到 3.3 重新确认，已生成代码按用户指示保留或丢弃 |
| 现有项目 dev 起不来 / 依赖缺失 | **先如实报告**并问「先修环境，还是先出代码不启动验证」；不顺手改项目来"修" |
| 要引用的图 / 组件 / 工具 / 字段找不到 | 汇成**一张清单**问用户（要文件 / 给路径 / 先用替代）；禁止臆造路径、base64 或外链占位图 |
| 原型外观与既有组件不一致（面包屑/搜索区/表格等） | 保持组件默认外观，不改组件、不加包装类覆盖；差异写进报告 |
| 原型把面包屑画进带背景/描边的容器，或页面里出现了 `breadcrumbList` | `view-breadcrumb` 默认不传 `:list`、不套包装层、不加业务类（如 `net-expose-board`），直接平铺为页面根的第二级元素；仅用户明确要求时才传 `:list` 或改结构 |
| 页面里出现了 `breadcrumbList` 数据/路由拼装代码 | 删掉：面包屑由 `view-breadcrumb` 自取路由，页面不维护该数据 |
| 原型自绘了页面标题栏/顶栏，页面里没有面包屑 | **补齐** `<view-breadcrumb></view-breadcrumb>` 作为页面根第二级元素（硬性，优先级高于原型头部）；原型头部降级为面包屑下方的内容区标题，差异写进报告 |
| 列表页/详情页照原型自绘了搜索区或详情布局 | 改为照项目黄金样例（`comp-risk-detection`）的布局；原型只提供字段与交互，差异写进报告 |
| `search-box` 没有 `form-container` 包裹，或 `form`/`searchAction` 里出现 `name`/`key`/`field`/`options`/`text`/`click` 之类键名 | **直接改**（不询问、不入待确认）：外层补 `<div class="form-container">`，键名统一为 `label`/`type`/`prop`/`placeholder`、`option`（单数）、`mode`/`title`/`type`/`handler`；组件对错键名是静默失效，不会报错 |
| `table-unit` 的 `columns` 用了 `prop`/`label`，或 `cellSlot`/`headerSlot` 不以 `_cell`/`_header` 结尾 | **直接改**：列键改 `dataIndex`/`title`，插槽名补约定后缀；操作列固定 `dataIndex: 'operate'` + `fixed: 'right'` |
| mock 被放进模块目录、业务域目录或 `src/mocks/` | 移到对应业务页面目录；确认哪些只是纯静态字典（跨页共享）再单独处理 |
| 页面或图表写死浅色（`#fff` / `#303133` 等） | **直接改**（不询问、不入待确认）：表面色换 `var(--el-*)`，图表 option 按 `themeConfig.isIsDark` 重算并传 `:is-is-dark`，自绘部分补暗色分支 |
| 需要 `package.json` 之外的依赖 | 说明理由 → 用户同意 → 安装 → 写进报告；不升级既有依赖版本 |
| 用户要求"顺便优化项目"或一次多页 | 只做已圈选范围；顺带改动的建议列清单，经确认后另行执行 |
| 用户不要交付文档 | 改在对话内给同结构摘要，不落盘 |
| dev server 端口冲突 | 自动换端口（`--port 0` 或 +1），交付时说明实际端口 |
| Playwright 不可用 | 依次尝试：环境 playwright skill/MCP → `npx playwright screenshot`（先 `npx playwright install chromium`）→ 降级构建级并明确告知 |
| 私有仓库克隆/推送认证失败 | 检测 glab/gh 登录态、ssh key、https 凭据，给接入指引；用户不想配 → 请其手动克隆到本地后给路径 |
| 目标仓库工作区不干净 | 列出脏文件问用户：等用户处理 / 重新克隆到新目录；禁止把生成改动混进用户未提交的工作 |
| monorepo 前端根不明（多个 package.json 候选） | 连同框架信息列出候选让用户选，不猜 |
| push 被拒（保护分支/无权限） | 不强推；确认在特性分支上，建议建 MR 或联系仓库管理员 |
| 被用于无人值守/后台任务 | 本技能按交互式设计（多轮用户确认是流程的一部分），不得用于无人值守流程；确需批量化时，先与用户逐项确认全部默认值，改用普通代码任务执行 |

## 9. 与其他技能的边界

以下同系列技能为作者的其他作品，**未安装时相关引导自动跳过**，不影响主流程。

- `prototype-designer`（原 pencil-designer）：负责**做设计**（创建/修改 .pen、驱动 Figma/墨刀 MCP 的写侧、导出原型 HTML）。本技能只**读**设计出代码，不写回任何设计工具。用户要改设计时引导其使用 prototype-designer，改完再回来重新生成
- `prototypes-spec`：把原型转**文档**（PRD/功能清单/测试用例）。本技能把原型转**代码**。用户同时要文档和代码时，可先跑 prototypes-spec 出 PRD，再以该 PRD + 原型走本技能方式2
- `requirement-analysis`：需求澄清。本技能 Step 3.2 的待确认项如果太多（>10 条），建议用户先做需求澄清再生成

## 参考文件

| 文件 | 何时读 |
|---|---|
| [references/pen-extraction.md](references/pen-extraction.md) | 输入是 .pen 文件时（Step 1-2） |
| [references/prototype-parsing.md](references/prototype-parsing.md) | 输入是 PRD+HTML 原型时（Step 1-2） |
| [references/figma-extraction.md](references/figma-extraction.md) | 输入是 Figma 链接/token 时（Step 1-2；席位探测→MCP→REST→手动导出降级链） |
| [references/modao-extraction.md](references/modao-extraction.md) | 输入是墨刀产物时（Step 1-2；离线包/生成产物/preview link 三入口） |
| [references/stack-recommendations.md](references/stack-recommendations.md) | 新项目选型推荐时（Step 3.3） |
| [references/reference-projects.md](references/reference-projects.md) | Step 3.3 参考项目询问、Step 4 学习提取 |
| [references/remote-repos.md](references/remote-repos.md) | 目标或参考项目是 GitLab 等远程仓库时（Step 3.3 克隆、Step 4 场景A、Step 7 git 收尾） |
| [references/api-generation.md](references/api-generation.md) | 触发可选接口流程时（Step 5.5：接口反推、调用文档、Apifox/OpenAPI 导入） |
| [references/verification.md](references/verification.md) | Step 6 验证执行时 |
| [references/project-recon.md](references/project-recon.md) | Step 0 / 3.1 勘察目标项目：读什么、摘要模板、环境基线、引用核查 |
| [references/code-discipline.md](references/code-discipline.md) | Step 5 生成时：依赖白名单、样式边界、组件外观纪律、mock 与接口口子、禁止清单 |
| [references/page-delivery.md](references/page-delivery.md) | Step 3.4 方案卡、Step 6 提交前自检、Step 7 交付报告 `report.md` |
