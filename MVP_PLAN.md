# AI 公寓经营驾驶舱 MVP 可执行开发计划

## Summary

从零搭建一个纯前端管理端 Demo：不接 PMS、不做爬虫、不做管家端、不做多 Agent、不做真实后端。MVP 用内置 mock 数据验证“经营大脑”能力：经营驾驶舱、房态分析、智慧定价、智能预警、自然语言查询、ROI 测算。

技术栈固定为：

- Runtime：Node.js 22 LTS
- 包管理：pnpm
- 构建：Vite + React + TypeScript
- UI：Tailwind CSS + shadcn/ui + Radix UI + lucide-react
- 路由：React Router
- 图表：Apache ECharts + echarts-for-react
- 表格：TanStack Table
- 状态：Zustand
- 表单/校验：React Hook Form + Zod
- 测试：Vitest + React Testing Library + Playwright
- 数据：前端 TypeScript mock 数据 + localStorage 演示状态

## Architecture

整体结构：

```text
Mock Data
  ↓
Domain Services
  ↓
Business Skills
  ↓
Context Builder
  ↓
OpsBrainAgent
  ↓
React Pages / Chat Drawer
```

Agent 定位：

- `OpsBrainAgent` 是平台内部经营分析编排层，不是独立服务。
- 页面可直接调用领域服务渲染基础数据。
- 需要“AI 解读、归因、建议、自然语言问答”时调用 `OpsBrainAgent`。
- MVP 阶段不调用真实 LLM，使用固定 intent 识别 + 模板化经营解释，保证演示稳定。
- 架构预留 LLM 接入，未来只替换 intent router 和 narrative generator，不重写业务 Skill。

建议目录：

```text
src/
  app/
    App.tsx
    router.tsx
    layout/
  data/
    mock-data.ts
    mock-generators.ts
  domain/
    metrics.service.ts
    room.service.ts
    finance.service.ts
    pricing.service.ts
    alert.service.ts
    roi.service.ts
  skills/
    operation-analysis.skill.ts
    finance-analysis.skill.ts
    room-analysis.skill.ts
    pricing.skill.ts
    alert.skill.ts
    roi.skill.ts
    narrative.skill.ts
  agent/
    ops-brain-agent.ts
    skill-registry.ts
    intent.ts
    context-builder.ts
    context-budget.ts
    runtime.ts
    narrative-generator.ts
  pages/
    dashboard/
    rooms/
    pricing/
    alerts/
    roi/
  components/
    charts/
    tables/
    filters/
    chat/
    ui/
  types/
    domain.ts
    agent.ts
  tests/
```

## Data Model

核心类型放在 `src/types/domain.ts`：

```ts
type Store = {
  id: string
  name: string
  city: string
  assetType: 'heavy_asset' | 'light_asset' | 'entrusted'
  targetMonthlyRevenue: number
  targetOccupancyRate: number
}

type Building = {
  id: string
  storeId: string
  name: string
  floorCount: number
}

type Room = {
  id: string
  storeId: string
  buildingId: string
  roomNumber: string
  floor: number
  area: number
  orientation: string
  layout: string
  status: 'occupied' | 'vacant' | 'reserved' | 'dirty' | 'maintenance'
  currentRent: number
  baseRent: number
  vacantDays: number
  availableDate?: string
}

type Tenant = {
  id: string
  name: string
  phone: string
  type: 'personal' | 'enterprise'
}

type Contract = {
  id: string
  storeId: string
  roomId: string
  tenantId: string
  startDate: string
  endDate: string
  monthlyRent: number
  status: 'active' | 'expiring' | 'ended'
}

type Bill = {
  id: string
  storeId: string
  contractId: string
  roomId: string
  amount: number
  paidAmount: number
  dueDate: string
  overdueDays: number
  status: 'paid' | 'pending' | 'overdue' | 'bad_debt'
}

type Transaction = {
  id: string
  storeId: string
  type: 'income' | 'expense'
  category: 'rent' | 'utility' | 'service_fee' | 'labor' | 'repair' | 'marketing' | 'energy' | 'other'
  amount: number
  date: string
}

type WorkOrder = {
  id: string
  storeId: string
  roomId?: string
  type: 'repair' | 'complaint' | 'cleaning'
  status: 'open' | 'processing' | 'completed' | 'overdue'
  priority: 'low' | 'medium' | 'high'
  createdAt: string
}

type Competitor = {
  id: string
  storeId: string
  name: string
  distanceKm: number
  avgRent: number
  promotion?: string
}

type Alert = {
  id: string
  storeId: string
  type: 'occupancy_drop' | 'long_vacancy' | 'contract_expiry' | 'overdue_bill' | 'revenue_gap' | 'workorder_overdue' | 'complaint_rise' | 'competitor_price'
  severity: 'low' | 'medium' | 'high'
  title: string
  impactAmount?: number
  relatedRoomIds?: string[]
  createdAt: string
}

type PricingRecommendation = {
  id: string
  roomId: string
  type: 'increase' | 'decrease' | 'hold' | 'special_offer'
  currentRent: number
  recommendedRent: number
  competitorAvgRent: number
  estimatedMonthlyImpact: number
  reasons: string[]
  status: 'pending' | 'accepted' | 'ignored'
}
```

