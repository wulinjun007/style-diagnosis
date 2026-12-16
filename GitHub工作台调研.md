# GitHub 自动化工作台调研报告

> 第 3 件事交付物。目标场景：在本地客户端里管理远程模型、本地模型和多个智能体，看清任务如何分配、执行、审查和恢复。
> 检索日期：2026-12-16。证据边界：只读研究，未实际运行任何项目，证据等级最高为「官方演示可见 / 源码或文档可见」。

## 一、统一样题

**样题**：把一个 5 步任务（搜索 → 摘要 → 写作 → 校对 → 交付）交给多智能体编排，其中 1 步用本地模型、1 步用远程模型，中途 1 步超时后能恢复且不重复执行。

- **输入**：主题（脱敏样本「2026 本地多智能体编排选型」）+ 5 个智能体角色 + 每步绑定模型（搜索/摘要/校对/交付=本地 Ollama，写作=远程 GPT，写作步设 30s 超时）。
- **交付物**：一份 Markdown 报告 + 一次可回放的运行记录（每步状态、耗时、模型、产物路径）+ 超时后从断点续跑的日志（证明超时步只重跑 1 次、其余 4 步不重跑）。
- **通过标准**：
  1. 5 步按序/按图执行，每步产物落盘可查；
  2. 本地步与远程步在同一工作流混跑，无需改代码即可换模型；
  3. 写作步超时后自动重试该步并**从断点恢复**，搜索/摘要步**不重复执行**；
  4. 全程可在客户端看到每步的分配、执行、审查（人工可介入）状态。

## 二、排名总表（Top 20）

权重：业务适配 40% / 本地远程协同 30% / 运行追踪恢复 20% / 维护许可 10%。Stars 仅作同分参考。

