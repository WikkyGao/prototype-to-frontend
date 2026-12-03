# 代码纪律（生成时同步遵守）

适用于所有场景。与原型冲突时以**项目既有约定**优先，并在交付时说明差异。

## 1. 依赖白名单

- 只用 `package.json` 已声明的依赖；写 `import` 前先核对包名，不凭记忆
- 禁止：更换 UI 库、引入第二套图表/表格/表单库、重复引入既有能力（再装一个日期库、再包一层请求）
- 需要新依赖时三步走：① 说明现有依赖为何做不到（≤3 行）② 用户同意后安装并写入 `package.json` ③ 交付报告「新增依赖」写明包名、版本、用途、安装命令、影响范围
- 不改既有依赖版本；不执行无差别升级（`npm update` / 全量 `pnpm up`）

## 2. 样式边界

- **不动全局**：全局样式目录、主题/变量文件、布局外壳、入口里的全局注册——一行都不改（用户明确要求时写进方案卡再改）
- **不新增全局覆盖**：不加全局 `:root` 变量、不写通用组件库选择器覆盖、不新增全局样式文件
- 页面样式只落本页：优先页面根组件的 scoped 样式；量大或看板/大屏类再新建**本页目录内**的样式文件并由本页引入
- 颜色/边框/字号优先用主题变量（保证暗黑模式可用），少写死色值；与原型差异大时记入报告
- `:deep()` 只在本页根容器类下、只针对必要内部类，不写全局级影响
- 单位与适配沿用项目既有方案（px/rem/vw 以现有页面为准），不自造第二套

## 2.1 深浅主题适配（死规定，不询问、直接执行）

生成任何页面都必须适配目标项目既有的深浅主题切换，**图表 / 看板 / 大屏类页面是必查重点**。这是生成时的默认动作：**不问用户、不写进「待确认」**；只有项目自身没有主题机制时，才在报告里说明降级原因。

**先读机制，再写样式**（本项目参考）：生成前必读 `src/theme/index.scss`、`src/theme/dark.scss`、`src/theme/app.scss`、`src/stores/themeConfig.ts`，确认：

- 切换开关与状态：`themeConfig.isIsDark`（`src/stores/themeConfig.ts`）
- 生效方式：本项目把 `data-theme="dark"` 写到 `<body>`，`src/theme/dark.scss` 在 `[data-theme='dark']` 下覆盖 `--el-*` 与 `--next-*`
- 可用变量：`--el-bg-color*`、`--el-fill-color*`、`--el-text-color-*`、`--el-border-color*`、`--el-color-primary*`，以及 `--next-*`

**硬规则**：

1. **表面色一律用变量**：背景 / 卡片 / 填充 / 文字 / 边框 / 分隔线用 `var(--el-bg-color)`、`var(--el-fill-color-blank)`、`var(--el-text-color-primary)`、`var(--el-border-color-light)` 等；**禁止硬编码** `#fff`、`#f5f7fa`、`#303133`、`#ebeef5` 这类表面色
2. **品牌色 / 语义色**可用原型取样值（主色、红黄绿），但必须同时给出暗色版本，或改用 `--el-color-*`，保证暗色下对比度可读
3. **图表（重点）**：ECharts option 的 `backgroundColor`、`textStyle.color`、`axisLabel` / `axisLine` / `splitLine` 颜色、`legend.textStyle`、`tooltip.backgroundColor` / `borderColor` / `textStyle`、柱底纹与网格线，都要随 `themeConfig.isIsDark` 变；用 `storeToRefs(useThemeConfig())` + `computed` 让 option 依赖 `isIsDark` 重算，并把 `isIsDark` 传给全局图表组件（本项目 `ChartUnit` 的 `:is-is-dark`，组件内部会 watch 主题变化重绘）
4. **自绘 SVG / Canvas / 大屏**：颜色同样走变量或 `isDark` 分支；浅色大屏的背景渐变、面板底、网格线、图例必须给暗色版本
5. **图片 / 渐变 / 阴影**：白底图需给暗色替换或用 CSS 绘制；`box-shadow` 在黑底会失效，按 `isDark` 调整透明度/颜色
6. **不因"原型只有浅色稿"而跳过**：原型只给浅色时，按 §3.2 的页面类型判断补一套暗色值，并写进报告
7. **自检**：切换 `themeConfig.isIsDark` 后，页面背景 / 卡片 / 表格 / 表单 / 图表全部可读，且图表确实重绘（不是只变了 CSS）