Mock 数据规模：

- 3 个门店
- 每个门店 2-3 栋楼
- 总房量 500-800 间
- 12 个月经营趋势
- 80+ 合同
- 120+ 账单/流水
- 50+ 工单
- 10 个竞品样本
- 数据固定 seed 生成，刷新不随机漂移

## Agent, LLM Hooks, Context Window

Agent 类型放在 `src/types/agent.ts`：

```ts
type AgentContext = {
  storeId?: string
  buildingId?: string
  roomId?: string
  dateRange?: 'this_month' | 'last_month' | 'last_30_days' | 'last_12_months'
  currentPage?: 'dashboard' | 'rooms' | 'pricing' | 'alerts' | 'roi'
  selectedAlertId?: string
  selectedRoomId?: string
}

type ContextBudget = {
  maxInputTokens: number
  reservedOutputTokens: number
  maxRowsPerTable: number
  maxAlerts: number
  maxRecommendations: number
}

type AgentWorkingContext = {
  userContext: AgentContext
  storeSnapshot?: Record<string, string | number>
  buildingSnapshot?: Record<string, string | number>
  roomSnapshot?: Record<string, string | number>
  financialSnapshot?: Record<string, string | number>
  activeAlerts?: Alert[]
  pricingRecommendations?: PricingRecommendation[]
  recentSkillResults?: SkillResult[]
  budget: ContextBudget
}

type SkillResult = {
  title: string
  summary: string
  metrics?: Array<{ label: string; value: string; delta?: string }>
  rows?: Array<Record<string, string | number>>
  recommendations?: string[]
}

type AgentIntent = {
  name:
    | 'profit_summary'
    | 'store_ranking'
    | 'pricing_recommendation'
    | 'contract_expiry'
    | 'overdue_bills'
    | 'occupancy_drop_analysis'
    | 'revenue_comparison'
    | 'unknown'
  skillNames: string[]
}

type OpsBrainResponse = {
  intent: string
  usedSkills: string[]
  answer: string
  result: SkillResult
}
```

Agent 统一入口：

```ts
opsBrainAgent.ask(question: string, context: AgentContext): OpsBrainResponse
```

Agent 内部流程：

```text
question + AgentContext
  ↓
contextBuilder.build()
  ↓
intentRouter.parse()
  ↓
skillRegistry.run()
  ↓
narrativeGenerator.generate()
  ↓
OpsBrainResponse
```

Context Window 规则：

- `contextBuilder` 每次请求动态组装 `AgentWorkingContext`。
- Context 包含当前门店、楼栋、房间、页面、时间范围、相关预警、定价建议、财务摘要。
- 不把全量房间、账单、工单放进 context，只放摘要和 Top N 异常。
- 默认预算：`maxInputTokens: 6000`、`reservedOutputTokens: 1000`、`maxRowsPerTable: 20`、`maxAlerts: 8`、`maxRecommendations: 10`

LLM 预留接口：

```ts
type IntentRouter = {
  parse(question: string, context: AgentWorkingContext): AgentIntent
}

type NarrativeGenerator = {
  generate(input: {
    question: string
    context: AgentWorkingContext
    intent: AgentIntent
    skillResults: SkillResult[]
  }): string
}

type AgentRuntime = {
  mode: 'mock' | 'llm'
  intentRouter: IntentRouter
  narrativeGenerator: NarrativeGenerator
}
```

