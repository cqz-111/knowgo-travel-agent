# 知行旅行助手 · KnowGo Travel Agent

多步骤行程规划 Agent：把「帮我安排行程」变成一份可交付的完整方案。
用确定性流程保证事实准确，用并行编排压缩等待时间，用自动确认通道消除重复交互。

> 🎮 **在线交互演示（点开即玩，无需后端）**：[cqz-111.github.io/knowgo-travel-agent](https://cqz-111.github.io/knowgo-travel-agent/)
> 完整产品文档见 [docs/PRD.md](docs/PRD.md) — 含目标用户、五层指标体系、竞品分析与待验证假设
> 竞品分析与用户研究方案见 [docs/competitive-analysis.md](docs/competitive-analysis.md)
> 交互原型见 [docs/prototype.html](docs/prototype.html) — 7 步状态机、快速通道、界面原型、住宿晚数算法（可点击、可拖动）
> 架构总览图见 [docs/architecture.svg](docs/architecture.svg)

---

## 为什么做这个

自由行用户规划一次行程平均要在 4–5 个 App 之间来回切换（12306 查票、携程查酒店、小红书看攻略），
耗时 2–3 小时。通用聊天 AI 能整合信息，但会**编造车次与时刻**——
而这类错误用户要到车站才会发现，损失已经发生且不可挽回。

所以本项目的设计优先级是：**准确性 > 速度 > 交互轮次**。

## 核心设计

### 1. 状态机驱动，而非让模型自由规划

将模糊需求拆解为 7 步确定性流程，由 `current_step` 状态机驱动。
理由：自由规划会导致流程跳步与漏项（例如跳过住宿直接出方案），确定性流程可以在每一步校验前置依赖。

### 2. 什么时候不该用大模型

这是本项目最重要的一条成本原则。

| 请求类型 | 处理方式 | LLM 开销 |
| --- | --- | --- |
| 单点查询（「北京到上海明天几点有车」） | 规则门禁直接拦截 → 调用单一工具 | 零 |
| 信息不全的行程规划 | 进入 7 步流程，LLM 负责结构化抽取与方案生成 | 正常 |
| 闲聊 / 越界请求 | 模板回复 | 零 |

规则层将意图词表收口为统一快照，避免词表漂移导致门禁失效；
LLM 层用结构化输出做强类型路由，**路由回归 13/13 通过**。

### 3. 上下文治理：消除「看起来对、实际错」

12306 类接口单次返回约 **4.5 万字**原始数据，远超模型有效注意力范围。
实测在长上下文下模型开始编造车次与时刻。

解法：制定工具输出裁剪规范，只保留车次、时刻、价格、席别等 **12 行**决策字段。
编造问题消除，同时输入 token 显著下降。

> 为什么不是加大上下文窗口：更大窗口意味着更高成本与更长延迟，且不解决注意力分散问题。
> 裁剪是从源头消除风险。

### 4. 降级原则：单点故障不拖垮全链路

9 个数据源按服务隔离加载。任一服务不可用时，仅该模块置灰并在方案中标注「暂不可用」，
其余流程继续；服务恢复后自动重建连接。

取舍：选择降级而非整体失败，因为一个住宿数据源挂掉不应导致用户连交通方案都拿不到。
代价是需要在 UI 上明确标注缺失项，不能让用户误以为方案是完整的。

### 5. 自动确认快速通道

7 步流程若每步都要用户确认，交互轮次过高，用户会中途放弃。

设计两层门禁判断「信息是否已齐备」。若齐备，走快速通道：

```
并行收集 → 代码打分 → 单次 LLM 生成 → 代码算预算
```

**为什么这样切分**：把可确定性计算的部分（候选排序、预算求和）交给代码，
把需要语言能力的部分（方案描述）交给 LLM。既压缩了调用次数，也避免了模型做算术出错。

## 实测效果

| 指标 | 优化前 | 优化后 | 说明 |
| --- | --- | --- | --- |
| 端到端方案生成耗时 | 2 分 31 秒 | 58 秒 | **-62%** |
| 用户主动确认轮次 | 7 轮 | ≤ 2 轮 | 自动确认通道生效后 |
| 方案达标率（DeepEval 裁判） | 67% | 100% | 线上异步质检 |
| 多段交通查询耗时（3 段） | 12 秒 | 4 秒 | 串行改 `asyncio.gather` 并行 |
| 重复查询响应 | 3.2 秒 | 8 毫秒 | 会话分桶缓存命中 |
| LLM 调用次数与 token 消耗 | — | -40% | 对比逐步确认方案，1000 次规划测算 |
| 事实性错误率（编造车次/时刻） | 存在 | 0 | 工具输出裁剪 + 门禁保证 |
| 单数据源故障时整体可用性 | 不可用 | 保持可用 | 降级而非整体失败 |

## 架构

```
knowgo-travel-agent/
├── backend/                     FastAPI + LangGraph 服务端
│   ├── app/
│   │   ├── agents/
│   │   │   ├── handoffs/       步骤配置与 Agent 定义
│   │   │   └── routers/        意图路由（规则层 + LLM 层）
│   │   ├── capabilities/       四类多段行程能力
│   │   │   ├── train_multi_segment/
│   │   │   ├── flight_multi_segment/
│   │   │   ├── hotel_multi_segment/
│   │   │   └── driving_multi_segment/
│   │   ├── mcp_core/           MCP 客户端管理与自建 Server
│   │   │   └── servers/        search_server / weather_server
│   │   ├── services/           业务服务（快速通道、质检、渲染、压缩…）
│   │   ├── tools/              工具定义、MCP 解析器、状态转移、回滚
│   │   ├── api/v1/             REST 接口
│   │   └── core/               Checkpointer、Store、指标、统一响应
│   ├── evaluation/             DeepEval 评测（router / itinerary）
│   ├── tests/
│   │   ├── fixtures/mcp_samples/   6 个 MCP 工具的真实返回样本
│   │   └── offline/                离线回放（fake_llm）
│   └── init.sql                数据库初始化
├── frontend/                   Next.js 16 + React 19 + Redux Toolkit
│   ├── app/                    路由页面
│   ├── components/
│   │   ├── chat/               对话主区、输入框、行程表单、地图、方案弹窗
│   │   ├── skills/             四类多段行程的交互卡片
│   │   ├── sidebar/            会话列表
│   │   └── auth/               登录注册
│   ├── lib/                    API 客户端、持久化、类型
│   └── store/                  Redux slices
└── docs/
    ├── PRD.md                  产品需求文档
    ├── PRD.pdf                 同上（排版版）
    ├── competitive-analysis.md 竞品分析与用户研究方案
    ├── architecture.svg        架构总览图
    └── prototype.html          交互原型（状态机 / 快速通道 / 界面原型 / 晚数算法）
```

![架构总览](docs/architecture.svg)

> 想看每一步由谁驱动、写了哪些状态、哪些环节由代码接管，打开 [docs/prototype.html](docs/prototype.html)：
> 状态机 7 步可逐个点击，快速通道有分工对比，界面原型有 6 屏可切换，住宿晚数算法可拖动天数实时计算。

### 技术栈

**后端**：Python 3.13 · FastAPI · LangGraph 1.0 · LangChain · FastMCP · PostgreSQL（Checkpointer + Store）· Redis · SQLAlchemy · DeepEval · Prometheus

**前端**：Next.js 16 · React 19 · TypeScript · Tailwind CSS · Redux Toolkit

**数据源**（MCP 协议接入，9 个）：12306 车票、飞常准航班、高德地图/天气、腾讯地图、Tavily 搜索、AIGOHOTEL 酒店等

## 快速开始

### 后端

```bash
cd backend

# 1. 安装依赖（uv）
uv sync

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env，填入 DASHSCOPE_API_KEY / AMAP_API_KEY / POSTGRES_PASSWORD / JWT_SECRET_KEY 等
# JWT_SECRET_KEY 生成：python -c "import secrets; print(secrets.token_urlsafe(48))"

# 3. 起数据库与缓存
docker run -d --name pg -e POSTGRES_DB=travel_planner_db \
  -e POSTGRES_USER=travel_user -e POSTGRES_PASSWORD=你的密码 -p 5432:5432 postgres:16
docker run -d --name redis -p 6379:6379 redis:7

# 4. 初始化表结构
psql -h localhost -U travel_user -d travel_planner_db -f init.sql

# 5. 启动
uv run uvicorn app.main:app --reload --port 8000
```

### 前端

```bash
cd frontend
npm install
cp .env.local.example .env.local   # 填入腾讯位置服务 WebGL Key
npm run dev                        # http://localhost:3000
```

### 跑评测

```bash
cd backend
uv run pytest evaluation/ -v                    # 路由与行程评测
uv run python tests/offline/run_offline.py      # 离线回放（无需真实 LLM）
```

## 质量保障

| 环节 | 机制 | 作用 |
| --- | --- | --- |
| 离线 | DeepEval 自定义裁判 + 三维 GEval | 迭代时衡量方案质量 |
| 线上 | 异步质检（不阻塞用户） | 监控质量衰减 |
| 回归 | 路由用例 13/13 · MCP 样本回放 | 防止改动破坏既有行为 |

质检发现的 Badcase 按归因回流到 Prompt 与检索策略，形成闭环。

## 已知局限与待验证假设

本项目是自研自测，缺少真实用户行为数据。以下问题在 PRD 中明确标注为**待验证**：

1. **用户是否信任「自动确认」生成的方案？** 若不信任，快速通道的价值会被完全抵消。
   这是当前最大的未验证假设。
2. **方案采纳率与采纳定义均未验证** — 项目缺少用户行为埋点，无法度量。
3. **价格时效性** — 无实时库存锁定，价格可能过期。
4. **信息缺失的容忍度** — 单模块置灰时，方案还有多少参考价值？

> 设计原则：**让错误可见，比让结果更快出来更重要。**
> 最危险的情况不是系统报错，而是系统给出一个看起来完整、实际错误的答案。

## 边界声明

- 不做支付与下单闭环（定位在决策层，把流量导向交易平台）
- 不做实时库存锁定
- 不做境外目的地（当前数据源不支持）


## 产品界面

[🎮 打开在线交互演示 →](https://cqz-111.github.io/knowgo-travel-agent/)　·　点开即可操作完整流程（登录 → 发消息 → 卡片点选 → 提交 → 行程清单），无需后端、无需安装。

零构建单页前端，通过 SSE 与后端实时交互。以下为界面截图（演示数据）。

**登录**

![登录页](docs/screenshots/01-login.png)

**对话与交通卡片**

用户说出需求后，代码查好真实车次并推送可点选卡片；多段一次选择、一次提交，同一个 SSE 响应里接着推回后续步骤。

![对话与高铁卡片](docs/screenshots/02-chat-card.png)

**行程清单**

行程提交后生成结构化清单，前端按 id 拉取真实景点与封面。

![行程清单](docs/screenshots/03-itinerary.png)

## License

MIT