**反例**：卡片上写死 `background:#fff`；图表 option 里 `axisLabel:{ color:'#909399' }` 固定不变；暗色下 tooltip 仍是白底黑字；整层浅色渐变大屏在暗色下刺眼。

## 3. 组件复用与「外观纪律」

- 先查再写：面包屑、搜索区、表格、图表、详情外壳、上传等，项目有封装就必须用封装的，不手写第二套
- 用法照**黄金样例页**抄：props、插槽、事件、分页参数写法与现有页面一致
- **外观纪律**：原型上画的组件样式（背景、边框、圆角、间距、字号）与既有封装默认外观冲突时，**保持组件默认**——不改组件、不加包装类去改它、不写 `:deep` 覆盖；差异写进交付报告，由用户决定是否改全局组件
- 页面私有组件放本页目录，不塞进公共组件目录；确需提升为公共组件 → 先问用户

### 3.1 全局组件的既定用法（不按原型改）

项目全局注册的公共组件有**固定调用姿势**，原型画法只作视觉参考，不照抄结构。已知清单（持续补充）：

#### 3.1.1 `view-breadcrumb`（面包屑）——每个业务页面入口文件的硬性要求（死规矩）

> **优先级最高**：原型若自绘了页面标题栏 / 顶部标题区，面包屑**照样必须有**；原型头部降级为面包屑下方的内容区标题（或直接省去）。**`<view-breadcrumb>` 下面的元素才是该页面的主内容。**

1. **必须有**：每个业务页面入口文件（`index.vue`、`page/*.vue`、看板/大屏的入口页）的根容器，**第二个元素**必须是 `<view-breadcrumb></view-breadcrumb>`；缺它即不合格
2. **默认不传 `:list`**：组件自行按当前路由生成面包屑，页面不准备 `breadcrumbList` 数据，也不 import 路由表去拼
3. **不加包裹元素**：不套 `.breadcrumb-bar` / `.page-header` 之类 div，组件直接作为**页面根容器的第二级子元素**
4. **不加业务样式类**：不给组件加 `net-expose-board` 这类业务/布局类，也不给页面根容器加此类去"配合"面包屑

写法定式（照 `src/views/compliance/comp-risk-detection/index.vue` 抄）：

```vue
<!-- ✅ 正确：页面根（第一级）→ 面包屑（第二级）→ 主内容 -->
<template>
  <div class="table-container">
    <view-breadcrumb></view-breadcrumb>
    <!-- 以下才是页面主内容 -->
    <div class="form-container"><search-box ... /></div>
    <div class="table-box"><table-unit ... /></div>
  </div>
</template>

<!-- ❌ 错误：没有面包屑 / 传 :list / 外包 div / 加业务类 -->
<div class="table-container net-expose-board">
  <div class="breadcrumb-bar">
    <view-breadcrumb :list="breadcrumbList" />
  </div>
</div>
```

> 反例：整页只有原型自绘的 header 而没有 `<view-breadcrumb>`；把面包屑塞进自绘 header 里；用原型顶部标题区"替代"面包屑——都算不合格，交付前自检会拦。

原型上面包屑带容器背景/描边/间距时，按第 3 节的**外观纪律**保持组件默认，差异写进交付报告的「待确认」；确需 `:list` 或不同层级结构，先问用户再动。

#### 3.1.2 图表组件选用优先级（专用组件优先，禁止默认走 ChartUnit）

项目 `src/components/echarts/` 下每种图表都有专用封装。**先按图表类型选专用组件**；`ChartUnit.vue`（通用 option 容器）只作兜底，**不得作为默认选择**。

| 图表形态 | 首选组件 | 关键 props / 用法 |
|---|---|---|
| 饼图 / 环形图 | `PieChart.vue` | `data`（`[{name,value}]`）、`legendLeft`、`title`、颜色配置 |
| 内外双层饼图 / 同心环 | `InPieChart.vue` | `inData` / `outData` / `outLegendData` |
| 柱状图 / 折线图 / 面积图 / 堆叠柱 / 多系列混合 | `LineChart.vue` | `xData` + `series:[{ name, type:'line'\|'bar', data, color, stack, barWidth, smooth, areaStyle, borderRadius }]`；支持渐变 `gradient:#a,#b,vertical` |
| 单系列简单柱状 | `barCharts.vue` | `xData` / `yData` / `seriesName` / `barColor` / `barWidth` |
| 水球 / 液位图 | `LiquidFillChart.vue` | `option` / `autoUpdate` / `updateInterval` |
| 上述都表达不了的复杂图（极坐标、漏斗、双轴组合、自定义系列） | `ChartUnit.vue` | `option`（EChartsOption）；**必须在方案卡与交付报告里写明"为何不用专用组件"** |