MVP 默认：

- `mode = 'mock'`
- `ruleBasedIntentRouter`
- `templateNarrativeGenerator`

未来 LLM：

- `llmIntentRouter`
- `llmNarrativeGenerator`
- LLM 只负责意图理解和表达，不直接访问数据，不替代 Skill 计算。

预留环境变量：

```text
VITE_AGENT_MODE=mock
VITE_LLM_PROVIDER=openai
VITE_LLM_MODEL=gpt-4.1-mini
```

## Pages And Features

实现 5 个路由：

```text
/dashboard
/rooms
/pricing
/alerts
/roi
```

### 经营驾驶舱 `/dashboard`

- 门店切换、时间范围筛选
- KPI：本月收入、支出、GOP、利润率、出租率、RevPAR、剩余库存、30 天到期、逾期账单、超时工单
- ECharts：收入趋势、出租率趋势、收入构成
- 门店排行表
- 智能提醒列表
- 全局聊天抽屉入口
- KPI 和图表直接调 `metricsService`
- “本月经营解读”调 `opsBrainAgent.ask('这个月利润怎么样？', context)`

### 房态与房源分析 `/rooms`

- 房间网格 + 表格视图
- 筛选：门店、楼栋、房态、空置天数、是否即将到期
- 房间详情抽屉：租金、面积、朝向、合同、账单、工单、定价建议
- 异常标记：空置超 15 天、逾期账单、即将到期、维修中
- “AI 诊断”调用 Agent 解释问题和建议动作

### 智慧定价 `/pricing`

- 定价建议表
- 当前租金、建议租金、竞品均价、空置天数、预计月影响
- 建议类型：涨价、降价、维持、特价房
- 推荐理由列表
- `确认` / `忽略` 操作，状态保存在 localStorage

定价规则：

- 空置超过 15 天且高于竞品均价 5%：建议降价 3%-5%
- 出租率高于 95% 且同类房去化快：建议涨价 3%
- 空置超过 30 天：建议特价房
- 价格接近竞品且空置低于 7 天：建议维持

### 智能预警中心 `/alerts`

- 预警列表
- 筛选：严重级别、预警类型、门店
- 预警详情抽屉
- 展示影响金额、影响房间、原因归因、建议动作

预警规则：

- 出租率 30 天下降超过 5 个百分点
- 空置超过 15 天
- 未来 30 天到期合同超过门店房量 10%
- 账单逾期超过 7 天
- 收入低于预算 10%
- 工单超时
- 投诉数量环比上升

### ROI 测算器 `/roi`

- 输入：房间数、平均租金、当前出租率、目标出租率、人员数、当前月收入
- 输出：动态定价增收、空置改善收益、催缴改善收益、人效提升、年化收益、ROI 倍数
- Agent 生成销售演示解释文案

默认测算规则：

- 动态定价收益 = 当前月收入 × 3%-5%
- 空置改善收益 = 房间数 × 平均租金 × 出租率提升
- 催缴改善收益 = 逾期金额 × 20%-35%
- 人效提升 = 人员数 × 3000-5000 元/月
- ROI = 年化收益 / 年化系统成本，系统成本默认 30000 元/月

## UI Design Direction

- 专业、克制、数据密集的经营管理后台
- 不做营销首页，不做大 Hero
- 第一屏直接进入驾驶舱
- 页面背景浅灰，内容区白底，8px 以下圆角
- 主色使用深蓝灰 + 一个绿色/青色行动色
- 风险状态使用红/橙/黄，不做花哨渐变
- 左侧导航 + 顶部门店/时间筛选
- KPI 使用紧凑指标块
- 图表区域减少装饰边框
- 表格支持排序、筛选、状态标签
- 抽屉用于详情，不跳出上下文
- 按钮必须配 lucide 图标
- 聊天框为右侧抽屉，不占主工作区

## Implementation Steps

1. 初始化项目
   - 创建 Vite React TypeScript 项目
   - 配置 Tailwind、shadcn/ui、ESLint、Prettier、Vitest、Playwright
   - 配置路由、全局布局、基础主题变量

