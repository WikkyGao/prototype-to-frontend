# 方案卡、自检与交付报告

三段固定产物：写代码前的《页面方案卡》（门禁）、提交前的自检清单、交付时的 `report.md`。

## 1. 《页面方案卡》（门禁）

时机：勘察（[project-recon.md](project-recon.md)）+ 两轮确认之后，随 3.4 一并给出。**用户确认前一行代码都不写**；小任务可与确认轮合并成一条消息。

```md
## 页面方案卡：<页面名>

- 页面类型 / 路由：列表页 · /users/list
- 页面类型与布局基准：列表页 → 照 comp-risk-detection（面包屑→搜索区→表格→弹窗抽屉）｜详情页 → dp 外壳｜图表/看板页可沿用原型
- 面包屑：页面根第二级 `<view-breadcrumb></view-breadcrumb>`（硬性，不传 :list / 无包裹层 / 无业务类）
- 页面路径与命名（用户已确认）：模块目录 src/views/users/list/ ｜ 列表页 index.vue ｜ 详情页 page/user-detail.vue
- 新增文件（完整路径 + 作用）：
  - src/views/users/list/index.vue —— 列表入口（筛选 + 表格 + 抽屉）
  - src/views/users/list/components/UserDialog.vue —— 新增/编辑抽屉
  - src/views/users/list/data.ts —— mock（12 行，覆盖 3 页分页）
- 复用组件：面包屑 / 搜索区 / 表格 / 详情外壳（写实际组件名）；**图表按类型写专用组件名**（饼图 PieChart、柱/折线 LineChart、单系列 barCharts、水球 LiquidFillChart；确需 ChartUnit 的写明原因）
- 组件参数定式：`search-box`（外层 `<div class="form-container">`；form 键 `label`/`type`/`prop`/`placeholder`；下拉选项 `option` 单数；searchAction 键 `mode`/`title`/`type`/`plain`/`link`/`size`/`icon`/`iconImage`/`handler`）｜`table-unit`（columns 键 `dataIndex`/`title`/`width`/`fixed`/`cellSlot`；操作列 `operate` + `fixed:'right'`；`cellSlot` 以 `_cell` 结尾）
- 原型元素 → 组件映射：搜索条件区→既有搜索组件｜列表→既有表格｜状态→标签 + 单元格插槽｜行内操作→操作列插槽
- 数据口径：纯页面（mock，标 TODO）/ 沿用请求层 / 反推接口（§5.4）
- 深浅主题：按 `themeConfig.isIsDark` + `var(--el-*)` 适配（图表 option 随主题重算、传 `:is-is-dark`），默认执行、不入待确认
- mock 字段表：| 字段 | 类型 | 示例 | 来源（原型 / PRD / 待确认） |
- 样式落点：页面 scoped（约 40 行）/ 本页 index.scss
- 依赖变更：无 / 包名@版本（用途、安装命令）
- 文档落盘：report.md 写入本页目录（默认）/ 不写（只在对话给摘要）
- 待拍板：① 状态枚举取值 ② 详情页是否需要审批记录 tab
```

用户确认后实现。确认后若需偏离（新增依赖、动全局、换目录、加页面），先停下来说明再继续。

## 2. 原型元素 → 组件映射（三步）

1. **拆结构单元**：把原型拆成 面包屑 / 搜索区 / 操作按钮 / 列表 / 图表 / 表单 / 弹窗 / 详情分区 / 指标卡 等单元
2. **先找既有封装**：项目里有对应组件就用它，用法抄黄金样例（props、插槽、分页参数、事件命名）
3. **没有再自写**：写进方案卡「新增文件」，放本页目录；同一页内不重复实现两种表格/两种表单

冲突裁决：**字段与交互以原型为准；布局按页面类型裁决**——列表页/详情页照项目黄金样例，图表为主的页面可沿用或自由发挥；**组件与外观以项目为准**（见 [code-discipline.md](code-discipline.md) §3.1/§3.2）。

## 3. 提交前自检清单