规则：

1. **先查表再写**：饼图用 `PieChart`、柱/折线/面积/堆叠用 `LineChart`、水球用 `LiquidFillChart`；不允许"图省事一律 `ChartUnit` + 手写 option"
2. 专用组件不支持的细节优先用其既有 props 解决；确实不够时，先"专用组件 + 少量扩展"，仍不行才降级 `ChartUnit`，并写清原因
3. **深浅主题**：组件支持 `isIsDark` 就传；option / 专用组件内的坐标轴、网格、图例、tooltip 颜色仍按 §2.1 随主题重算
4. 高度：组件都要显式给 `height`（`height="100%"` 时父容器必须有确定高度），沿用既有页面写法
5. **反例**：饼图用 `ChartUnit` + `type:'pie'` 手写 option；柱状图用 `ChartUnit` + 手写坐标轴；同一页里同类图表出现两套实现

#### 3.1.3 `search-box`（搜索区 + 顶部操作按钮）——参数键名是死格式，不许换词

组件源码：`src/components/searchBox/index.vue`，类型：`src/components/searchBox/types.ts`。**参数结构、键名、枚举都按定式写**，换一个词（`name`/`options`/`text`/`click`…）组件就渲染不出来，且没有任何报错提示。

**① 外层必须包一层 `<div class="form-container">`**：`.form-container` 是项目布局约定（搜索区与按钮区两端对齐），漏掉会导致布局错位。

```vue
<!-- ✅ 正确 -->
<div class="form-container">
  <search-box
    v-model="searchParams"
    :data="searchParams"
    :form="searchFormItems"
    :searchAction="searchAction"
    :title="'合规风险清单列表'"
    @search="handleSearch"
    @reset="handleReset"
  />
</div>

<!-- ❌ 直接放 search-box，没有 form-container 包裹 -->
<search-box :data="searchParams" :form="searchFormItems" />
```

**② `form` 数组元素只认这四个键**（其余为可选项）：`label`（标签文字）、`type`（`FormItemType` 枚举）、`prop`（数据字段名）、`placeholder`（占位提示）。

```ts
import { FormItemType } from '@/components/searchBox/types'

const searchFormItems = computed(() => [
  {
    label: '风险编号',
    type: FormItemType.INPUT,
    prop: 'risk_no',
    placeholder: '请输入风险编号'
  },
  {
    label: '风险名称',
    type: FormItemType.INPUT,
    prop: 'risk_name',
    placeholder: '请输入风险名称'
  },
  {
    label: '风险等级',
    type: FormItemType.SELECT,
    prop: 'level',
    placeholder: '请选择风险等级',
    clearable: true,
    option: [
      { label: '高风险', value: 2 },
      { label: '中风险', value: 1 },
      { label: '低风险', value: 0 }
    ]
  }
])
```

- **不许出现的别名**：`name` / `key` / `field` / `labelName` / `title`（表单项的 `title` 无效，必须是 `label`）/ `items` / `formItems`。
- **`type` 必须用 `FormItemType.*`**（`INPUT` / `SELECT` / `DATE` / `DATE_RANGE` / `MONTH_RANGE` / `TIME_RANGE` / `DATE_TIME` / `DATE_TIME_RANGE` / `WEEK` / `CASCADER` / `NUMBER_RANGE` / `SELECT_RANGE` / `RADIO_GROUP` / `CHECKBOX_GROUP`），禁止写字符串 `'input'`、`'select'`、`'date'`。
- **下拉选项的键是 `option`，单数，没有 s**：`option: [{ label, value, disabled? }]`；`SELECT_RANGE` 传二维 `option: [[左选项], [右选项]]`；`CASCADER` 的选项同样用 `option`（树形数组）。
- **`prop` 必须与 `searchParams` 的字段名逐字一致**——搜索取值、重置清空、筛选项抽屉都按 `prop` 走；漏声明或写错，重置后该字段会残留。
- 可选键：`clearable`、`multiple`、`width`、`msg`、`suffix`、`startProp`/`endProp`（范围拆字段）、`onChange`、`remoteMethod`、`dateType`、`weekOffset` 等，按 `types.ts` 的 `FormItemConfig` 写。