2. 建立数据层
   - 定义 domain 类型
   - 写 mock 数据生成器
   - 生成门店、楼栋、房间、合同、账单、流水、工单、竞品、趋势数据
   - 使用固定 seed，保证 Demo 数据稳定

3. 建立领域服务
   - `metricsService` 计算 KPI 和趋势
   - `roomService` 处理房源筛选和详情聚合
   - `financeService` 处理收入、支出、利润、逾期
   - `pricingService` 生成定价建议
   - `alertService` 生成预警
   - `roiService` 计算 ROI

4. 建立 Skill 和 Agent
   - 实现 7 个 Skill
   - 实现 `skillRegistry`
   - 实现 `contextBuilder` 和 `contextBudget`
   - 实现 `ruleBasedIntentRouter`
   - 实现 `templateNarrativeGenerator`
   - 实现 `opsBrainAgent.ask`
   - 预留 `llmIntentRouter` 和 `llmNarrativeGenerator` 接口空壳

5. 实现页面
   - 先做 `/dashboard`
   - 再做 `/rooms`
   - 再做 `/pricing`
   - 再做 `/alerts`
   - 最后做 `/roi` 和全局聊天抽屉

6. 打磨 Demo
   - 设计 3-5 分钟演示路径
   - 优化 mock 数据，让异常、定价、预警都有可讲故事的案例
   - 检查桌面和移动适配
   - 用 Playwright 截图验证主要页面无重叠、无空白、图表正常渲染

## Test Plan

单元测试：

- 出租率、空置率、RevPAR、GOP、利润率
- 空置超期、到期合同、逾期账单、工单超时预警
- 定价规则四类输出：涨价、降价、维持、特价房
- ROI 计算
- Context Builder 能按预算截断 rows/alerts/recommendations
- 自然语言固定问题能命中正确 intent
- Agent 能带着 currentPage、selectedRoomId、selectedAlertId 生成正确上下文

组件测试：

- KPI 卡片渲染
- 房源筛选
- 定价建议状态切换
- 预警筛选
- ROI 表单输入和结果更新
- 聊天抽屉问答结果渲染

E2E 测试：

- `/dashboard` 加载后显示 KPI 和图表
- 从驾驶舱点击预警进入预警详情
- 在房态页筛选空置房并打开房间详情
- 在定价页确认一条建议，刷新后状态保留
- 在聊天框输入“B栋为什么出租率下降？”并得到归因回答
- 在房间详情中问“为什么建议这间房降价？”能使用 selectedRoomId 上下文
- ROI 测算器修改输入后 ROI 更新

## Acceptance Criteria

- `pnpm dev` 可启动本地 Demo
- `pnpm build` 通过
- `pnpm test` 通过
- Playwright 主要路径通过
- 5 个页面均可用
- 7 个默认自然语言问题均可回答
- Agent 有显式 Context Window，并能使用当前页面、门店、楼栋、房间、预警上下文
- LLM 接入点以接口形式预留，但默认不开启
- 定价建议可确认/忽略且刷新保留
- 3-5 分钟 Demo 路径完整顺畅

默认 Demo 路径：

1. 进入驾驶舱，看收入、GOP、出租率和智能提醒
2. 点击“B 栋出租率下降”预警
3. 下钻房态，看到空置超 15 天房间
4. 进入智慧定价，查看降价/特价房建议
5. 在聊天框问“B 栋为什么出租率下降？”
6. 展示 Agent 归因：空置增加、价格高于竞品、投诉上升
7. 打开 ROI 测算器，展示年化收益和 ROI 倍数

## Assumptions

- 当前工作区没有已有应用代码，因此按从零创建项目计划。
- MVP 是销售/融资/客户沟通 Demo，不是生产系统。
- 不接真实 PMS，不写 PMS 爬虫，不做真实 API。
- 不做登录、权限、租户隔离、审计日志、数据库和部署流水线。
- 不调用真实 LLM；Agent 是前端内部 TypeScript 编排模块。
- LLM 未来只替换意图识别和自然语言表达层，业务计算仍由 Skill/Service 负责。
- 后续 Pilot 阶段再把前端 mock 数据替换为后端 API，并把 Agent 升级为服务端能力。
