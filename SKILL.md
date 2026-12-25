---
name: prototype-to-frontend
slug: prototype-to-frontend
displayName: prototype-to-frontend
version: 0.13.0
description: >
  从设计原型生成可运行的前端真实代码。两条可衔接路径：Recon 读取目标二开项目前端代码，生成或增量刷新可持久化、
  可判断过期的《项目画像》（技术栈/目录/路由/布局/组件、composable 与二次封装/请求层/状态/样式令牌/命名/黄金样例页）；
  Build 读取有效画像→解析原型→确认轮→《页面方案卡》门禁→生成代码→验证→report.md。画像不存在/过期/用户要求刷新时
  先走 Recon，有效时直接读画像、不重读全仓。支持四种输入：.pen（pen.dev MCP）、PRD+可交互 HTML 原型（含
  prototype-designer 的 #prototype-manifest、墨刀离线包、通用 HTML 原型）、Figma（MCP 优先/REST 兜底，席位限流降级）、
  墨刀产物（离线包/预览链接/MCP 生成产物，走方式2）。生成前确认目标位置、技术栈、代码规范、参考项目与页面范围；
  已有项目沿用画像规范、不因基线改造，新项目无依据时默认 Vite+Vue3+TS（组合式 API、script setup、TS 严格模式）；支持参考项目本地索引/运行时指定、
  GitLab 等远程仓库克隆与特性分支 commit/push/MR（逐步确认）；可选从设计意图反推接口调用方式并生成 OpenAPI，
  对接 Apifox/YApi/PingCode/Swagger；生成后执行 build/lint、dev server、Playwright 截图对比与修复（最多 2 轮）并展示最终截图。
  用户提到二开项目、读懂现有 Vue3 项目、原型转前端、在已有项目里加页面、按项目风格写页面、读取/刷新项目画像、.pen 转代码、
  原型生成代码、根据 PRD 生成页面、HTML 原型变真实项目、设计稿出前端代码、在 GitLab/远程仓库生成或调整前端代码、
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

把设计产物变成能跑的前端工程。只用文件读写、shell、HTTP、向用户提问等标准能力，不依赖特定 Agent 私有 API（工具名随 Agent 而异，用等价提问与文件能力即可）。

## 强规则与正反例（唯一权威表述，正文只引编号）