**③ `searchAction` 按钮数组的键也是定死的**：`mode` / `title` / `type` / `handler` 必填，`link` / `plain` / `size` / `icon` / `iconImage` / `disabled` / `loading` 可选；下拉按钮再加 `dropdownItems`。

```ts
import { ButtonTypeEnum, ButtonSizeEnum, type ButtonConfig } from '@/components/searchBox/types'
import pilaingchuli from '@/assets/icon_batch-handle.png'

const searchAction = reactive<ButtonConfig[]>([
  {
    mode: 'normal',
    title: '新增',
    link: true,
    type: ButtonTypeEnum.PRIMARY,
    plain: true,
    size: ButtonSizeEnum.DEFAULT,
    icon: 'CirclePlus',
    handler: openAddDialog
  },
  {
    mode: 'normal',
    title: '资产管理',
    link: true,
    type: ButtonTypeEnum.PRIMARY,
    plain: true,
    size: ButtonSizeEnum.DEFAULT,
    iconImage: pilaingchuli,
    handler: () => {
      showAssetDialog.value = true
    }
  }
])
```

- **不许出现的别名**：`text` / `label` / `name` / `btnType` / `click` / `onClick` / `callback`。点击事件固定叫 `handler`；按钮文字固定叫 `title`。
- `type` 用 `ButtonTypeEnum`（`PRIMARY` / `SUCCESS` / `WARNING` / `DANGER` / `INFO`），`size` 用 `ButtonSizeEnum`（`LARGE` / `DEFAULT` / `SMALL`），不写裸字符串。
- 图标二选一：Element Plus 图标名 → `icon: 'CirclePlus'`（字符串）；自定义图片 → `iconImage: <import 进来的静态资源>`（不用 base64、不用外链）。
- 固定「重置 / 搜索」按钮由组件自带，**不要在 `searchAction` 里再配一遍**，也不要在插槽里重复放。

**④ 事件与数据**：`@search` 拿到的是按 `prop` 过滤后的对象（直接作为查询参数用）；`@reset` 拿到清空后的 `props.data`。别绕开 `search-box` 手写 `el-form` + `el-input` 拼搜索区。

#### 3.1.4 `table-unit`（列表表格 + 分页）——列配置只认 `dataIndex` / `title`

组件源码：`src/components/tableUnit/index.vue`，类型：`src/components/tableUnit/types.ts`。

**① `columns` 用 `ref<any>` 数组，每列固定键**：`dataIndex`（对应行数据字段名）、`title`（列头展示名），可选 `width`、`fixed`、`align`、`cellSlot`、`headerSlot`、`hidden`、`isLink`、`isTag`、`isTagClick`、`formatter`。

```ts
const columns = ref<any>([
  { dataIndex: 'risk_no', title: '风险编号', width: 180 },
  { dataIndex: 'risk_name', title: '风险名称', width: 180 },
  { dataIndex: 'level_label', title: '风险等级', width: 180 },
  { dataIndex: 'asset_name', title: '资产大类', width: 180 },
  { dataIndex: 'sub_asset_name', title: '资产子类', width: 180 },
  { dataIndex: 'vuln_name', title: '脆弱性', width: 150 },
  { dataIndex: 'measure_list', title: '控制措施', width: 300, cellSlot: 'measure_list_cell' },
  { dataIndex: 'tag', title: '标签' },
  { dataIndex: 'operate', title: '操作', width: 180, fixed: 'right' }
])
```

- **字段名固定是 `dataIndex`，列名固定是 `title`**；`prop` / `label` / `field` / `header` / `key` 都是错的（那是 `el-table-column` 的写法，本组件不认）。
- `cellSlot` **必须以 `_cell` 结尾**，`headerSlot` **必须以 `_header` 结尾**（`types.ts` 里有模板字面量类型约束）；写了 `cellSlot: 'measureList'` 这类名字，插槽不会生效，单元格会退回默认文本。
- 操作列固定 `dataIndex: 'operate'`，放最后并 `fixed: 'right'`；组件识别到 `operate` 后渲染**默认插槽**：