| 排名 | 项目 | 链接 | Stars | 业务 | 协同 | 恢复 | 许可 | 总分 | 证据 | 核心机制 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | LangGraph | github.com/langchain-ai/langgraph | 46,365 | 95 | 90 | 95 | 90 | **93.0** | 源码/文档 | StateGraph + 每超步 checkpoint，可暂停/崩溃/续跑 + human-in-the-loop |
| 2 | CrewAI | github.com/crewAIInc/crewAI | 61,922 | 92 | 88 | 72 | 88 | **86.4** | 源码/文档 | 角色-任务-团队三层，Crews 自主 + Flows 精准控制 |
| 3 | Dify | github.com/langgenius/dify | 163,127 | 88 | 90 | 75 | 80 | **85.2** | 官方演示 | 可视化 Agentic 工作流画布，多模型 + RAG，自托管 |
| 4 | n8n | github.com/n8n-io/n8n | 214,266 | 85 | 85 | 88 | 78 | **84.9** | 官方演示 | 可视化工作流 + AI Agent 节点，错误工作流 + wait 恢复 |
| 5 | Langflow | github.com/langflow-ai/langflow | 157,296 | 82 | 85 | 68 | 88 | **80.7** | 官方演示 | 拖拽式 agent/工作流构建器，多 LLM 组件 |
| 6 | LiteLLM | github.com/BerriAI/litellm | 65,097 | 70 | 98 | 72 | 82 | **80.0** | 源码/文档 | 100+ 供应商统一 OpenAI 格式网关，本地+远程一行切换 |
| 7 | Temporal | github.com/temporalio/temporal | 25,089 | 75 | 70 | 99 | 90 | **79.8** | 源码/文档 | 事件历史 + 确定性回放，4 类超时 + 重试 + Resumable Activity |
| 8 | AG2 | github.com/ag2ai/ag2 | 5,130 | 84 | 82 | 62 | 85 | **79.1** | 源码/文档 | AutoGen 正统继任，Actor 内核 + A2A 分布式多智能体 |
| 9 | OpenHands | github.com/OpenHands/OpenHands | 95,623 | 82 | 78 | 65 | 88 | **78.0** | 官方演示 | AI 驱动开发，事件流 + 多 agent + 浏览器/代码 |
| 10 | Inngest | github.com/inngest/inngest | 6,131 | 72 | 70 | 96 | 80 | **77.0** | 源码/文档 | step.run 记忆化，从最后完成步恢复，不重复模型/工具调用 |
| 11 | LobeChat | github.com/lobehub/lobehub | 86,707 | 78 | 85 | 60 | 78 | **76.5** | 官方演示 | Super-Agents 团队协作，任务管理，多模型 |
| 12 | AutoGen | github.com/microsoft/autogen | ~60,000 | 85 | 82 | 60 | 55 | **76.1** | 源码/文档 | 对话即协作 GroupChat；**已进维护模式**（并入 MAF） |
| 13 | Open WebUI | github.com/open-webui/open-webui | 161,167 | 75 | 90 | 55 | 78 | **75.8** | 官方演示 | 本地优先 LLM 界面，统一管理 Ollama + OpenAI 多模型 |
| 14 | Prefect | github.com/PrefectHQ/prefect | 24,332 | 68 | 65 | 92 | 88 | **73.9** | 源码/文档 | Python 工作流编排，任务缓存 + 重试 + resume + 可观测 |
| 15 | MetaGPT | github.com/FoundationAgents/MetaGPT | 71,760 | 80 | 75 | 55 | 70 | **72.5** | 源码/文档 | SOP 驱动软件公司流水线 PM→架构→工程→QA 交接 |
| 16 | Langfuse | github.com/langfuse/langfuse | 38,657 | 60 | 65 | 85 | 82 | **68.7** | 源码/文档 | 基于 OTel 的 agent 可观测 + AI 网关 + evals |
| 17 | LocalAI | github.com/mudler/LocalAI | 50,903 | 60 | 82 | 45 | 90 | **66.6** | 源码/文档 | 任意模型任意硬件本地跑，OpenAI 兼容 + MCP |
| 18 | Ollama | github.com/ollama/ollama | 190,300 | 55 | 80 | 40 | 92 | **63.2** | 源码/文档 | 本地模型运行时，一行命令 + OpenAI 兼容 API |
| 19 | vLLM | github.com/vllm-project/vllm | 98,900 | 50 | 78 | 38 | 90 | **60.0** | 源码/文档 | 高吞吐本地推理引擎，PagedAttention + 连续批处理 |
| 20 | llama.cpp | github.com/ggml-org/llama.cpp | 139,317 | 45 | 75 | 35 | 92 | **56.7** | 源码/文档 | C/C++ 本地推理，GGUF，server 模式 OpenAI 兼容 |

> 未入选但值得注意：SGLang（~39k，agentic 高性能 serving）、Dagster（16.5k，数据资产编排）、Restate（4.8k，Rust 持久执行）、AutoGPT（188k，no-code agent 平台）、Cline（~69k，IDE 编码 agent）、Aider（~45k，终端结对）。
> 已归档/停运（避开）：Flowise（ARCHIVED）、Roo Code（2026-05-15 停运）、AutoGen（维护模式）。

## 三、逐项核验（关键 8 项）

**1. LangGraph**（github.com/langchain-ai/langgraph）
- 版本：~1.2.10，pushed 2026-12-15；MIT；Python。
- 核心机制：StateGraph（节点=智能体/处理函数，边=交接，State=共享状态），Pregel 式执行，每超步自动 checkpoint。
- 可借用：① 每步落 checkpoint（`thread_id` 隔离会话）；② `interrupt()` 做人工审查点；③ `get_state_history()` 回退到历史检查点续跑。
- 客户端=Python 进程或 LangGraph Studio；推理=每节点绑定的 LLM（本地/远程皆可）；交接=边 + 共享 State；数据=checkpoint 存 Postgres/SQLite/内存。
- 模型切换：**按任务自动选模型**（每节点独立 `llm=`，可 Ollama + OpenAI 混用）。