| # | 强规则 | ✅ 正例 | ❌ 反例 |
|---|---|---|---|
| G1 | 开局先判画像：有效直接 Build 不重读全仓；不存在/过期/要求刷新先 Recon；画像缺失或过期不得写页面代码；用户只要画像时只走 Recon | 画像有效 → 读摘要直接 Build；用户说"只建画像"→ 交付画像路径与摘要即止 | 没读画像就写 `src/views/users/index.vue`；只要画像却顺手生成页面 |
| G2 | Build 中画像过期或缺项 → 停止写入回 Step 0 刷新；画像与当前代码冲突时以当前代码为准 | 发现 `package.json` 新增依赖 → 报"画像过期：依赖变更"→ 增量刷新 → 继续 | 拿旧画像继续写代码，把过期约定当项目规范 |
| G3 | 不臆造：结构来自原型、字段来自 PRD/context，缺失标"待确认"并问；import/素材/路径先核实存在，禁止编路径、base64 或外链占位图 | 缺图标文件 → 汇总一张清单问用户要文件/给路径/先用替代 | 写 `import x from '@/assets/logo.png'` 但文件不存在 |
| G4 | 确认门禁：未确认前不得生成；**业务页面路径与文件名必问**，未确认前不得创建任何文件（含 mock、样式、报告）；画像未记录令牌来源时先出「令牌方案表」确认，未确认不得生成令牌文档 | 给出 `page/xxx-detail.vue` 候选路径让用户拍板；画像无令牌来源 → 截图取样出方案表随确认轮确认 | 按"一般项目都这么放"建 `src/pages/xxx/index.vue`；没确认样式就生成 `tokens.json` |
| G5 | 《页面方案卡》门禁：确认前一行代码不写；确认后偏离（新增依赖、动全局样式、换目录、加页面）先停下说明再继续 | 方案卡列出文件清单/组件映射/mock 字段表/样式落点，确认后才写页面 | 边写边补方案卡，或生成中途擅自加依赖 |
| G6 | 守项目规矩：只用 `package.json` 已声明依赖，新增走「说明理由→用户同意→安装→写报告」且不改既有版本；不动全局样式/主题/布局/入口注册；原型外观与既有封装冲突时保持组件默认外观 | 需要日期库 → 说明现有依赖为何不够 → 同意后安装并写进 `report.md`；面包屑外观不同 → 保持组件默认并报告差异 | 直接 `pnpm add dayjs` 并改 `src/styles/global.scss`；用包装类覆盖既有表格圆角 |
| G7 | 复用优先：既有组件/二次封装/composable/请求封装优先，最后才新建；用法照黄金样例与画像调用样例，不绕过封装；新建写理由与放置路径 | 列表页调用既有 `ProTable` 封装，props 抄黄金样例 | 绕过 `ProTable` 用 `el-table` 手写第二套表格 |
| G8 | 纯页面口径：页面不出现 `fetch`/`axios`/请求封装调用，不新建 api 文件；mock 只放本页、字段对齐原型列，待替换处统一 `// TODO: 接口对接 —— GET /xxx`；接口反推只作待确认提案 | mock 放 `src/views/users/data.ts`，字段与表格列一致并逐处标 TODO | 纯页面在页面里 `axios.get('/api/users')`；把反推提案写成既有 API |
| G9 | 不越界：只做圈选范围；不改无关文件，不顺手"优化"项目 | 发现无关文件 typo → 写进建议清单，不直接改 | 生成页面时顺手重构 `router/index.ts` 的其他路由 |
| G10 | 必须验证：`build`/`lint`（如有）必须通过；dev server 起来并逐页截图；关键页与基线并排 Read 对比、最多 2 轮修复；长尾页只验路由可渲染；Playwright 不可用按降级链处理 | 关键页不一致 → 修复重截再比，2 轮后仍差异写入待确认清单 | 写完代码不跑 build，直接说"已完成" |
| G11 | 交付：最终回复含最终截图、页面↔路由映射、技术栈与规范来源（画像路径/revision）、mock 与 TODO、待确认清单、git 收尾、启动命令；`report.md` 默认写页面目录（用户不要文档则对话给同结构摘要）；交付前增量回写画像 | 回复给截图 + 映射表 + `report.md` 路径 + 3~5 行摘要 | 只说"页面做好了"，不截图、不落 `report.md` |
| G12 | 参考项目只作补充，冲突以目标《项目画像》证据为准；远程参考浅克隆进缓存，同 URL 同 ref 不重复克隆；学完回写索引 `extractedAt`；远程目标仓库先认证检测、完整克隆并默认切特性分支，commit/push/MR 逐步确认，不强推 | push 被拒 → 确认在特性分支并建议建 MR，不强推；同仓参考直接学目标克隆目录 | 把参考项目写法写成目标 `project` 证据；直接 `git push -f` |
| G13 | 环境异常先报告不改项目：dev 起不来先问「先修环境，还是先出代码不启动验证」；目标目录非空但不是前端项目，列内容问用户（清空/换目录/融入），禁止直接覆盖；工作区不干净先问用户 | 目标目录有 `README.md` → 列给用户选择；脏文件列清单问用户处理 | 直接删掉已有文件后初始化脚手架；把生成改动混进用户未提交文件 |
| G14 | 本技能按交互式设计，不得用于无人值守/后台任务；确需批量先逐项确认全部默认值，改用普通代码任务执行；`.pen` 加密禁止 Read/Grep 直读，只能走 pen.dev MCP；OpenDesign 暂不支持，告知导出 HTML 走方式2 | 无人值守请求 → 说明限制并请用户确认默认值后转普通任务；用户给 `design.pen` → 按 `pen-extraction.md` 走 pen MCP | 静默自行决定路径与技术栈后批量生成；用 `Read` 硬读 `.pen` |

## 0. 工作路径与决策分支

### 0.1 开局先判画像（G1、G2）

| 画像状态 | 走向 |
|---|---|
| 存在且有效，用户未要求刷新 | 跳过 Recon，直接读画像进入 Build |
| 不存在 / 过期（命中 [project-profile.md](references/project-profile.md) 过期规则） | 走 Recon：不存在全量勘察、过期增量刷新，完成后进入 Build |
| 用户显式要求刷新/重建 | 走 Recon：刷新按增量，重建按全量；完成后进入 Build |
| 目标尚未确定 | 先按 §3.3 定位；确定后立即回到本分支 |
| 空目录/新项目 | 先确认技术栈与脚手架；在 §5.1 生成默认基线画像再写页面 |
| 用户只要求"读项目/建画像/刷新画像" | 只走 Recon，交付画像路径与摘要，不进入 Build |

### 0.2 两条路径