- [ ] 页面路径与入口文件符合项目约定，且**用户明确确认过**（不是按“一般项目都这么放”自行推断）
- [ ] **页面根第二级是 `<view-breadcrumb></view-breadcrumb>`**（每个业务页面入口文件都必须有；不传 `:list`、无包裹层、无业务类；与原型头部冲突时保留面包屑）
- [ ] 页面类型与布局基准匹配：列表页/详情页照黄金样例（`comp-risk-detection`），图表为主的页面可沿用原型但面包屑不豁免
- [ ] 只用已声明依赖；新增的已写进报告
- [ ] 未改全局样式/主题/布局/入口注册（方案卡确认项除外）
- [ ] 复用了既有组件，用法与黄金样例一致；新组件都在本页目录
- [ ] `search-box`：外层有 `<div class="form-container">`；`form` 键名为 `label`/`type`/`prop`/`placeholder`（无 `name`/`field`），`type` 用 `FormItemType.*`；下拉选项键是 `option`（单数，不是 `options`）；`searchAction` 键名为 `mode`/`title`/`type`/`handler`（无 `text`/`click`），「重置/搜索」未重复配置
- [ ] `table-unit`：`columns` 用 `dataIndex`/`title`（无 `prop`/`label`）；操作列 `{ dataIndex: 'operate', title: '操作', width: 180, fixed: 'right' }` 且由默认插槽 `v-slot="{ record }"` 渲染；`cellSlot` 以 `_cell` 结尾、`headerSlot` 以 `_header` 结尾；序号用 `:isIndex`
- [ ] 列表页：筛选 + 重置 + 分页 + 换页大小本地闭环；分页参数与项目一致
- [ ] `search-box` 的 `prop` 与 `searchParams` 字段逐字一致（重置能真正清空，无残留）
- [ ] 图表/表格用既有封装；图表容器有明确高度
- [ ] 图表按类型用了专用组件（`PieChart` / `InPieChart` / `LineChart` / `barCharts` / `LiquidFillChart`），未默认走 `ChartUnit`；确需 `ChartUnit` 的已在报告说明原因
- [ ] 详情页返回用路由返回；数据来源与方案卡一致
- [ ] 纯页面口径：无任何请求代码；mock 只在本业务页面目录（`<页面>/data.ts` 或页面脚本顶部）并标 TODO；**未出现模块级 / 业务域级 / `src/mocks/` 的 mock 文件**（见 code-discipline §4.1）
- [ ] 深浅主题：表面色全部走 `var(--el-*)`，无硬编码 `#fff` / `#303133`；图表 option 随 `isIsDark` 重算且能重绘（`ChartUnit` 传 `:is-is-dark`）
- [ ] 每个 `import` 都指向真实存在的文件；缺件已问用户并记录
- [ ] 无 `console.log`、无未使用 import、样式 scoped
- [ ] dev server 能起、页面能打开、控制台无报错（能起的前提下）
- [ ] lint/format 通过（项目有脚本时）
- [ ] `report.md` 已按约定落盘（若约定生成）

## 4. 交付报告 `report.md`

规则：

- 位置：**页面自己的目录**（与入口页同级；多页各写一份），不放项目根目录或文档目录
- 仅在方案卡确认「生成」时落盘；用户不要文档 → 对话内给同结构摘要
- 项目已有交付文档约定（文件名/位置/模板）→ 沿用项目约定，不硬套 `report.md`
- `.md` 不参与构建（路由通常只收集 `.vue`/`.tsx`），不影响打包
- 对话里只回：文件路径 + 3~5 行摘要

模板：

```md
# 交付报告：<页面名称>

> 页面路径：<...> | 生成时间：<YYYY-MM-DD> | 数据口径：纯页面 / 对接

## 1. 变更清单

| 文件 | 类型 | 说明 |
|---|---|---|
| src/views/xxx/index.vue | 新增 | 列表入口 |

## 2. 新增依赖

- 无（或：包名@版本 —— 用途；安装命令；影响范围）

## 3. 数据与待对接点

- mock 位置：
- 待对接点：接口用途 / 入参 / 返回字段 / 页面调用处

## 4. 自测结果

- dev / build / lint：
- 访问地址：
- 搜索、分页、增删改、图表：通过情况

## 5. 未完成与风险

- 待确认字段、权限点、缺失素材、外观差异（原型 vs 既有组件）

## 6. 缺失项与询问记录

| 缺什么 | 我问了什么 | 用户答复 | 处理方式 |
|---|---|---|---|

## 7. 下一步建议
```