**2. CrewAI**（github.com/crewAIInc/crewAI）
- 版本：v1.15.x，pushed 2026-12-15；MIT；Python。
- 核心机制：Agent（role/goal/backstory）+ Task + Crew（Process=sequential/hierarchical）；Flows 提供事件驱动精准控制。
- 可借用：① 每 Agent 独立 `llm=`（本地+远程混编）；② Task 的 `human_input=True` 做审查；③ Flows 的 `@start/@listen` 做断点。
- 客户端=CLI/Python；推理=每 agent 的 LLM；交接=任务输出→下一任务输入 + 记忆；数据=memory（短期/长期/实体）+ 输出文件。
- 模型切换：**按任务自动选模型**（Crew 默认 + Agent 覆盖 + Manager 专用模型，三层覆盖）。

**3. Dify**（github.com/langgenius/dify）
- 版本：1.x 活跃，pushed 2026-12-16；许可「Other」（修改版 Apache，多租户限制）；Python + Next.js。
- 核心机制：可视化 Agentic 工作流画布（LLM/Agent/工具/条件/迭代节点）+ RAG 管道 + 模型供应商管理。
- 可借用：① 画布上每节点选不同模型；② 工作流运行记录 + 日志面板；③ 手动节点做人工介入。
- 客户端=Web 画布（自托管）；推理=所选供应商（Ollama 本地 + 云）；交接=节点连线；数据=Postgres + 向量库 + 运行日志。
- 模型切换：**手动切换模型**（画布上逐节点选）。

**6. LiteLLM**（github.com/BerriAI/litellm）
- 版本：活跃，pushed 2026-12-16；许可「Other」（核心 MIT）；Python（Rust 核心）。
- 核心机制：100+ 供应商统一 OpenAI 格式网关；成本追踪、限流、负载均衡、故障转移、日志。
- 可借用：① 一个端点同时挂 Ollama（本地）+ 云（远程）；② 路由/fallback 策略；③ 虚拟密钥 + 预算。
- 客户端=SDK 或独立 Proxy；推理=被路由到的后端；交接=请求路由；数据=日志 + 成本表。
- 模型切换：**按任务自动选模型**（改 `model=` 字符串即切，含 fallback 自动降级）。

**7. Temporal**（github.com/temporalio/temporal）
- 版本：活跃，pushed 2026-12-16；MIT；Go。
- 核心机制：Durable Execution——事件历史（Event History）+ 确定性回放（Replay），Workflow 必须确定性，Activity 做副作用；4 类 Activity 超时 + 重试策略 + Resumable Activity。
- 可借用：① 每步=Activity，超时自动按 Retry Policy 重试；② 重试耗尽后 park 住等 Signal（人工）再续；③ 回放保证已完成步不重跑。
- 客户端=SDK（Python/Go/TS）；推理=Activity 内调任意模型；交接=Workflow 编排 Activity；数据=Temporal Service 持久化事件历史。
- 模型切换：模型无关，Activity 内自定，可**按任务自动选模型**。

**10. Inngest**（github.com/inngest/inngest）
- 版本：活跃，pushed 2026-12-16；许可「Other」；Go。
- 核心机制：step 函数（`step.run`/`step.sleep`/`step.waitForEvent`/`step.invoke`），每完成步结果被记忆化，恢复时从最后完成步继续，**不重复模型/工具调用**；自动重试 + checkpointing。
- 可借用：① 每步=命名 step，超时自动重试且复用已完成步；② `waitForEvent` + timeout 做人工等待；③ durable agent 循环。
- 客户端=SDK（函数跑在你 app 里）；推理=step 内调任意模型；交接=step 顺序；数据=Inngest 存 step 结果 + 执行历史。
- 模型切换：模型无关，step 内自定，可**按任务自动选模型**。

**18. Ollama**（github.com/ollama/ollama）
- 版本：v0.40.x，pushed 2026-12-16；MIT；Go；190,300 stars。
- 核心机制：本地模型运行时，一行命令拉取/运行，OpenAI 兼容 API（localhost:11434）。
- 可借用：① 本地步的模型来源；② 与 LiteLLM/网关组合实现本地+远程；③ 多模型并存。
- 客户端=CLI/HTTP；推理=本地（CPU/GPU）；交接=HTTP；数据=本地模型 + 会话。
- 模型切换：**手动切换模型**（`ollama run <model>` / API model 字段）。