- **Recon**：Step 0 读取目标项目 → 校验画像/判定过期 → 全量或增量勘察 → 写入《项目画像》→ 给摘要视图；用于画像缺失、过期、要求刷新及"只读项目/建画像"。
- **Build**：读取有效画像（不重读全仓）→ Step 1-7（见 §0.3），可先 Recon 再 Build，也可复用有效画像直接 Build（如"在已有项目里加页面"）。
- **衔接**：Recon 完成直接进 Build Step 1；Build 中画像过期/缺项 → 停止写入、回 Step 0 刷新（G2）。

### 0.3 Step 0-7 与远程仓库

```
Step 0 项目画像 Recon（读取/校验/刷新 + 摘要视图 + 环境基线 + 引用核查）
Step 1 输入识别与路由（.pen / PRD+HTML / Figma / 墨刀）
Step 2 输入解析 → 统一「设计意图」（页面清单/结构/交互/字段 + 基线截图）
Step 3 生成前确认（分级定阵型：页面范围+模糊项 → 技术栈/规范/目标/参考项目/数据口径）
Step 4 参考项目学习（索引或指定仓库 → 规范摘要；学完回 3.4）
Step 3.4《页面方案卡》门禁（用户确认后才进入 Step 5）
Step 5 代码生成（新项目脚手架 or 已有项目融入，按页推进 + 代码纪律）
Step 5.5 [可选] 接口调用方式 + Apifox 等导入 OpenAPI（用户要求时）
Step 6 浏览器级验证（build/lint → dev server → 截图对比 → 修复循环 → 提交前自检）
Step 7 交付（report.md + 页面↔路由映射 + mock/待确认清单 + 最终截图 + 画像回写）
```

目标与参考项目均可为 GitLab 等远程仓库：按 [references/remote-repos.md](references/remote-repos.md) 克隆（参考浅克隆缓存、目标完整克隆、默认切特性分支），之后流程与本地相同；收尾 commit/push/MR 逐步确认（G12）。

## 1. 输入识别与路由

| 情况 | 路由 |
|---|---|
| `.pen` 文件（或"从设计稿/Pen 文件生成代码"） | 方式1，读 [references/pen-extraction.md](references/pen-extraction.md) 后执行 |
| PRD（md）+ HTML 原型（目录或单 html） | 方式2，读 [references/prototype-parsing.md](references/prototype-parsing.md) 后执行 |
| Figma 链接 / token（或"从 Figma 生成"） | 方式3，读 [references/figma-extraction.md](references/figma-extraction.md) 后执行（只读，席位限流先探测） |
| 墨刀产物（离线包 / 预览链接 / MCP 生成产物） | 方式2 墨刀入口，读 [references/modao-extraction.md](references/modao-extraction.md) 后执行 |
| 提到 OpenDesign | **暂不支持（规划中）**：告知导出 HTML 后走方式2；路线图见 README（G14） |
| `.pen` 和 PRD 都有 / 多来源混合 | 视觉与结构以设计工具为准，PRD 只补业务语义与字段，冲突进 `ambiguous` |
| 什么都没给 | 在当前目录及上级找 `*.pen`、`PRD*.md`、原型 HTML 目录；找不到就问用户要路径，不自行假设 |

## 2. 输入解析 → 设计意图

各输入方式产出同一份**设计意图**（内存中间产物，不落盘）：**页面清单**（`name`、`route` 建议路由、`baseline` 基线截图绝对路径、`structure` 布局分区/组件清单/层级、`interactions` 点击/跳转/弹窗/tab/提交、`fields` 字段——严格来自 PRD/context 不臆造）；**全局**（`navigation` 导航图、`shared` 跨页公共组件、`tokens` 主色/辅色/圆角/字体，.pen 有变量用变量否则从截图取样）；**`ambiguous`** 待确认项（每条标级别：数据契约 / 视觉示意）。

解析时同步产出每页**基线截图**：方式1 用 pen MCP `TakeScreenshot`；方式2 用 Playwright 渲染；方式3 用 Figma `get_screenshot` 或 REST images 端点；墨刀 preview link 用 Playwright 渲染。设计意图的 `tokens` 在 Build 时映射到目标项目令牌系统，不直接当成项目全局令牌。

## 3. 项目画像与生成前确认（先分级定阵型，问完即开工）

### 3.0 任务分级

