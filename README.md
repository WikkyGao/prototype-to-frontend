# prototype-to-frontend

从设计原型生成可运行的前端真实代码。遵循 **Agent Skills 开放格式**（`SKILL.md` + frontmatter），可被主流编码 Agent 加载，已在下方兼容性表中列出验证过的技能目录。

**版本**：v0.10.1 · **语言**：中文为主

## 它做什么

四种输入方式，统一产出「设计意图」后生成真实前端工程：

1. **`.pen` 设计文件**（pen.dev）—— 经 pen CLI 的 MCP 读取节点树、交互 context、设计变量，`TakeScreenshot` 出视觉基线
2. **PRD + 可交互 HTML 原型** —— 支持 prototype-designer 导出的三栏原型（优先解析内嵌 `#prototype-manifest` 与 `data-page` / `data-route` / `data-context`）、墨刀离线演示包、Axure 等通用原型目录；Playwright 渲染出基线截图
3. **Figma 文件** —— MCP 读侧优先（`get_metadata`/`get_variable_defs`/`get_design_context`/`get_screenshot`），REST API 兜底；席位限流自动探测降级（只读，不写回）
4. **墨刀（MockingBot）产物** —— 离线演示包 / 预览链接 / MCP 生成产物，均走方式2 通道

## 核心特性

- **先读懂再动手**：写代码前先勘察目标项目（构建配置/入口全局注册/路由方式/目录命名/**同类黄金样例页**/公共组件 props 与插槽/样式边界/数据层现状），产出《项目理解摘要》并对现有项目跑一次环境基线；起不来先报告，不顺手"修项目"
- **先确认再生成**：任务分级（小任务并轮 / 增量任务免重确认 / 标准任务两轮确认）——页面范围、技术栈、代码规范、参考项目、**业务页面路径与文件名**、**数据口径**逐项确认，数据契约类缺口必问、视觉示意类不打断；收口过《页面方案卡》门禁（文件清单 / 原型元素→组件映射 / mock 字段表 / 样式落点 / 依赖变更 / 文档落盘）
- **已有项目融入**：自动探测目标项目的框架/UI 库/路由/请求层/设计令牌文档（`design.md`/`variables.css`/`tokens.json`），沿用其规矩；三件套缺失时**先取样出「令牌方案表」给你确认样式，确认后才生成**（也可选沿用 UI 库默认不建文档）
- **代码纪律**：依赖白名单（只用 `package.json` 已有依赖，新增走三步）、样式边界（不动全局与主题、页面 scoped、主题变量保暗黑）、**组件外观纪律**（原型画的样式与既有封装冲突时保持组件默认）、**面包屑硬性要求**（每个业务页面入口文件的根容器第二级必须是 `view-breadcrumb`，优先级高于原型头部设计，它下面的元素才是主内容；默认不传 `:list`、不套包装层、不加业务类）、**页面类型×保真度**（列表页/详情页布局照黄金样例，图表为主的页面可自由发挥）、**深浅主题适配**（页面与图表必须适配项目主题切换：表面色走 `var(--el-*)`、图表随 `isIsDark` 重算并传 `:is-is-dark`；死规定，默认执行不询问）、**图表专用组件优先**（饼图 `PieChart`、柱/折线/面积 `LineChart`、单系列柱 `barCharts`、水球 `LiquidFillChart`；`ChartUnit` 仅兜底且需写明原因）、**搜索区/表格定式调用**（`search-box` 外层必须包 `form-container`，form 键名只认 `label`/`type`/`prop`/`placeholder`，下拉选项是 `option` 单数，按钮只认 `mode`/`title`/`type`/`handler`；`table-unit` 的 `columns` 只认 `dataIndex`/`title`，操作列 `operate` 走默认插槽，`cellSlot` 以 `_cell` 结尾——错键名静默失效）、**mock 只在业务页面目录**（禁止上浮到模块/业务域/全局 mock 目录）、统一 TODO 口子、禁止清单
- **纯页面（UI-only）口径**：不写任何请求代码，数据来自本页 mock，筛选/分页本地闭环，v2 只换函数内部即可接接口
- **新项目选型推荐**：React+Vite+TS / Vue3+Vite+TS / Next.js / Nuxt / uni-app / Taro / Flutter 按场景推荐，官方脚手架创建
- **参考项目学习**：本地路径或 GitLab 等远程仓库（浅克隆缓存 30 天，索引清单免重读），提取目录结构/请求层/组件写法规范
- **远程目标仓库**：克隆 → 特性分支生成 → 验证通过后经确认 commit/push/建 MR（push/强推红线不可覆盖），monorepo 自动定位前端根
- **浏览器级验证**：build/lint → dev server → Playwright 逐页截图 → 与基线并排目视对比（关键页全对比、长尾页验渲染）→ 最多 2 轮修复循环 → 提交前自检清单
- **交付报告落盘**：默认在页面自己的目录写 `report.md`（变更清单/新增依赖/待对接点/自测结果/缺失项与询问记录），对话里只给路径与摘要；项目已有文档约定则沿用
- **可选接口流程**：从设计意图反推接口清单，生成 api 调用层 + 调用文档 + OpenAPI 3.1（事实源），对接 **Apifox**（MCP/开放 API）、**YApi**（Swagger 通道或 /api/open/ 脚本化）、**PingCode**（知识库页面/Markdown 交付）、**Swagger 工具链**（直接消费 + 规范校验）

## 兼容性

本技能只用标准能力：文件读写、shell 命令（git/npm/npx/pen CLI）、HTTP、向用户提问。不依赖任何特定 Agent 的私有 API；`AskUserQuestion` 等工具名在文中仅作示例，其他 Agent 用等价提问能力即可。