```vue
<table-unit :columns="columns" :list="tableData" :total="total"
  :currentPage="params.page" :pageSize="params.limit"
  :isSelection="true" :isIndex="true"
  @handleSelectionChange="handleSelectionChange"
  @handleSizeChange="handleSizeChange"
  @handleCurrentChange="handleCurrentChange">
  <!-- operate 列的默认插槽：record.row / record.$index -->
  <template v-slot="{ record }">
    <el-button type="primary" size="small" link @click="handleView(record)">查看</el-button>
    <el-button type="danger" size="small" link @click="handleDelete(record)">删除</el-button>
  </template>

  <!-- cellSlot 声明的自定义单元格 -->
  <template #measure_list_cell="{ row }">
    <el-tag v-for="(item, index) in row.measure_list" :key="index" size="small">{{ item.measure_name }}</el-tag>
  </template>
</table-unit>
```

- 序号列用 `:isIndex="true"`，**不要**在 `columns` 里手写 `{ dataIndex: 'index', title: '序号' }`；多选列用 `:isSelection="true"` + `@handleSelectionChange`。
- 分页：`total` / `currentPage` / `pageSize`（可选 `pageSizes`）+ `@handleSizeChange` / `@handleCurrentChange`；`tableData` 只放当前页数据，分页参数名与项目一致（`params.page` / `params.limit`）。
- 行内跳转/标签色：优先用列配置的 `isLink`（配 `@linkFun`）、`isTag` / `isTagClick`（配 `@changeFun`）、`formatter`，不要为一个状态标签就把整列改写成插槽。
- 业务列表**一律用 `table-unit`**，不手写 `el-table` 当列表页；只有详情页里的只读明细表、弹窗里的小预览表才允许直接用 `el-table`（照黄金样例）。

### 3.2 页面类型 × 原型保真度（生成前先判类型，再定布局基准）

原型不是逐像素复刻的合同。先判断页面类型，再决定"照原型到什么程度"：

| 页面类型 | 原型保真度 | 布局基准 |
|---|---|---|
| **列表页**（搜索 + 表格 + 分页 + 行操作 / 抽屉弹窗） | 结构、字段、交互照原型；**布局照项目黄金样例** | `src/views/compliance/comp-risk-detection/index.vue`：面包屑 → 搜索区 → 表格（含分页）→ 弹窗/抽屉 |
| **详情页**（查看 / 新增 / 编辑） | 字段、分区、交互照原型；**布局照项目详情页外壳** | 同目录 `page/comprisk-detail.vue`、`comp-assess-management/issue-management/page/detail.vue`：面包屑 → `dp` 详情外壳 → `dl.dl-container-position` 分区 |
| **图表为主**（看板 / 大屏 / 报表） | **图表形态与布局比例可自由发挥**（用项目 ECharts 全局组件与既有卡片样式） | 可沿用原型版式，也可按数据表达需要重排 |

- 拿不准时在《页面方案卡》写明："本页按 <类型> 处理，布局基准 = <样例文件>"，让用户确认。
- **无论哪种类型，面包屑硬性要求（§3.1.1）与全局组件纪律都不豁免。**

## 4. 数据：mock 与「将来能一键接上」的缝

先明确本次的**数据口径**（在方案卡确认）：

| 口径 | 做法 | 适用 |
|---|---|---|
| 纯页面（UI-only） | 不写任何请求代码；数据来自本页 mock；未来要替换的位置统一标 TODO | 接口未定 / 先看效果 / 本次只做 UI |
| 沿用既有请求层 | 按项目封装写调用，mock 开关沿用项目既有机制 | 接口已可用 |
| 反推接口（可选 §5.4） | 从 fields/interactions 反推清单 → api 层 + 调用文档 + OpenAPI | 用户明确要求 |

**纯页面口径的硬规则**：

- 页面里不出现 `fetch` / `axios` / 请求封装调用，不 import 请求层，不新建 api 文件，不改请求封装
- mock 跟页面走：只放本页目录；字段名与原型/表格列一一对应；不为"像接口"编造 `code`/`data`/`total` 外壳
- 小数据写页面脚本顶部，大数据单独放本页 `data.ts`（文件名固定，不叫 `mock.ts`，也不放全局 mock 目录）；已弃用的 mock 目录不新增、不修改、不 import、不当模板
- **mock 不上浮**：只放在具体业务页面目录，模块目录 / 业务域目录 / 全局 mock 目录一律不放（见 §4.1）
- 本地闭环：筛选 → 重置 → 分页 → 换页大小 都基于本地数组重新计算，不用假延时冒充请求
- 每处待替换位置统一注释：`// TODO: 接口对接 —— GET /xxx`
- 导出/导入/下载/上传等真实能力只做 UI：点击提示「待接入」，写进报告