| 级别 | 判定 | 阵型 |
|---|---|---|
| 小任务 | 向**已有项目**融入 ≤2 个页面/局部组件，不动脚手架与全局配置 | 两轮并一轮：解析摘要+页面圈选+数据契约类待确认项一条消息给出，再用一次选择题收齐剩余决策（无歧义时只剩目标位置与路由确认；**画像无令牌文档时令牌方案确认并入该次提问**）；跳过参考项目询问 |
| 增量任务 | 目标项目此前已由本技能生成过（画像/痕迹或用户说"之前生成过"） | 技术栈/规范/参考项目沿用上次已确认结果不重问；只确认本次页面范围与新增待确认项；生成前按 3.1 校验画像与项目当前状态 |
| 标准任务 | 其余（新项目、多页面、首次生成） | 完整两轮（3.2 → 3.3）+ 按 3.1 建立或刷新画像 |

所有级别都保留 3.1 画像校验；有效画像直接读取，不重读全仓；需要勘察时深度按 [references/project-recon.md](references/project-recon.md)（小任务可压到 5-6 个文件）。小任务与增量任务仍属"确认后生成"。

### 3.1 Step 0：项目画像与勘察（写代码前必做，G1）

画像结构、落盘位置、过期判定与增量刷新见 [references/project-profile.md](references/project-profile.md)；读什么、读多深见 [references/project-recon.md](references/project-recon.md)。按序：

1. **先判画像**：按 §0.1 分支。有效 → 读画像取摘要视图，不重新全量勘察；不存在/过期/要求刷新 → Recon。空目录/新项目不在此处硬造画像：先确认技术栈与脚手架，在 §5.1 补做基线画像。
2. **勘察最低集**（仅缺失、过期或补项时）：`package.json`/lockfile/构建配置 → 入口与全局注册 → 路由注册方式 → 目录与命名 → **同类黄金样例页 1-3 个（必读）** → 公共组件/composable 的 props/插槽/签名 → 样式与主题边界 → 数据层现状。
3. **画像落盘**：优先项目已有 AI/文档约定目录；无约定默认 `<frontendRoot>/.ai/project-profile.md`；由本 skill 维护，**不要自动改 `.gitignore`**。同时产出**摘要视图（≤15 行）**随 3.3 或方案卡给用户；每条约定必须有证据路径，默认值与用户决定单独标注。
4. **环境基线**：有 dev 脚本先跑一次记实际端口与地址；起不来**先如实报告**并问"先修环境，还是先出代码不启动验证"，不顺手改项目（G13）。
5. **引用核查**：写 `import` 前确认目标文件真实存在；缺的图/组件/工具/字段汇成**一张清单一次问**（G3）。

红线：画像缺失或过期未刷新、勘察没做完，不出方案卡、不写页面代码；"一般项目都是这么写的"不算勘察结论。用户只要求画像时完成 Recon 即止。

### 3.2 第一轮（文本交互，等待用户回复）

1. **解析摘要**——页面树、每页内容概要（文本/控件/交互数量）
2. **页面清单**（带序号）让用户圈选实现范围，选择语法：`all` 全部；`1,3,5` 序号多选；`2-6` 闭区间；`概述` 页面名；`1,3-5,概述` 混合
3. **待确认项**（`ambiguous`）分两级：**数据契约类**（字段名/类型/必填/枚举值/接口行为/权限）逐条列出请用户补充，没答的按"占位实现 + 记入交付清单"处理，不要编（G3）；**视觉示意类**（间距/文案/图标风格/动效）默认按原型直译，交付时集中标注

用户没圈选前不得进入生成。

### 3.3 第二轮（选择题式提问，一次最多 5 问，问完即开工）

先确定目标位置：用户给仓库地址（GitLab/GitHub/自建 git 远程）时按 [references/remote-repos.md](references/remote-repos.md) 检测认证并完整克隆到本地（默认当前工作目录下、切特性分支），之后按 §0.1 判画像；本地路径直接定位。

- **已有前端项目**：规范结论取画像摘要视图（框架、UI 库、样式方案、状态管理、请求层、命名习惯、设计令牌来源）；有效画像只在证据缺口处补读。**二开项目一律沿用画像现有技术栈，不因默认基线改造**；只有用户明确要求迁移才另作迁移任务确认。画像已记录令牌来源（`design.md`/`variables.css`/`tokens.json` 或自有体系）以画像为准；**未记录任何令牌来源时触发下方令牌方案确认**。
- **空目录/新项目**：读 [references/stack-recommendations.md](references/stack-recommendations.md)；无用户依据时默认 Vite + Vue3 + TypeScript（组合式 API、`<script setup lang="ts">`、TS 严格模式）并标注"默认值"；UI/组件库不预设；新项目选型仅按该文件附录 A。

选择题一次收齐（只问探测不到的；Claude Code/ZCode 用 AskUserQuestion，其他 Agent 用等价选项能力）：