| Agent | 全局（用户级）目录 | 项目级目录 |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Codex CLI | `~/.codex/skills/` | `.codex/skills/` |
| pi | `~/.pi/agent/skills/` | `.agents/skills/` |
| ZCode | `~/.zcode/skills/` 或 `~/.agents/skills/` | `.zcode/skills/` 或 `.agents/skills/` |

> 路径以各 Agent 当前文档为准（Agent Skills 格式已统一，目录约定各家仍有差异）。`~/.agents/skills/` 是 pi 与 ZCode 共同的原生路径，可作跨 Agent 公共落点，其余 Agent 用软链接入。

## 安装

```bash
# 1) 克隆到跨 Agent 公共目录（pi、ZCode 原生识别）
git clone https://github.com/WikkyGao/prototype-to-frontend.git ~/.agents/skills/prototype-to-frontend

# 2) 其他 Agent 软链接入（按上表按需执行）
ln -sfn ~/.agents/skills/prototype-to-frontend ~/.claude/skills/prototype-to-frontend   # Claude Code
ln -sfn ~/.agents/skills/prototype-to-frontend ~/.codex/skills/prototype-to-frontend    # Codex CLI
```

依赖（按需）：Node ≥ 18、Playwright chromium（`npx playwright install chromium`）、pen CLI（方式1 需要）、`glab`/`gh`（远程仓库 MR 需要）。

## 使用示例

```
把我们产品的 PRD.md 和设计导出的原型 prototype-output/ 生成真实前端项目
把 design.pen 转成现有 Vue3 项目里的页面
参考 gitlab.example.com/team/admin 的风格，把这个原型页加到那个仓库
按 PRD 和原型生成前端，接口调用方式也生成一下，我们有 Apifox
```

## 目录结构

```
prototype-to-frontend/
├── SKILL.md                    # 主工作流（Step 0-7）
├── test-prompts.json           # 评估用测试集
└── references/
    ├── pen-extraction.md       # 方式1：.pen → 设计意图
    ├── prototype-parsing.md    # 方式2：PRD+HTML 原型解析
    ├── stack-recommendations.md# 新项目选型推荐
    ├── project-recon.md        # 目标项目勘察：读什么、摘要、环境基线、引用核查
    ├── reference-projects.md   # 参考项目索引与学习提取
    ├── remote-repos.md         # GitLab 等远程仓库支持
    ├── code-discipline.md      # 依赖白名单/样式边界/外观纪律/mock 口子/禁止清单
    ├── page-delivery.md        # 页面方案卡/自检清单/交付报告 report.md
    ├── api-generation.md       # 可选接口流程与 Apifox/OpenAPI
    └── verification.md         # 浏览器级验证与修复循环
```

## 路线图

- **OpenDesign 支持（规划中）** —— 开源 Agent 驱动设计工作区；待明确其产物形态与本技能的分工后评估。当前若有 OpenDesign 产物，可导出 HTML 后走方式2。

## 更新日志

- **v0.11.0（2026-12-03）** — 明确已有项目的业务页面路径确认、深浅主题适配、列表页与详情页的布局基准，以及全局组件的既定用法。`view-breadcrumb` 默认不传 `:list`、不加包裹元素或业务样式类，直接作为页面根容器的第二级子元素。补充图表选型顺序、`search-box` / `table-unit` 参数约定、页面级 mock 存放规则和对应的自检与评估用例。

- **v0.10.1（2026-11-17）** — 用真实 demo 跑通全流程后补两条验证经验：Playwright 不可用时改用系统 Chrome/Edge 无头模式（**必须带 `--virtual-time-budget`**，否则动态 `import()` 的页面会截到整页空白）；截到空白先 `--dump-dom` 判断是时序问题还是页面真坏，再决定要不要"修"；无 Playwright 时交互态验证用「临时自测页 + dump-dom 断言」，验证完删除

- **v0.10.0（2026-11-17）** — 强化"生成前勘察 + 确认门禁 + 代码纪律 + 交付落盘"：新增 `project-recon.md`（读项目清单、同类黄金样例页、《项目理解摘要》、环境基线、引用可用性核查）、`code-discipline.md`（依赖白名单三步、样式边界、**组件外观纪律**、纯页面对接口径与 TODO 口子、禁止清单）、`page-delivery.md`（《页面方案卡》模板、提交前自检清单、`report.md` 模板与落盘规则）；SKILL.md 新增 3.1 勘察、3.4 方案卡门禁、5.0 代码纪律，确认轮新增"数据口径"，边界表补齐环境失败/缺素材/外观冲突/擅自装包等场景，交付由"不落盘"改为"默认写 `report.md`"

- **v0.9.1（2026-10-22）** — 重新发布以同步 skillhub 版本记录，功能同 v0.9.0

- **v0.9.0（2026-10-22）** — `.pen` 读取对齐 pen CLI 0.3.12（`get_app_state()` 无参、`read_skill` 取 schema、execute 带 `description`）；同目录 `tokens.json` / `variables.css` / `design.md` 与 `components.json` 作为令牌、组件补充；方式2 优先解析 prototype-designer 的 `#prototype-manifest` 与 `data-page` / `data-route` / `data-context`，三栏外观识别降为兜底；文档统一使用 prototype-designer 新名。

## 相关技能（作者同系列，可选）

未安装时不影响本技能主流程，相关引导会自动跳过。

- **prototype-designer**（原 pencil-designer）— .pen 设计文件的制作与修改（本技能只读不写设计）
- **prototypes-spec** — 原型转开发文档（PRD/功能清单/测试用例）
- **darwin-skill** — 技能评估与持续优化（本技能经其 8 维度 rubric 评估，full_test 85.8）

## 许可

仅供作者及授权用户使用，未附开源许可证；如需转载或集成请联系作者。