**16. Langfuse**（github.com/langfuse/langfuse）
- 版本：活跃，pushed 2026-12-16；许可「Other」；TypeScript。
- 核心机制：基于 OpenTelemetry 的 AI 工程平台——agent 可观测（traces/spans）、AI 网关、evals、prompt 管理。
- 可借用：① 每次运行=trace，每步=span（看分配/执行/耗时/成本）；② 自托管；③ evals 做审查。
- 客户端=SDK + Web UI；推理=被追踪的任意 LLM；交接=trace 内 span 树；数据=Postgres + ClickHouse。
- 模型切换：模型无关（只观测 + 网关）。

## 四、三条路径（正常执行 / 模型超时 / 人工退回）

**A. LangGraph**
- 正常：StateGraph 从 START 沿边逐节点跑，每超步写一次 checkpoint，流式输出。
- 超时：某节点 LLM 超时→抛错→按 retry 重试该节点；前面节点已 checkpoint，恢复时从失败节点重入，前面不重跑（注意 replay 时「后续」工作可能重执行，需幂等）。
- 人工退回：审查节点用 `interrupt()` 暂停，图停在 checkpoint 等人；人通过 `Command(resume=...)` 或 `get_state_history()` 回退注入新输入再续。

**B. Temporal**
- 正常：Workflow（确定性）编排多个 Activity，每步写入 Event History；Worker 轮询 Task Queue 执行。
- 超时：Activity 设超时→触发 Retry Policy（指数退避）自动重试；已完成 Activity 结果在历史里，回放不重跑。
- 人工退回：重试耗尽后用 Resumable Activity——Workflow park 在等待态，阻塞在 Signal 上，人工发 Signal（可带修正输入）后从原处续跑。

**C. Inngest**
- 正常：函数按 `step.run("name", fn)` 顺序跑，每完成步结果被记忆化。
- 超时：某 step 失败/超时→自动重试该 step（默认 4 次），恢复时 handler 从头跑但已完成 step 直接复用缓存，**不重复模型/工具调用**。
- 人工退回：`step.waitForEvent` 暂停等人工事件（如审批），事件到达后带数据恢复。

**D. n8n**
- 正常：工作流按节点连线顺序执行，每节点输出传给下一节点，执行历史可查。
- 超时：AI 节点失败/超时→触发 Error Workflow，或按节点重试配置重试；wait 节点可设超时。
- 人工退回：Wait 节点（webhook/时间/审批）暂停，人工在 UI 点 Resume 或回退重跑某节点。

**E. CrewAI**
- 正常：Crew 按 Process（sequential/hierarchical）跑 Task，每个 Task 由指定 Agent 执行，输出传给下一 Task。
- 超时：Task 失败按重试处理；Flows 的 `@listen` 事件驱动可在失败事件上分支重试。
- 人工退回：Task 设 `human_input=True` 时暂停等人工确认/修改后再继续。

## 五、试跑指令（前 3 名）

脱敏样本主题：「2026 本地多智能体编排选型」。本地模型 Ollama `qwen2.5:7b`，远程模型 OpenAI `gpt-4o-mini`（写作步 30s 超时）。

### 第 1 名 LangGraph
```bash
pip install langgraph langchain-ollama langchain-openai
```
```python
# demo.py
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
from langchain_ollama import ChatOllama
from langchain_openai import ChatOpenAI

local  = ChatOllama(model="qwen2.5:7b")
remote = ChatOpenAI(model="gpt-4o-mini", timeout=30)

class State(dict): pass
def search(s):  s["search"]=local.invoke("搜索要点:"+s["topic"]); return s
def summary(s): s["summary"]=local.invoke("摘要:"+s["search"]); return s
def write(s):   s["draft"]=remote.invoke("写作:"+s["summary"]); return s   # 可能超时
def review(s):  s["review"]=local.invoke("校对:"+s["draft"]); return s
def deliver(s): s["final"]=s["review"]; return s

g = StateGraph(State)
for n,f in [("search",search),("summary",summary),("write",write),("review",review),("deliver",deliver)]:
    g.add_node(n,f)
g.add_edge(START,"search"); g.add_edge("search","summary"); g.add_edge("summary","write")
g.add_edge("write","review"); g.add_edge("review","deliver"); g.add_edge("deliver",END)
app = g.compile(checkpointer=MemorySaver())
cfg={"configurable":{"thread_id":"t1"}}
print(app.invoke({"topic":"2026 本地多智能体编排选型"}, cfg))
# 超时后恢复：再次 app.invoke(None, cfg) → 从断点续跑，search/summary 不重跑
```
- 通过条件：写作步重试 1 次成功；search/summary 未重新调用；`get_state_history` 可见 5 个检查点。
- 未验证项：需本机装 Ollama 并 `ollama pull qwen2.5:7b`，且配置 `OPENAI_API_KEY`。