| 问题 | 已有项目时 | 新项目时 |
|---|---|---|
| 目标位置 | 确认"融入 `<path>`（已探测到 X 项目）" | "新建于 `<dir>`？" / 远程仓库（克隆后生成）/ 用户指定 |
| **业务页面路径与文件名** | **必问**：按画像目录/命名约定 + 黄金样例给**具体候选路径**（模块目录、列表页文件名、详情页目录与文件名，如 `page/xxx-detail.vue`） | 同左（同样要问，不能默认 `src/pages/xxx/index.vue`） |
| 技术栈 | "沿用 <画像结果>？"（二开一律沿用；要求迁移另行确认） | 默认 Vite + Vue3 + TS（标"默认值"，TS 严格模式）；仅明确要求或场景/参考依据下选其他栈 |
| 代码规范要点 | 展示画像摘要让用户确认/修正 | 样式方案、状态管理、TS 严格度（无依据给默认值并标注） |
| 参考项目 | 索引清单命中的仓库 / 无 / 用户另给路径 | 同左，新项目参考价值更大；是否沿用参考栈需明确选择 |
| 数据口径 | 纯页面（mock + TODO，不写请求）/ 沿用既有请求层 / 反推接口（§5.4） | 同左（默认纯页面） |

**业务页面路径与文件命名（必问项，G4）**：目标位置只回答"融入哪个工程 / 哪个 views 根"，不等于页面放哪个模块目录、文件叫什么。必须按画像约定 + 黄金样例给出**具体候选路径**（如 `src/views/<模块>/<功能>/` + 列表页 `index.vue` + 详情页 `page/<功能>-add.vue`、`page/<功能>-view.vue`），选项 ① 按建议路径 ② 用户直接给路径/改名 ③ 用户另给模块目录或命名规范；同类页多种命名（`page/detail.vue` 与 `page/xxx-detail.vue` 并存）必须列出两种让用户选；画像没有约定先定向勘察，仍不确定直接问；**用户未确认前不得创建任何文件**。

参考项目按 [references/reference-projects.md](references/reference-projects.md)：先查 `~/.prototype-to-frontend/projects.json` 索引，未命中再问；支持本地路径与远程 URL（浅克隆进缓存，索引记 `remote`/`cachePath`），新仓库学完回写索引。

**令牌方案确认（画像未记录设计令牌来源时必做，G4）**：从基线截图取样产出「令牌方案表」，随 3.3 确认轮确认后才落盘——取样：Read 基线截图取主色（主按钮/品牌强调区 hex）、页面背景、正文与次级文字、卡片圆角观感、字体栈，无截图依据项用 UI 库默认值并标注；示例 `主色 #0f766e（原型主按钮取样）｜背景 #f4f6f8｜正文 #1f2937｜圆角 8px｜字体 PingFang SC 栈`；选项 ① 按取样方案生成（推荐）② 用户提供品牌规范给值替换 ③ 沿用 UI 库默认、不建令牌文档（画像摘要标注"无令牌文档"）；结果写入设计意图 `tokens`，未确认不得生成令牌文档。

**红线**：不得跳过确认直接生成；不得跳过「业务页面路径与文件名」确认；不得连环多轮盘问（按 3.0 阵型问完即开工，生成中小决策按规范摘要拍板并在交付时说明）。

### 3.4 《页面方案卡》门禁（确认前一行代码都不写，G5）

把前几轮结论收成一张卡给用户拍板，模板见 [references/page-delivery.md](references/page-delivery.md) §1。选了参考项目先按 Step 4 学完并合入规范摘要；必含：页面类型与路由、页面清单；**页面文件路径与命名（用户已确认）**；**画像依据**（路径、revision/更新时间、关键约定及证据；默认值与用户决定单列）；新增/改动文件清单（完整路径+作用，含 mock 与报告）；复用的既有组件（实名字）+ **原型元素 → 组件映射**；数据口径与 **mock 字段表**（字段/类型/示例/来源）；样式落点、依赖变更（无 / 包名+用途+安装命令）；文档落盘（`report.md` 写本页目录 / 不写）与待拍板问题。用户确认后才进入 Step 5；确认后需偏离先停下说明（G5）。

## 4. 参考项目学习（G12）