### 4.1 mock 只能落在「业务页面目录」，**禁止上浮到模块目录**

判定标准只有一条：**这个文件是不是服务于某一个具体页面**。是 → 放该页面文件夹；不确定属于哪页 → 说明它其实该拆到各页。

```
src/views/<业务域>/<模块>/<页面>/data.ts            ✅ 页面私有 mock（列表页所在目录）
src/views/<业务域>/<模块>/<页面>/index.vue          ✅ 小数据直接写页面脚本顶部
src/views/<业务域>/<模块>/<页面>/page/detail.vue    ✅ 详情页复用同目录 data.ts

src/views/<业务域>/<模块>/data.ts                   ❌ 模块级 mock（禁止）
src/views/<业务域>/data.ts                          ❌ 业务域级（禁止）
src/mocks/**.ts                                     ❌ 全局 mock 目录（禁止新增）
```

为什么是死规定：

1. **生成单位可能是一整个模块的原型**——一次给 6 个页面时，模块目录下只能有一份 `data.ts`，多页会互相覆盖字段、串数据，回归时很难定位
2. **页面可独立复制/删除/迁移**——mock 跟着页面走，删一页不会牵连其他页；模块级 mock 会让「删掉这个页面」变成「还要清理模块文件夹」
3. **多页字段本就不同**——列表页 mock 是行数据，详情页 mock 是对象，看板页 mock 是聚合数组；硬塞进一份文件必然出现同名不同结构

落地要求：

- 每个 mock 文件顶部写清来源与去向：`本模块 mock（纯页面阶段）` + `// TODO: 接口对接 —— GET /xxx`
- 一个页面一套数据结构，页面目录内的 `components/*` 用到的 mock 也由该页目录提供，不反向 import 模块级文件
- 只有**跨页共享的字典/枚举选项**（如状态码表）才允许放模块或公共常量目录，且必须是纯静态映射，不含列表行数据
- 交付报告「数据与待对接点」逐页写明 mock 位置（精确到文件）与 TODO 口子

**对接口径的硬规则**：

- 函数签名一次定死（列表/详情/增删改各一个）；v1 用 mock 实现，v2 只换函数内部
- 报告列「待对接点」：接口用途、入参、返回字段、页面调用处

## 5. 禁止清单（违反任一条即不合格）

1. 改全局样式 / 主题 / 布局 / 入口注册（未在方案卡确认）
2. 新增全局组件、全局指令、全局状态、全局工具方法（未确认）
3. 用 `package.json` 之外的依赖；不打报告就装包；升级既有依赖版本
4. 自造表格/搜索/图表封装，或用 UI 库之外的图表库
5. 按原型改既有封装的默认外观
6. 臆造 import 路径、图片文件名，用 base64/外链占位图冒充素材
7. 自行决定页面路径；自行臆造字段名
8. 把大段假数据当成品交付；mock 未标注 TODO、未列进报告
9. 一次生成多个不相关页面、顺手"优化"项目，或改动与本任务无关的文件
10. 纯页面口径下发请求、新建 api 文件
11. 留 `console.log`、未使用 import、`any` 满地跑
12. 页面或图表写死浅色表面色（`#fff` / `#303133` 等）而未适配深浅主题（见 §2.1，死规定）
13. 图表能用专用组件（`PieChart` / `LineChart` / `barCharts` / `InPieChart` / `LiquidFillChart`）却直接 `ChartUnit` + 手写 option（见 §3.1.2）
14. `search-box` 没有 `<div class="form-container">` 包裹；`form` 里把 `label`/`type`/`prop` 写成 `name`/`key`/`field`，下拉选项写成 `options`（见 §3.1.3）
15. `searchAction` 用 `text`/`label`/`click`/`onClick` 代替 `title`/`handler`，或把「重置/搜索」再配一遍（见 §3.1.3）
16. `table-unit` 的 `columns` 用 `prop`/`label` 代替 `dataIndex`/`title`；`cellSlot` 不以 `_cell` 结尾；手写 `el-table` 当业务列表（见 §3.1.4）
17. mock 放到模块/业务域/全局 mock 目录，而不是具体业务页面目录（见 §4.1）