### 第 2 名 CrewAI
```bash
pip install crewai crewai-tools
```
```python
# crew_demo.py
from crewai import Agent, Task, Crew, Process
from crewai.llm import LLM

local_llm  = LLM(model="ollama/qwen2.5:7b")
remote_llm = LLM(model="openai/gpt-4o-mini")

searcher = Agent(role="搜索员", goal="找要点", llm=local_llm, verbose=True)
writer   = Agent(role="写作者", goal="成文",   llm=remote_llm, verbose=True)
reviewer = Agent(role="校对员", goal="校对",   llm=local_llm, verbose=True)

t1 = Task(description="搜索:2026 本地多智能体编排选型", agent=searcher, expected_output="要点列表")
t2 = Task(description="基于要点写 500 字摘要", agent=writer, expected_output="草稿")
t3 = Task(description="校对草稿", agent=reviewer, expected_output="终稿", human_input=True)

Crew(agents=[searcher,writer,reviewer], tasks=[t1,t2,t3], process=Process.sequential).kickoff()
```
- 通过条件：本地/远程 agent 各跑对应 task；`human_input=True` 处暂停等确认；重跑时已完成 task 不重复。
- 未验证项：需 Ollama + `OPENAI_API_KEY`。

### 第 3 名 Dify
- 输入：在 Dify 自托管画布里建 5 节点工作流（LLM 搜索→摘要→写作[远程模型,设超时]→校对→结束），前 3 节点选 Ollama，写作节点选 OpenAI。
- 动作：`docker compose up -d` → 浏览器开画布 → 点「运行」；把写作节点换成会超时的配置触发超时，再点「重新运行」。
- 通过条件：画布上能看到每节点执行状态/耗时/模型；超时节点标红可单独重跑；运行日志面板记录全程。
- 未验证项：需 Docker 环境。

### 最值得移植的一项机制
**「步骤级记忆化 + 确定性回放」（step-level memoization + deterministic replay）**——来自 Temporal（Event History + Replay）/ Inngest（`step.run` 记忆化）/ LangGraph（checkpointer）。

为什么：
1. 直接命中样题硬指标「中途 1 步超时后能恢复且不重复执行」——把每步结果持久化，恢复时重放编排逻辑但跳过已完成步，天然避免重复执行。
2. 框架无关、可移植：只要把「每步=命名步骤 + 结果落盘 + 恢复时按步骤名查缓存」做进本地客户端，就能给任意多智能体编排加上可靠的超时恢复。
3. 与「本地客户端管理」契合：本地客户端可把事件历史/步骤结果存本地 SQLite，恢复无需依赖云；人工退回对应「park + Signal/resume」。

建议落地组合：**编排用 LangGraph（图 + 人工 interrupt）+ 执行底座借鉴 Temporal/Inngest 的「步骤记忆化 + 回放」+ 模型层用 LiteLLM 统一本地/远程 + 观测用 Langfuse trace**。

## 六、去 AI 味设计参考清单（50 项）