参考项目可为本地路径或 GitLab 等远程仓库 URL（远程按 [references/remote-repos.md](references/remote-repos.md) 场景A 浅克隆进缓存；**与目标仓库同 URL 同 ref 时不重复克隆，直接学习目标克隆目录**）。按 [references/reference-projects.md](references/reference-projects.md) 提取清单（目录结构、路由注册、API 封装、代表性组件写法、样式方案、lint 配置）产出**规范摘要**：已有项目融入时只作补充、冲突以目标画像证据为准，参考写法不能写成目标 `project` 证据；新项目仅在用户明确选择后影响脚手架布局与封装写法；学完回写索引（含 `extractedAt`），回到 3.4 出方案卡。

## 5. 代码生成

### 5.0 代码纪律（完整清单见 [references/code-discipline.md](references/code-discipline.md)）

- **以画像为准**：目录、路由、页面骨架、封装组件（含二次封装）、样式令牌、数据层照画像证据；默认值与用户决定单独标注
- **边界与复用**：依赖/样式/外观守 G6，复用优先守 G7，mock 与接口口子守 G8，不越界守 G9；页面样式只落本页（scoped 优先），颜色优先主题变量、有深浅主题机制时随主题适配
- **Vue3 + TS**：遵循项目 `<script setup>` 风格与命名；`props`/`emits`、接口响应、路由参数显式类型，禁止 `any` 泛滥；缺失字段标 TODO；异步数据需 loading/空态/错误态

### 5.1 新项目：脚手架

用官方脚手架命令建项目（命令清单见 [references/stack-recommendations.md](references/stack-recommendations.md)），不要手写脚手架文件；默认基线 Vite + Vue3 + TS，仅在用户明确选择或场景/参考依据下采用其他栈。然后：① 安装依赖（包管理器优先级 pnpm > yarn > npm）；② 按确认规范或默认基线调整目录结构，不预设无关目录；③ 按 3.3 确认的样式/令牌方案落盘（默认产物名可用 `src/styles/variables.css`、`src/styles/tokens.json`、`docs/design.md`，已有约定沿用；取值以用户确认方案为准）；④ 配置 lint（沿用参考项目规则集，否则框架官方推荐）；⑤ 立即补做 Recon 基线：在确认画像路径生成 `target_type: new` 的《项目画像》（默认值标注来源，脚手架配置为证据），之后按画像写页面。

### 5.2 已有项目：融入（本地已有或远程克隆）

- **先读画像**：按 §0.1 读取有效画像；只按画像证据和本次页面类型补读，不重新全量勘察
- **令牌文档生成（仅当 3.3 确认）**：画像无令牌来源且用户选"按确认方案生成"时，以**新增文件**落盘（沿用项目目录约定，如 `src/styles/` + `docs/`），不改既有主题/样式；用户选"沿用 UI 库默认"则不生成并标注"无令牌文档"；若项目已有内联/散落令牌定义，交付提示"新增令牌文档与既有定义存在重复，建议后续收敛到单一来源"——只提示不代改
- 路由按目标项目既有方式注册（读 router 文件与画像路由证据）；页面/组件放进既有目录，复用已装 UI 库、请求层和二次封装（G6/G7）；公共组件（顶栏/侧栏/表格/搜索区等）先查现成的，有就复用并保持默认外观

### 5.3 按页推进（两种场景通用）

对用户圈选的每个页面：⓪ **读画像相关分区**（同类黄金样例、目录/路由、组件封装、composable、样式/令牌、请求/mock；缺项定向补读并刷新画像，不凭"一般项目"猜）→ ① **组件拆分**（按 `structure` 拆组件树，标注映射到画像封装/UI 库组件还是自写）→ ② **实现页面**（布局照黄金样例 → 组件 → 样式对齐设计意图 tokens 并映射项目令牌系统 → 交互对齐 `interactions`）→ ③ **类型与数据**（`fields` → TS 类型 + 本页 mock 放本页目录，字段与原型/表格列对齐；按 3.3 数据口径决定是否落请求函数，待替换处统一标 TODO）→ ④ **每完成 1-2 页就跑一次 Step 6 验证**。

禁止事项：不删改无关文件；不改既有全局样式/主题除非用户确认；mock 字段不得超出设计意图 `fields`（缺字段问用户）；同一页面不重复实现两种表格/两种表单；不绕过画像中的二次封装，不用底层组件替代项目既有封装（G6–G9）。

### 5.4 可选：接口调用方式与 API 工具对接（Step 5.5）