**设计规范 / UI 组件库（1–16）**
1. shadcn/ui — github.com/shadcn-ui/ui — 复制即拥有的组件源码（Radix+Tailwind），无黑盒。
2. Radix UI Primitives — github.com/radix-ui/primitives — 无样式可访问原语，只管交互不管外观。
3. Ant Design — github.com/ant-design/ant-design — 企业级中后台，表单/表格强，中文文档顶级。
4. Material UI (MUI) — github.com/mui/material-ui — Google Material Design 实现，动态取色。
5. IBM Carbon — github.com/carbon-design-system/carbon — 8px 网格 + 语义 token，禁止硬编码颜色。
6. GitHub Primer — github.com/primer/react — GitHub 自家设计系统，2026 转 CSS Modules。
7. Microsoft Fluent UI — github.com/microsoft/fluentui — Fluent 设计语言，深浅色 + 动效。
8. AWS Cloudscape — github.com/cloudscape-design — 控制台类设计系统，数据密集场景。
9. Semi Design — github.com/DouyinFE/semi-design — 字节出品，70+ 组件 + Figma Kit。
10. awesome-design-systems — github.com/alexpate/awesome-design-systems — 设计系统精选清单。
11. awesome-design-md — github.com/VoltAgent/awesome-design-md — 84 个顶级品牌扒成纯 Markdown DESIGN.md，丢进项目 AI 照做。
12. Meta Astryx — 来源：开源周榜 2026-11-14（~27k stars）— Meta 内部用了 8 年的设计系统开源（路径待核验）。
13. animal-island-ui — 来源：微信文章 2026-10-21 — 游戏风 React UI，奶油底 + 薄荷青 + 50px 胶囊圆角（路径待核验）。
14. react-bits — github.com/DavidHDev/react-bits — 110+ 可定制动画 React 组件。
15. Magic UI — github.com/magicui — 动画 React 组件（shadcn 风格，copy-paste）。
16. Design Systems Gallery — designsystemsrepo.com — 123 个真实设计系统/风格指南灵感库。

**动效 / 微交互（17–25）**
17. GSAP — github.com/greensock/GSAP — 时间线 + ScrollTrigger，行业标杆。
18. Motion (Framer Motion) — github.com/motiondivision/motion — React 声明式动效。
19. Motion One — github.com/motiondivision/motionone — 轻量框架无关动效。
20. React Spring — github.com/davidhampgonsalves/react-spring — 物理弹簧动画。
21. Lottie — github.com/airbnb/lottie-web — After Effects 矢量动画播放。
22. SmoothUI 动效最佳实践 — smoothui.dev — 微交互 100–200ms，>300–400ms 显迟钝。
23. Webflow Interactions — webflow.com — 缓动类型选择 + 微妙次级动效。
24. LogRocket 高性能动画 — blog.logrocket.com — 只动 transform/opacity，避免重排。
25. 华为云「动效系统工程」 — bbs.huaweicloud.com/blogs/492743 — 缓动曲线数学 + 滚动触发阈值。

**去 AI 味具体规则 / 文章（26–38）**
26. How to de-slopify your designs — uxdesign.cc — 删掉 AI 塞的多余元素，降视觉密度。
27. How to fix the 'AI-generated' look — dev.to/alanwest — 自定义色板 + 不对称布局 + 组件词汇表。
28. How to Make a Site Not Look AI Generated — 21st.dev — 展示真产品（截图/20s 循环）胜过 hero 插画。
29. 7 signs an AI built your landing page — dev.to/deliverui — 问题在版式不在文案，维护 unslop 规则文件。
30. 9 Tells From Slopstrap's CSS — dev.to/alanwest — Slopstrap（平均 40 万 SaaS 页的 AI 味 CSS）作反面教材。
31. 前端页面为啥越来越像 AI 生成的 — aishare.jizhiku.net/archives/76217 — AI 味=「过度优化后的通用感」清单 + 去味实践。
32. AI 前端设计稿去「油腻」实操 — aishare.jizhiku.net/archives/75108 — 主色改中性/低饱和，辅助色只留一个。
33. 7 个神级技巧去除网站 AI 味 — cnblogs.com/yupi — 抄真实网站代码/套开源模板喂给 AI。
34. AI 生成的网站如何去除 AI 味儿 — damodev.csdn.net — 用 firecrawl 抓真实站配色/字体/布局再仿。
35. Make AI Websites Feel Human — dev.to/arishn — 加「人味」细节破模板感。
36. Why AI Websites Look Generic — inspoai.io — 注入品牌 token（专属色/字体/间距）逃离平均脸。
37. 20 Prompts to Fix an Ugly AI Website — promptsrush.com — fabrication sweep / specificity rewrite / proof-instead-of-adjective。
38. How to Make AI Websites Not Look AI: 3 Free Fixes — askglitch.com — 下载 DESIGN.md 丢进项目根目录让 AI 照做。