**触发**：用户明确要求（"生成接口调用 / 对接文档 / api 层 / 导入 Apifox"）或交付收尾时用户选择开启；**默认不执行**。按 [references/api-generation.md](references/api-generation.md)：① 接口清单从设计意图 `fields`/`interactions` **反推**为待确认提案（method/path/请求响应结构），不臆造字段、不伪装成既有 API；② 按画像请求层模式生成 API 调用函数（目录、类型、mock 机制沿用项目；新项目先确认路径与方案）+ TS 类型 + mock 切换点 + `docs/api-usage.md`（每接口用途、签名、参数表、页面调用示例），不新建第二套请求层；③ 用户提供 API 管理工具时以 OpenAPI 3.1 为事实源按工具导入——**Apifox**（MCP/开放 API）、**YApi**（Swagger 通道或 `/api/open/` 脚本化）、**PingCode**（知识库页面/Markdown 交付）、**Swagger 工具链**（直接消费+规范校验）；导入不可行则落盘 `openapi.json` 并给手动导入步骤，不阻塞交付。

## 6. 浏览器级验证（G10）

完整流程见 [references/verification.md](references/verification.md)：① **构建级门槛**：`build` 与 `lint`（如有脚本）必须通过；② **dev server**：后台启动确认端口 ready，端口冲突自动换（`--port 0` 或 +1）并在交付说明；③ **逐页截图**：Playwright 对每个已实现路由截图（等异步数据渲染完成；关键页另补交互态：tab/弹窗/下拉）；④ **分级对比**：**关键页**＝入口/首屏、含主要交互（表单提交/tab/弹窗）、用户标注重点的页 → 实现截图与基线**并排 Read** 目视检查布局结构、关键组件存在性、配色风格、文案内容（结构性一致，非像素复刻）；**长尾页**＝其余页面 → 只验"路由可渲染"（HTTP 200 + 截图留存）；⑤ **修复循环（仅关键页）**：不一致 → 修复 → 重截 → 再比，**默认最多 2 轮**，仍不一致列入待确认清单并附对比图与原因；⑥ **uni-app/Taro** 编译到 H5 验证，**Flutter** 无浏览器条件则降级 `flutter analyze` + `flutter build` 并说明；⑦ **提交前自检**：按 [references/page-delivery.md](references/page-delivery.md) §3 逐条过（路由注册、类型完整、复用封装/composable/请求封装、新依赖、loading/空态/错误态、import、mock、全局层、lint；并用画像证据检查页面路径/路由/封装/令牌/数据落点是否合规、默认值与用户决定是否已标注）。

## 7. 交付（G11）

最终回复必须包含（截图用 Read 展示）：① **最终页面截图**；② **页面↔路由映射表**与源文件路径；③ **技术栈与规范来源**（画像/参考项目；画像路径、revision、本次是否刷新）；④ **mock 与 TODO**（哪些数据 mock、请求层待对接点；开启 §5.4 时附接口清单、`docs/api-usage.md` 与 OpenAPI 产物位置）；⑤ **待确认清单**（模糊项占位实现、2 轮后仍不一致差异、建议复核点）；⑥ **git 收尾**（目标为远程仓库克隆时按 [references/remote-repos.md](references/remote-repos.md) §5：展示分支与改动摘要，commit/push/建 MR 逐步确认，默认只保持工作区改动并给建议命令）；⑦ 启动命令（如 `pnpm dev`）。

**交付报告与画像回写**：按方案卡「文档落盘」默认在**页面自己的目录**写 `report.md`（与入口页同级；多页各一份），模板见 [references/page-delivery.md](references/page-delivery.md) §4；项目已有交付文档约定则沿用；用户不要文档则改在对话内给同结构摘要；对话里只回文件路径 + 3~5 行摘要。交付前按 [references/project-profile.md](references/project-profile.md) §5 增量更新本次新增/变更的页面、路由、样式或数据层约定并确认画像仍有效；画像是否纳入版本库按项目规则决定，不自动改忽略规则。

## 8. 边界与异常