**苹果设计风格 / 排版 / 字体（39–50）**
39. Apple HIG（总览） — developer.apple.com/design/human-interface-guidelines — 2026 重引设计原则。
40. Apple HIG Typography — developer.apple.com/design/human-interface-guidelines/typography — 字号层级 + 可读性。
41. Apple Fonts (SF Pro) — developer.apple.com/fonts — 9 字重 + 可变光学字号。
42. SF Symbols — developer.apple.com/sf-symbols — 与 SF 无缝集成的图标库。
43. WWDC20《The details of UI typography》 — developer.apple.com — UI 排版细节官方讲解。
44. WWDC22《Meet the expanded SF font family》 — developer.apple.com — SF 新增 Condensed/Compressed/Expanded 宽度。
45. 苹果官网高级感=5 组参数 — 微信 2026-11-06 — 留白（章间 48–64px/段间 12–18px）+ 四级字号 + 一个强调色。
46. 拆解苹果排版公式 — uisdc.com/group/662661.html — 严苛网格骨架 + 极端字重对比 + 留白即信息量。
47. 苹果高级感真相是细节控制 — i4.cn — 画面只留一个主角，留白调控视觉呼吸。
48. 从苹果官网看中英文排版 — 163.com — SF Pro SC 全角标点压到 0.5–0.6 字宽。
49. Design Principles Applied to the SF Fonts — blog.jim-nielsen.com — SF Pro Display vs Text 字号分界与字距。
50. Apple HIG Design System — designsystems.one — 把 HIG 的色板/字阶/间距/圆角/动效重述成可抄的 token 结构。

**核心去 AI 味规则提炼**：避免居中对称三段式、避免紫蓝渐变滥用、避免 emoji 当图标、避免圆角卡片套娃（≤2 层）、避免高饱和大面积背景、避免「Revolutionize/Seamless」类空话；用不对称布局、单一强调色、真实产品截图、克制的 100–200ms 微动效（transform/opacity）、固定网格与字阶。

## 七、检索说明

- **检索日期**：2026-12-16（GitHub API `pushed_at` 均为 2026-12-15/16 实时数据）。
- **主要查询词**：编排类（LangGraph checkpoint resume durable execution / CrewAI multi-agent local remote / AutoGen AG2 / MetaGPT / OpenHands）；模型协同类（LiteLLM proxy local Ollama / Ollama / llama.cpp / vLLM / LocalAI）；持久执行类（Temporal durable execution timeout retry resume / Inngest step functions / Prefect / Dagster / Restate）；设计类（awesome design systems / remove AI look website / web animation easing / Apple HIG typography whitespace SF Pro）。
- **纳入范围**：能在「本地客户端管理多模型多智能体 + 看清任务分配/执行/审查/恢复」场景下完成统一样题或其关键子能力的项目。通用工具已写明承接哪一步（Ollama/vLLM/llama.cpp/LocalAI 承接本地推理，LiteLLM 承接本地+远程统一接入，Langfuse 承接运行追踪，Temporal/Inngest/Prefect 承接超时恢复不重复执行）。
- **排除/降级**：已归档/停运项目（Flowise、Roo Code、AutoGen 维护模式）在「维护许可」扣分并标注；纯闭源/无 GitHub 仓库（Coze、LangSmith 平台版、Replicate、Groq 等）未纳入排名。
- **证据边界**：只读研究，未实际运行任何项目，证据等级最高为「官方演示可见 / 源码或文档可见」，无「实测通过」；Stars 为 2026-12-16 实时值，随时间变动。