| 情况 | 处理 |
|---|---|
| 画像缺失/过期/要求刷新，或用户只要"读懂项目/建画像/刷新画像"；画像落盘路径多候选/只有 Agent 专属目录/不可写 | 按 §0.1 走 Recon（缺失全量、过期增量、要求按其指定），未刷新前不写页面代码；只要求画像时交付路径与摘要即止，不创建页面/mock/报告（G1/G2）。落盘：唯一约定就用，有歧义先问，默认 `.ai/project-profile.md`，不可写则报告并请用户指定 |
| 依赖、路由/布局结构、设计令牌文档变化或画像超期；画像与当前代码冲突；画像证据不足 | 按 [references/project-profile.md](references/project-profile.md) §4 判过期并增量刷新；冲突以当前代码为准并回 Step 0 刷新（G2）；证据不足先补定向勘察，仍无法确认就问用户，不套用默认基线覆盖 |
| pen CLI 未安装/未登录；原型 HTML 无法起服务渲染 | 给安装/登录步骤或请用户用 Pen.app 手动导出 HTML 走方式2；直接读 HTML 源码推断结构，告知基线缺失并降级构建级验证 |
| 目标目录非空但不是前端项目；工作区不干净；现有项目 dev 起不来/依赖缺失 | 列内容问用户清空/换目录/融入，禁止覆盖；列脏文件问用户等处理或重新克隆，禁止混入未提交文件；dev 起不来先如实报告并问「先修环境，还是先出代码不启动验证」，不改项目（G13） |
| 页面选择语法无法识别；生成中想改技术栈 | 重新解释语法请用户再选，不默认 `all`；停止生成回 3.3 重新确认，已生成代码按用户指示保留或丢弃 |
| 要引用的图/组件/工具/字段找不到；原型外观与既有组件冲突 | 汇成一张清单问用户，禁止臆造路径/base64/外链占位图（G3）；保持组件默认外观，差异写进报告（G6） |
| 用户未确认页面路径/文件名；需要额外依赖；要求"顺便优化" | 停下给候选路径与命名让用户拍板（G4）；按 G6 流程处理新依赖、不改既有版本；只做圈选范围（G9） |
| Playwright 不可用；私有仓库认证失败；monorepo 前端根不明；push 被拒 | 降级链 skill/MCP → `npx playwright screenshot`（先 `npx playwright install chromium`）→ 构建级；查 glab/gh/ssh/https 凭据或请用户手动克隆给路径；列候选让用户选；不强推，建议建 MR（G10/G12） |
| 被用于无人值守/后台任务 | 说明交互式限制；确需批量先逐项确认全部默认值，改用普通代码任务（G14） |

## 9. 与其他技能的边界

以下为作者其他同系列技能，**未安装时相关引导自动跳过**，不影响主流程：`prototype-designer`（原 pencil-designer）负责**做设计**（.pen 创建/修改、Figma/墨刀 MCP 写侧、导出原型 HTML），本技能只**读**设计出代码，用户要改设计时引导其用 prototype-designer 后再回来；`prototypes-spec` 把原型转**文档**（PRD/功能清单/测试用例），同时要文档和代码时可先跑它出 PRD，再以 PRD + 原型走方式2；`requirement-analysis` 做需求澄清，Step 3.2 待确认项 >10 条时建议先做需求澄清再生成。

## 参考文件

| 文件 | 何时读 |
|---|---|
| [references/pen-extraction.md](references/pen-extraction.md) | 输入是 .pen 文件时（Step 1-2） |
| [references/prototype-parsing.md](references/prototype-parsing.md) | 输入是 PRD+HTML 原型时（Step 1-2） |
| [references/figma-extraction.md](references/figma-extraction.md) | 输入是 Figma 链接/token 时（Step 1-2；席位探测→MCP→REST→手动导出降级链） |
| [references/modao-extraction.md](references/modao-extraction.md) | 输入是墨刀产物时（Step 1-2；离线包/生成产物/preview link 三入口） |
| [references/stack-recommendations.md](references/stack-recommendations.md) | 新建项目确认默认基线/非默认栈时（Step 3.3）；含 Vue3+TS 回退工程约定与新项目选型附录 |
| [references/reference-projects.md](references/reference-projects.md) | Step 3.3 参考项目询问、Step 4 学习提取 |
| [references/remote-repos.md](references/remote-repos.md) | 目标或参考项目是 GitLab 等远程仓库时（Step 3.3 克隆、Step 4 场景A、Step 7 git 收尾） |
| [references/api-generation.md](references/api-generation.md) | 触发可选接口流程时（Step 5.5：接口反推、调用文档、Apifox/OpenAPI 导入） |
| [references/verification.md](references/verification.md) | Step 6 验证执行时 |
| [references/project-profile.md](references/project-profile.md) | Step 0 的画像文件结构、落盘位置、过期判定、增量刷新与 Build 读取约定 |
| [references/project-recon.md](references/project-recon.md) | Step 0 Recon：读什么、怎么产出/刷新《项目画像》、摘要视图、环境基线、引用核查 |
| [references/code-discipline.md](references/code-discipline.md) | Step 5 生成时：依赖白名单、样式边界、组件外观纪律、复用优先、Vue3+TS 类型纪律、mock 与接口口子、禁止清单 |
| [references/page-delivery.md](references/page-delivery.md) | Step 3.4 方案卡、Step 6 提交前自检、Step 7 交付报告 `report.md` |
