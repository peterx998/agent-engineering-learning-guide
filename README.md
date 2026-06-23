---
title: Agent 工程学习指南 — 从 20 位大咖到动手实践
subtitle: 20 位关键人物 × ADPS 33 模式 × 5 层递进路线 × 4 个实战项目 × 每层详细教程
created: 2026-06-23
updated: 2026-06-23
sources:
  - adpsagent.com (黄佳 — ADPS 33 Agent 设计模式)
  - addyosmani.com (Addy Osmani — AI 辅助工程 & 代码质量)
  - karpathy.ai (Andrej Karpathy — LLM 基础 & LLM Wiki)
  - lilianweng.github.io (Lilian Weng — Agent 架构奠基)
  - simonwillison.net (Simon Willison — 最务实的 AI 实战)
  - latentspace.podcast (Swyx — AI Engineer 概念 & 播客)
  - huyenchip.com (Chip Huyen — AI Engineering 全链路)
  - eugeneyan.com (Eugene Yan — 生产级 ML 系统)
  - jxnl.co (Jason Liu — LLM 企业落地 & 评估)
  - llamaindex.ai (Jerry Liu — RAG 工程化)
  - anthropic.com/research (Anthropic — Building Effective Agents)
  - langchain.com (Harrison Chase — LangChain/LangGraph 创始人)
  - yoheinakajima.com (Yohei Nakajima — BabyAGI / 自治 Agent)
  - gregkamradt.com (Greg Kamradt — LLM 评估 & RAG 策略)
  - x.com/OfficialLoganK (Logan Kilpatrick — Google AI Studio / Gemini)
  - shreya-shankar.com (Shreya Shankar — 生产 ML 工程)
  - x.com/goodside (Riley Goodside — Prompt 工程 / Scale AI)
  - 公众号:宝玉 (前微软/字节 AI 产品负责人)
  - adpsagent.com 案例库 (梁博 — FDE 企业落地实践)
---

# Agent 工程学习指南 v2

> **20 位关键人物。5 层递进路线。每层详细教程。4 个实战项目。**
>
> 从"只会调 API"到"能做企业级 Agent 系统"的完整路线图。
> 每个阶段都有具体的代码、命令、检查清单和里程碑。

---

## 速览地图（30 秒）

```
L1 基础理论（3周）
  Andrej Karpathy → 手写 GPT，理解 LLM 不是黑盒
  Lilian Weng → Agent = LLM + Memory + Planning + Tools
  Logan Kilpatrick → Gemini / Google AI 开发者生态

L2 工程入门（4周）
  Simon Willison → 每天用 AI 做真实项目（llm CLI 实操）
  Anthropic Blog → Workflow vs Agent 范式定义
  Jerry Liu → RAG 工程化（12 种高级模式）
  Riley Goodside → Prompt 工程的正统派
  Greg Kamradt → RAG 切片策略 & LLM 评估

L3 系统设计（5周）
  黄佳 → ADPS 33 模式矩阵（你的 Agent 设计词典）
  Harrison Chase → LangChain/LangGraph 架构
  Swyx → AI Engineer 完整定义 & 行业全景
  Yohei Nakajima → 自治 Agent 的多 Agent 模式
  Hamza → Agent 编排的状态图实现

L4 生产落地（5周）
  Chip Huyen → 全链路 AI 工程（训练→部署→监控）
  Eugene Yan → 生产级 ML 系统实操
  Jason Liu → Prompt 优化/评估/RAG 工业级调优
  Addy Osmani → AI 代码质量 & 工程效能
  Shreya Shankar → 生产 ML 的数据闭环

L5 企业实战（持续）
  宝玉 → AI 产品设计 & Agent 产品化
  梁博 → FDE 企业落地 & ADPS 实战
  黄佳 → 持续参考 ADPS 坐标系
```

---

# 第一部分：20 位关键人物档案

---

## 第 1 位：Andrej Karpathy

| 维度 | 内容 |
|------|------|
| **身份** | OpenAI 联合创始人、前 Tesla AI 总监 |
| **为什么必须学** | 他是全球最好的 AI 基础教育者。YouTube 系列从零手写 GPT、手写 Tokenizer、手写 autograd——让你真正理解 LLM 不是黑盒，而是可以逐行理解的计算图 |
| **与你的关联** | 你 agent-engineering-framework 的第一性原理"LLM 是 wiki 维护者，不是检索工具"来自他的 GitHub gist。他让你理解知识必须复利 |
| **从哪里开始** | YouTube `@AndrejKarpathy`（B站有翻译），karpathy.ai，GitHub: karpathy |
| **优先级** | L1 / P0 必看，学不会不要往下走 |

**核心贡献**：
- **LLM Wiki 模式** — 知识必须复利，不能每次从零检索。LLM 的角色是持续维护一个结构化 wiki，而不是每次查询都从原始文档重新检索
- **"Let's build GPT from scratch"** — 2 小时视频，从空文件手写一个 GPT。覆盖 Tokenizer、Attention、Multi-Head Attention、Transformer Block、训练循环
- **"Let's reproduce GPT-2"** — 4 小时视频，完整复现 GPT-2 的训练过程和架构细节
- **"Intro to Large Language Models"** — 1 小时，LLM 全景介绍，适合第一课
- **"How I use LLMs"** — 演示他自己日常怎么用 LLM 编程、写作、学习。非常实用

**详细的 L1 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1 | 看 "Intro to Large Language Models"（YouTube, 1h） | 笔记：LLM 的两个阶段（pretraining vs finetuning）的区别 |
| 2-3 | 看 "Let's build GPT from scratch"（2h），暂停跟着写代码 | 在 Colab 上跑通自己的 nanoGPT |
| 4 | 看 "Let's reproduce GPT-2"（前 2h） | 理解训练数据准备、分布式训练的挑战 |
| 5 | 读他的 GitHub gist "LLM Wiki pattern" | 写一段 500 字总结：RAG vs Wiki 的根本区别 |
| 6-7 | 看 "How I use LLMs"（1.5h） | 模仿他的工作流：用 LLM 辅助编程、写作、学习 | 

**关键语录**：
> "The wiki is a persistent, compounding artifact. The cross-references are already there. The contradictions have already been flagged. The synthesis already reflects everything you've read."

> "LLMs are not databases. They are not search engines. They are a new kind of computer that you program with natural language."

**引用方式**：
```
Andrej Karpathy. "LLM Wiki pattern". gist.github.com/karpathy, 2026.
Andrej Karpathy. "Let's build GPT from scratch". YouTube, 2024.
```

---

## 第 2 位：Lilian Weng

| 维度 | 内容 |
|------|------|
| **身份** | 前 OpenAI 安全系统负责人，现任什么地方不清楚但博客仍然是 Agent 领域最被引用的 |
| **为什么必须学** | 她 2023 年写的 "LLM Powered Autonomous Agents" 是 Agent 领域的**奠基文章**——被引用次数远超任何其他单篇文章。她定义了 Agent = LLM + Memory + Planning + Tool Use 的基本框架，至今仍是理解 Agent 的第一篇论文级阅读 |
| **与你的关联** | 她的框架和 ADPS 互补——她是**理论基础**（Agent 为什么需要这些组件），黄佳是**工程语言**（这些组件怎么在矩阵里定位）。两者结合就是你的完整框架 |
| **从哪里开始** | lilianweng.github.io，搜索 "LLM Powered Autonomous Agents" |
| **优先级** | L1 / P0 必看 |

**核心贡献**：
- **Agent 三组件框架**：Planning（任务分解 + 自我反思）+ Memory（短期/长期）+ Tool Use（调用外部 API、搜索引擎、计算器）
- 系统性分析了 ReAct（Reasoning + Acting）、Plan-and-Solve、Self-Reflection、RAP 等推理模式
- 覆盖了 agent 系统的安全边界问题（prompt injection、越权操作）
- 她的博客系列还包括：diffusion models、RLHF、reward modeling、adversarial attacks on LLMs

**详细的 L1 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1-2 | 读 "LLM Powered Autonomous Agents" 全文（约 8000 词） | 画出 Agent 的三组件架构图 |
| 3 | 读她的 Planning 详解（Task Decomposition + Self-Reflection） | 笔记：Chain-of-Thought vs Tree-of-Thought vs ReAct 的区别 |
| 4 | 读她的 Memory 详解（Sensory/Short-term/Long-term） | 笔记：三种记忆的存储方式和检索策略 |
| 5 | 读她的 Tool Use 详解（MRKL、Toolformer、Function Calling、HuggingGPT） | 笔记：Function Calling 的请求格式（JSON Schema） |

**关键概念自查（学完后能解释）**：
- ReAct 的 "Thought → Action → Observation" 循环是什么意思
- 为什么 Agent 需要 Memory？短期记忆和长期记忆的技术实现有什么区别
- Function Calling 和普通 API 调用的本质区别
- Plan-and-Solve 和 ReAct 各适合什么场景

**引用方式**：
```
Lilian Weng. "LLM Powered Autonomous Agents". lil'log, Jun 2023.
Lilian Weng. "Prompt Engineering". lil'log, Jan 2024.
Lilian Weng. "Adversarial Attacks on LLMs". lil'log, Oct 2023.
```

---

## 第 3 位：Logan Kilpatrick

| 维度 | 内容 |
|------|------|
| **身份** | Google AI Studio 负责人，前 OpenAI 开发者关系 |
| **为什么必须学** | 他是通向 Google AI 生态（Gemini、AI Studio、Agent Platform）的窗口。Addy Osmani 在 Google Cloud AI 做平台，Logan 在 AI Studio 做开发工具——两人互补 |
| **与你的关联** | 你已经在用 Gemini 做视觉分析。Logan 的内容能帮你理解 Google 的 Agent 平台路线图，以及 Gemini 的高级功能（context caching、controlled generation、multimodal） |
| **从哪里开始** | X/Twitter: `@OfficialLoganK`，Google AI Studio: aistudio.google.com |
| **优先级** | L1-L2 / 了解 Google AI 生态 |

**核心贡献**：
- 主导 Google AI Studio 的开发者体验——免费的 Gemini 测试和原型环境
- 推动 Gemini 的多模态能力（图片+视频+音频+文本）进入开发者工作流
- 前 OpenAI 时代推动了 ChatGPT 的开发者生态
- 经常分享 Gemini 的隐藏功能（比如 2M context window 的实际使用技巧）

**学习要点**：
- Gemini 的 Context Caching 怎么用（把大文档缓存到上下文，后续查询免费）
- Gemini 的 Controlled Generation（强制 JSON 输出、enum 约束）
- Google 的 Agent Development Kit (ADK) 和 Agent Platform 的路线图

**引用方式**：
```
Logan Kilpatrick. Google AI Studio & Gemini Developer Tools. @OfficialLoganK, 2025-2026.
```

---

## 第 4 位：Simon Willison

| 维度 | 内容 |
|------|------|
| **身份** | Django 联合创始人、最务实的 AI 博主、`llm` CLI 工具作者 |
| **为什么必须学** | 他**每天都在用 LLM 做真实项目**。不是理论，是代码。他的每篇博客都附带可运行的 CLI 命令或 SQL 查询。他是"工程师的工程师"——同样的问题，他给的解法永远比别人更简单、更可运行 |
| **与你的关联** | 黄佳给你坐标系（ADPS），Simon 给你每天的实战弹药。他的 `llm` 工具让你在终端调任何模型 |
| **从哪里开始** | simonwillison.net，GitHub: simonw/llm，Twitter: `@simonw` |
| **优先级** | L2 / P0 必看，每天 5 分钟够了 |

**核心贡献**：
- **`llm` CLI** — `pip install llm`，然后 `llm "your question"`。支持 OpenAI、Claude、Gemini、本地模型，统一接口
- **"Things we learned about LLMs"** — 2024 和 2025 年度总结，各 10 万+ 词，全面覆盖 prompt、RAG、embedding、安全
- **SQLite + LLM 模式** — 用 SQLite 存储 embedding + 全文搜索，不依赖任何 SaaS，一个 SQLite 文件搞定一切
- **Prompt injection 概念提出者** — 他最早系统论述了 "prompt injection" 这个安全问题
- **Datasette** — SQLite 数据库的只读 Web UI + JSON API

**详细的 L2 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1 | 装 `llm`，配好 API key，做 20 个实验 | 20 条 llm 命令的日志，记录哪些 prompt 技巧有效 |
| 2 | 读 "Things we learned about LLMs in 2024"（重点：prompt 技巧部分）| 提炼 10 条 prompt 最佳实践 |
| 3 | 读同文的 embedding 部分 + RAG 部分 | 用 Python 写一个 20 行的 embedding+检索脚本 |
| 4 | 读他的 "SQLite + LLM" 系列 | 建一个 SQLite 数据库，存 100 条文本的 embedding |
| 5 | 读他的 "CLI tools for LLMs" 系列 | 总结他推荐的工具栈 |
| 6-7 | 通读他的 prompt injection 系列 | 写一段总结：prompt injection 的 5 种攻击方式和 5 种防御方式 |

**动手练习——llm 工具的 20 个实验**：

```bash
pip install llm
llm install llm-openai llm-gemini llm-claude-3

# 1. 基础对话
llm "What is retrieval augmented generation?"

# 2. System prompt
llm -s "You are a Python expert. Answer with code only." "How to sort a dict by value?"

# 3. 指定模型
llm -m gemini-2.5-flash "Explain the transformer architecture"

# 4. 连续对话（保留上下文）
llm -c "What is attention?" 
llm -c "Can you elaborate on multi-head attention?"

# 5. 模板化 prompt
llm --template "Explain {topic} to a 10-year-old" -p topic "quantum computing"

# 6. 管道输入
cat README.md | llm -s "Summarize this document in 3 bullet points"

# 7. JSON 输出
curl -s https://api.example.com/data | llm "Extract all email addresses as JSON array"

# 8. 用便宜模型做分类
llm -m gpt-4o-mini "Classify: 'Your order has been shipped' -> [shipping,billing,complaint,other]"

# 9. 用贵模型做复杂推理
llm -m claude-sonnet-4 "Analyze this error log and suggest root cause: $(cat error.log)"

# 10. 对比两个模型的回答
llm -m gpt-4o "What is RAG?" > gpt.txt
llm -m gemini-2.5-flash "What is RAG?" > gemini.txt
diff gpt.txt gemini.txt
```

**引用方式**：
```
Simon Willison. "Things we learned about LLMs in 2024". simonwillison.net, Dec 2024.
Simon Willison. "The AI glossary". simonwillison.net, 2024-2026.
Simon Willison. "llm: Access large language models from the command line". GitHub, 2023-2026.
```

---

## 第 5 位：Anthropic 工程博客

| 维度 | 内容 |
|------|------|
| **身份** | Claude 的创造者，Agent 工程范式的定义者 |
| **为什么必须学** | 他们直接发布了 "Building Effective Agents"——定义了 Workflow vs Agent 的工程边界，是你工程治理手册里讨论的直接来源。Claude Code 的 hooks 系统是 Guardrail Sandwich (A5) 的工业实现 |
| **与你的关联** | 你的"Workflow vs Agent"、"约束外置"、"渐进承诺"等概念，Anthropic 是最权威的定义来源 |
| **从哪里开始** | anthropic.com/research，搜索 "Building Effective Agents" |
| **优先级** | L2 / P0 必看 |

**核心贡献**：
- **"Building Effective Agents"** — 定义了两个核心范式：Workflow（固定流程，可审计）和 Agent（自主决策，更灵活）。核心原则："Start simple, only add complexity when needed"
- **Claude Code hooks 系统** — 12 个生命周期事件，PreToolUse/PostToolUse 可拦截和审核所有工具调用
- **提示工程指南** — 官方 prompt engineering guide，XML 标签优于 markdown
- **Multi-agent research** — 多 agent 系统的最佳实践（hierarchy + fan-out）

**详细的 L2 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1 | 读 "Building Effective Agents" 全文 | 画出 Workflow vs Agent 的决策树 |
| 2 | 读 Anthropic 的 prompt engineering guide | 用 XML 标签重写你的一个 prompt |
| 3 | 读 Claude Code hooks 文档 | 写一个 PreToolUse hook 脚本（bash）：检查命令是否在危险列表 |
| 4 | 读 Anthropic 的 multi-agent research | 画出 hierarchy + fan-out 的架构图 |
| 5 | 对比 Anthropic 和 OpenAI 的 agent 理念 | 500 字总结：两者的核心差异 |

**关键语录**（来自 "Building Effective Agents"）：
> "The most effective agents are often the simplest. Start with a basic implementation and only add complexity——like multi-agent systems or advanced reasoning——when it demonstrably improves outcomes."

**引用方式**：
```
Anthropic. "Building Effective Agents". anthropic.com/research, Dec 2024.
Anthropic. "Prompt Engineering Guide". docs.anthropic.com, 2024-2026.
Anthropic. "Claude Code hooks". docs.anthropic.com, 2025.
```

---

## 第 6 位：Jerry Liu（LlamaIndex）

| 维度 | 内容 |
|------|------|
| **身份** | LlamaIndex 创始人，RAG 工程化最权威的人 |
| **为什么必须学** | 他不是在讲"怎么调一个向量数据库"。他系统地定义了 RAG 的 5 层成熟度：Naive RAG → Advanced RAG（sentence window/auto-merging） → Agentic RAG → Multi-Agent RAG → RAG 2.0 |
| **与你的关联** | 对应 ADPS 的 M2 RAG Pipeline（记忆×链式/循环）、P1 Context Triage（感知×路由）、P3 Progressive Discovery（感知×循环） |
| **从哪里开始** | llamaindex.ai/blog，GitHub: run-llama/llama_index，docs.llamaindex.ai |
| **优先级** | L2 / P0 必看 |

**核心贡献**：
- **RAG 成熟度 5 层框架** — 从最简单到最复杂的系统化进阶路线
- **12 种高级 RAG 模式**：sentence window retrieval、auto-merging retrieval、hierarchical retrieval、hybrid search、recursive retrieval、small-to-big retrieval 等
- **Agentic RAG** — 不是一次检索一次回答，而是 agent 主导多步检索、评估、改写、再检索
- **LlamaCloud/LlamaParse** — 让非结构化数据（PDF、PPT、图片）进入 RAG pipeline
- **RouterQueryEngine** — 多索引场景下的智能路由

**详细的 L2 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1 | 读 "RAG 101" 入门文档 | 跑通一个 20 行的 LlamaIndex RAG 脚本 |
| 2-3 | 读 "Advanced RAG" 系列（sentence window / auto-merging） | 对比 3 种切片策略的检索准确率 |
| 4 | 读 "Agentic RAG" 文档 | 写一个 agentic RAG 脚本：query → retrieve → evaluate → re-query |
| 5-6 | 读 RouterQueryEngine 文档 | 建一个多索引的 RAG 系统（产品 + FAQ + 政策三个索引，自动路由） |
| 7 | 读 "Building a RAG pipeline from scratch" | 不看框架，手写一个最简 RAG（50 行 Python） |

**动手练习——手写最简 RAG（50 行 Python）**：

```python
import numpy as np
from openai import OpenAI

client = OpenAI()

documents = [
    "Our return policy allows returns within 30 days of purchase.",
    "Shipping to the US takes 3-5 business days.",
    "We offer free shipping on orders over $50.",
    "Our customer support is available 24/7 via chat and email.",
    "Refunds are processed within 5-10 business days after return.",
]

def get_embedding(text):
    resp = client.embeddings.create(model="text-embedding-3-small", input=text)
    return np.array(resp.data[0].embedding)

doc_embeddings = np.array([get_embedding(d) for d in documents])

def search(query, k=2):
    q_emb = get_embedding(query)
    scores = np.dot(doc_embeddings, q_emb)  # cosine similarity simplified
    top_k = np.argsort(scores)[-k:][::-1]
    return [documents[i] for i in top_k]

def answer(query):
    context = "\n".join(search(query))
    resp = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role":"system","content":f"Answer using only: {context}"},
            {"role":"user","content":query}
        ]
    )
    return resp.choices[0].message.content

print(answer("How long does shipping take?"))
```

**引用方式**：
```
Jerry Liu, et al. "LlamaIndex: A Data Framework for LLM Applications". GitHub, 2022-2026.
Jerry Liu. "A Cheat Sheet and Some Recipes For Building Advanced RAG". llamaindex.ai/blog, 2024.
```

---

## 第 7 位：Riley Goodside

| 维度 | 内容 |
|------|------|
| **身份** | Scale AI 首席 Prompt 工程师，可能是全世界第一个以"Prompt Engineer"为正式 title 的人 |
| **为什么必须学** | 他把 prompt 工程从"试一下看看"提升到了**系统性方法论**。他的 Twitter 充满了精巧的 prompt 技巧——不是"你是一个专家"这种初级建议，而是如何利用模型的内部机制 |
| **与你的关联** | 对应你的工程治理手册里 A 类规则（Prompt 可以直接约束的）——Riley 是这方面的世界级专家 |
| **从哪里开始** | X/Twitter: `@goodside`，所有推文都值得看 |
| **优先级** | L2 / 如果做 prompt 相关必须看 |

**核心贡献**：
- **Chain-of-Thought 的工程化** — "Let's think step by step" 为什么有效、什么时候无效
- **Prompt injection 的实战攻防** — 展示了大量真实 prompt injection 案例
- **LLM 的"memorization"问题** — 模型记住了什么、怎么利用、怎么避免
- **结构化输出的 prompt 技巧** — 不用 JSON mode 也能稳定输出 JSON

**典型技巧（从他的推文提炼）**：

```
1. "Take a deep breath and work on this step by step."  — 在数学题上准确率+5%
2. 用 XML 标签包裹指令 <instructions>...</instructions> — 模型更听话
3. few-shot 时故意给一个错误示例再接正确示例 — 模型更注意
4. 让模型先输出 plan 再执行 — 防止做了一半跑偏
5. "Do NOT output any explanation. Only output the JSON." — 用大写 NOT 强调
```

**引用方式**：
```
Riley Goodside. Prompt engineering techniques. @goodside, 2023-2026.
```

---

## 第 8 位：Greg Kamradt

| 维度 | 内容 |
|------|------|
| **身份** | 独立 AI 研究员，专门做 LLM 评估和 RAG 切片策略 |
| **为什么必须学** | 如果你只知道一个人关于 RAG chunking 的事，就是他。他的 "Chunking Strategies for RAG" 是业界最系统的切片策略指南。他还做了 "Needle in a Haystack" 压力测试（把一句随机的话藏在 200K token 里看模型找不找得到） |
| **与你的关联** | 对应 ADPS 的 M2 RAG（切片策略直接影响检索质量）和 Eval（LLM 评估方法论） |
| **从哪里开始** | gregkamradt.com，YouTube: `@GregKamradt` |
| **优先级** | L2 / 重要 |

**核心贡献**：
- **"Chunking Strategies for RAG"** — 6 种切片策略的完整对比（fixed-size、sentence、semantic、recursive、document-based、agentic），每种都附了代码
- **"Needle in a Haystack"** — 测试长上下文模型的实际检索能力，揭露了 context window 的 U 形注意力问题
- **LLM 评估框架** — 如何自己建评估集、跑评估、可视化结果
- **LangChain/LlamaIndex 教程** — 实操性极强的视频教程

**动手练习——6 种切片策略对比实验**：

```python
# 对同一段文本用 6 种策略切片，测哪种检索准确率最高
text = "..." # 一段 5000 字的文章

strategies = {
    "fixed_256": lambda t: chunk_by_size(t, 256),
    "fixed_512": lambda t: chunk_by_size(t, 512),
    "fixed_1024": lambda t: chunk_by_size(t, 1024),
    "sentence": lambda t: chunk_by_sentences(t, 5),
    "semantic": lambda t: chunk_by_semantic(t, threshold=0.7),
    "recursive": lambda t: recursive_chunk(t, [1024, 512, 256]),
}

# 编 10 个问题，看每种策略的 top-3 召回率
```

**引用方式**：
```
Greg Kamradt. "Chunking Strategies for RAG". gregkamradt.com, 2024.
Greg Kamradt. "Needle in a Haystack: Testing Long-Context LLMs". YouTube, 2024.
```

---

## 第 9 位：黄佳 (Jia Huang)

| 维度 | 内容 |
|------|------|
| **身份** | ADPS（Agent Design Pattern System）作者，*LangChain 入门指南* 和 *动手学深度学习* 作者 |
| **为什么必须学** | 他给了你 Agent 设计的**坐标系**——7 认知功能 × 6 执行拓扑 = 42 格矩阵。任何 Agent 问题都可以在矩阵上定位："这个问题的根因在哪个坐标上？那个坐标上住着哪个模式？" |
| **与你的关联** | 你的 agent-engineering-framework 核心参考。33 模式 + 6 新增空白格覆盖 = 你选型时的词典 |
| **从哪里开始** | adpsagent.com/zh/patterns/，GitHub: huangjia2019/agent-design-patterns |
| **优先级** | L3 / P0 必看，反复查阅 |

**核心贡献**：
- **ADPS 33 模式矩阵** — 28 核心 + 5（实际 6）扩展 = 34/42 覆盖
- **五个工程契约**：上下文预算、证据、权限、状态、评估 — 每个 Agent 系统必须显式设计的 5 个契约
- **六步选型法** — 从业务问题到模式组合的系统化方法
- **LangGraph + LangChain 双框架代码** — 28 个模式都有可运行的 Python 代码
- **企业落地案例** — 和梁博合作，把模式从论文变成了真实系统

**详细的 L3 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1 | 读完 adpsagent.com 模式矩阵首页（白皮书概述） | 画出 7×6 矩阵，理解两条轴（认知功能 vs 执行拓扑） |
| 2-3 | 按认知功能读：感知 4 模式 → 记忆 5 模式 → 推理 5 模式 | 每个模式一句话总结 |
| 4-5 | 按认知功能读：行动 5 模式 → 反思 4 模式 → 协作 6 模式 → 治理 5 模式 | 标注哪些 Hermes 已经原生支持，哪些需要额外 skill |
| 6 | 读五个工程契约 | 拿你任一 Agent 场景，看 5 个契约是否都被显式设计 |
| 7 | 读六步选型法 | 为你的邮件 Agent 做一次完整选型 |

**ADPS 六步选型法（用于任何 Agent 项目）**：

```
Step 1: 拆解任务 → 这个任务包含哪些"认知动作"？
Step 2: 定位坐标 → 每个认知动作落在 7×6 矩阵的哪个格子？
Step 3: 查模式 → 该格子里住着什么模式？怎么实现？
Step 4: 选拓扑 → 选择执行拓扑（链式/路由/并行/编排/循环/层级）
Step 5: 定契约 → 5 个工程契约各怎么落实？
Step 6: 找缺口 → 矩阵里没覆盖的格子怎么处理？
```

**引用方式**：
```
黄佳. "Agent Design Pattern System (ADPS)". adpsagent.com, 2025-2026.
黄佳. "agent-design-patterns: ADPS 28 模式 LangGraph+LangChain 双框架实现". GitHub, 2025-2026.
```

---

## 第 10 位：Harrison Chase

| 维度 | 内容 |
|------|------|
| **身份** | LangChain 和 LangGraph 的创始人，做了全球使用最广的 LLM 应用框架 |
| **为什么必须学** | 如果你只用 Dify 拖拽，你不一定需要他。但如果你要理解 Agent 框架的设计哲学——什么时候把控制权给模型、什么时候用代码锁死——他是最好的老师 |
| **与你的关联** | 你的 Workflow vs Agent 讨论，LangGraph 是用代码实现这套边界的最成熟框架 |
| **从哪里开始** | langchain.com，GitHub: langchain-ai/langgraph，Twitter: `@hwchase17` |
| **优先级** | L3 / 重要 |

**核心贡献**：
- **LangChain** — 把 LLM 调用、tool use、RAG、agent 等抽象成统一接口
- **LangGraph** — 用状态图（StateGraph）建模 Agent 的决策流程，比 LangChain 更底层、更灵活
- **LangSmith** — LLM 应用的调试、测试、评估平台
- **"Agent 设计的 3 个原则"** — 他在各种演讲中反复强调的：Plan-and-Execute > ReAct for long tasks；把工具设计好 > 把 prompt 写好；human-in-the-loop 是一等公民

**详细的 L3 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1 | 读 LangGraph "Introduction" 和 "Quick Start" | 跑通第一个 StateGraph |
| 2 | 看 Harrison 的 "What is LangGraph" 视频 | 笔记：StateGraph 的 3 个核心概念（State/Nodes/Edges） |
| 3-4 | 读 LangGraph tutorial：条件边、循环、Human-in-the-loop | 写一个"分类→生成→审核→修稿→通过"的 4 节点图 |
| 5 | 读 "Multi-agent with LangGraph" | 写一个 supervisor + 3 worker 的层级委派图 |
| 6 | 读 "LangGraph checkpointing" | 理解如何恢复中断的 agent 执行 |
| 7 | 读 Harrison 的 "State of AI Agents" 演讲 | 总结他对 Agent 未来的 5 个预判 |

**引用方式**：
```
Harrison Chase, et al. "LangGraph: Building Stateful, Multi-Actor Agents with LLMs". langchain.com, 2024-2026.
Harrison Chase. "LangChain: Building applications with LLMs through composability". GitHub, 2022-2026.
```

---

## 第 11 位：Swyx (Shawn Wang)

| 维度 | 内容 |
|------|------|
| **身份** | "AI Engineer"概念的提出者，Latent Space 播客联合主持人，前 Temporal 和 AWS |
| **为什么必须学** | 他最早系统论述了"AI 工程师不是调 API 的，而是用 AI 解决工程问题的人"——和你的 FDE 讨论直接呼应。Latent Space 采访了几乎所有重要的 AI 工程实践者，是行业情报第一来源 |
| **与你的关联** | 你工程治理手册里"缺的不是调 API，是做成业务系统"——Swyx 是最早把这句话说清楚的人 |
| **从哪里开始** | latentspace.podcast，swyx.io，Twitter: `@swyx` |
| **优先级** | L3 / 了解行业全景 |

**核心贡献**：
- **"The Rise of the AI Engineer"** — 2024 年 6 月发表，定义了 AI 工程作为独立学科。被引用为"AI 工程师宣言"
- **Latent Space 播客** — 100+ 期，采访了 LangChain、LlamaIndex、Anthropic、OpenAI、Gemini 的核心人物
- **"AI Engineering" newsletter** — 仅次于 Latent Space 的第二个信息源
- **"Coding Career Handbook"** — 技术职业生涯管理的经典

**推荐收听**（按你的方向选）：
- Ep 1: "Building Effective Agents" with Anthropic
- Ep: "RAG at Scale" with Jerry Liu
- Ep: "The AI Engineer" manifesto episode
- Ep: "Agent Infrastructure" with LangGraph team
- Ep: "Evaluating LLM Apps" with various guests

**引用方式**：
```
Shawn "Swyx" Wang. "The Rise of the AI Engineer". latentspace.podcast, Jun 2024.
Swyx & Alessio Fanelli. "Latent Space: The AI Engineer Podcast". 2023-2026.
```

---

## 第 12 位：Yohei Nakajima

| 维度 | 内容 |
|------|------|
| **身份** | BabyAGI 创始人，自治 Agent 领域的先锋 |
| **为什么必须学** | 如果 LangGraph 是 Agent 编排的"工程派"，Yohei 就是"实验派"。BabyAGI 是最早的自治 Agent 开源项目之一，它探索了 Agent 的自驱动、自演化能力——这在 ADPS 里对应的是"反思×层级(F3)"和"记忆×循环(M4)" |
| **与你的关联** | 你的 agent-engineering-framework 里"经验回放"和"失败日记"的概念，BabyAGI 是最早在代码里实现的 |
| **从哪里开始** | yoheinakajima.com，GitHub: yoheinakajima/babyagi，Twitter: `@yoheinakajima` |
| **优先级** | L3 / 了解自治 Agent |

**核心贡献**：
- **BabyAGI** — 一个自治任务管理系统：给定一个目标 → 自动拆解成子任务 → 逐个执行 → 根据结果生成新任务 → 持续循环
- **BabyAGI 的 3 个核心模块**：Task Creation（从目标+历史结果生成新任务）、Prioritization（给任务排优先级）、Execution（使用 LLM+工具执行最高优先级任务）
- **多 Agent 模式探索** — 他的 blog 大量讨论 multiple autonomous agents 的协作模式

**动手练习——手写一个最简 BabyAGI**：

```python
from openai import OpenAI
client = OpenAI()

tasks = [{"name": "Research: Best practices for email outreach to content creators"}]
completed = []

def execute(task):
    resp = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role":"user","content": task["name"]}]
    )
    return resp.choices[0].message.content

def create_new_tasks(goal, result, completed):
    resp = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role":"user","content": f"""
        Goal: {goal}
        Last result: {result}
        Completed: {completed}
        Generate 3 new tasks that build on this. Do NOT repeat completed tasks.
        "}]
    )
    return [{"name": t} for t in resp.choices[0].message.content.split("\n") if t.strip()]

# Main loop
goal = "Create a 5-email outreach sequence for beauty content creators"
for _ in range(5):  # max 5 iterations
    if not tasks: break
    task = tasks.pop(0)
    result = execute(task)
    completed.append(task["name"])
    tasks += create_new_tasks(goal, result, completed)
    print(f"Done: {task['name']}\nResult: {result[:200]}...\n")
```

**引用方式**：
```
Yohei Nakajima. "BabyAGI: An autonomous AI agent for task management". GitHub, 2023.
Yohei Nakajima. "Experiments with Autonomous Agents". yoheinakajima.com, 2023-2026.
```

---

## 第 13 位：Hamza（LangGraph 核心）

| 维度 | 内容 |
|------|------|
| **身份** | LangGraph 创始团队核心开发者 |
| **为什么必须学** | LangGraph 的 StateGraph 设计是他主导的。他讲清楚了 Agent 编排的三个核心抽象：状态（State）、节点（Node）、边（Edge）——以及条件边如何让 Agent"根据运行时结果决定下一步" |
| **与你的关联** | 对应 ADPS 的 A2 Plan-and-Execute、C1 Hierarchical Delegation、C2 Fan-out/Gather——这三个模式的 LangGraph 实现 |
| **从哪里开始** | @LangChainAI，langchain.com，GitHub: langchain-ai/langgraph |
| **优先级** | L3 / 重要 |

**核心贡献**：
- LangGraph 的 StateGraph 设计 — 把 Agent 决策流建模为有向图
- Human-in-the-loop — interrupt/resume 机制让审批成为一等公民
- Checkpointing — Agent 执行的任意点都可以暂停和恢复
- Parallel execution — 扇出聚合的 LangGraph 实现

**动手练习——用 LangGraph 实现邮件 Agent**：

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal

class State(TypedDict):
    email: str       # 原始邮件
    category: str    # 分类结果
    draft: str       # 回复草稿
    approved: bool   # 是否通过审核

def classify(state: State) -> State:
    # LLM call: 判断邮件类型（合作询问/报价/投诉/普通）
    state["category"] = "..."
    return state

def draft_reply(state: State) -> State:
    # LLM call: 生成回复草稿
    state["draft"] = "..."
    return state

def human_review(state: State) -> State:
    # 人工审核（interrupt）
    state["approved"] = True  # or False
    return state

def route_after_classify(state: State) -> Literal["draft","end"]:
    if state["category"] == "complaint":
        return "end"  # 投诉直接转人工
    return "draft"

graph = StateGraph(State)
graph.add_node("classify", classify)
graph.add_node("draft", draft_reply)
graph.add_node("review", human_review)
graph.set_entry_point("classify")
graph.add_conditional_edges("classify", route_after_classify)
graph.add_edge("draft", "review")
graph.add_edge("review", END)
app = graph.compile()
```

**引用方式**：
```
LangChain. "LangGraph: Building Stateful, Multi-Actor Agents". GitHub, 2024-2026.
```

---

## 第 14 位：Chip Huyen

| 维度 | 内容 |
|------|------|
| **身份** | Claypot AI 联合创始人，*Designing ML Systems* 和 *AI Engineering* 作者，前 NVIDIA |
| **为什么必须学** | 她是「从训练到部署」全链路最系统的作者。ADPS 覆盖了"Agent 怎么设计"，Chip 覆盖了"Agent 系统怎么上线投产"。两者缺一不可 |
| **与你的关联** | 恰好弥补 ADPS 矩阵里"工程落地"的空白——数据工程、训练 pipeline、模型部署、A/B 测试、监控告警、成本管理、回滚策略 |
| **从哪里开始** | huyenchip.com，*AI Engineering*（O'Reilly, 2025） |
| **优先级** | L4 / P0 必看 |

**核心贡献**：
- **ML 系统设计 4 支柱**：Data Engineering（数据不再是你控制的变量）→ Model Development（不只是调参）→ Deployment（部署不是结束）→ Monitoring（监控不是可有可无）
- **AI Engineering 的核心框架**：Prompt Engineering → RAG → Agents → Fine-tuning → Evaluation → Deployment → Monitoring
- **GPU 经济学** — 怎么让推理成本可控（batch inference、speculative decoding、model distillation）
- **MLOps 工具栈** — 完整的 MLOps landscape

**详细的 L4 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1-3 | 读 *AI Engineering* Ch 1-3（Data + Prompt + Foundation Models） | 笔记：数据工程和 prompt 工程的关系 |
| 4-6 | 读 Ch 4-5（RAG + Agents） | 画出 RAG → Agent 的渐变图谱 |
| 7-9 | 读 Ch 6-8（Fine-tuning + Evaluation + Deployment） | 建一个基本的评估 pipeline（Ragas） |
| 10-12 | 读 Ch 9-10（Monitoring + Platform） | 给一个 Agent 加上 Langfuse 监控 |
| 13-14 | 读她的博客 "Building a Generative AI Platform" | 画出 AI 平台的模块图 |

**引用方式**：
```
Chip Huyen. "Designing Machine Learning Systems". O'Reilly, 2022.
Chip Huyen & Eugene Yan. "AI Engineering: Building Applications with Foundation Models". O'Reilly, 2025.
```

---

## 第 15 位：Eugene Yan

| 维度 | 内容 |
|------|------|
| **身份** | 前 Amazon/Airbnb 推荐系统工程师，*AI Engineering* 合著者 |
| **为什么必须学** | 在真正的生产级系统上做过推荐和搜索——不是论文里的理想条件。他的博客写满了**真实的失败案例和教训**，比任何成功故事都有价值 |
| **与你的关联** | 对应 ADPS 的 G5 Observability（治理×编排）——生产系统的监控和评估 |
| **从哪里开始** | eugeneyan.com，applyingml.com |
| **优先级** | L4 / 重要 |

**核心贡献**：
- "What I Learned From Building ML Systems" — 12 条生产级 ML 的硬教训
- Applying ML — ML 领域的实用资源索引站
- RAG 的工程实践 — 不是理论，是他在生产环境跑过的

**关键语录**：
> "The gap between a model that works in a notebook and one that works in production is about 80% of the work."
> "Start with simple baselines. Add complexity only when you have evidence it helps."

**引用方式**：
```
Eugene Yan. "What I Learned From Building ML Systems". eugeneyan.com, 2023-2026.
```

---

## 第 16 位：Jason Liu

| 维度 | 内容 |
|------|------|
| **身份** | 独立 AI 咨询顾问，Instructor 库作者 |
| **为什么必须学** | 他是真正的"手艺人"——Prompt 怎么优化、评估集怎么建、RAG 怎么调、模型怎么选。全是实操，没有废话。他的 Instructor 库让你用 Pydantic 定义输出 schema，LLM 自动遵守 |
| **与你的关联** | 对应 ADPS 的 Eval（评估契约）和 Governance（治理）——Golden Set 怎么建、Ragas 怎么跑、promptfoo 怎么配 |
| **从哪里开始** | jxnl.co，GitHub: jxnl/instructor，Twitter: `@jxnlco` |
| **优先级** | L4 / P0 必看 |

**核心贡献**：
- **Instructor** — `pip install instructor`，用 Pydantic model 定义你想让 LLM 输出的结构，Instructor 处理 retry、validation、error recovery
- **评估方法论** — "Don't just evaluate, evaluate with your data"
- **RAG 调优** — 系统性的 RAG 性能优化方法
- **Prompt 优化实战** — 不是"写更好的 prompt"，而是"建评估集→跑评估→改 prompt→再跑评估"

**详细的 L4 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1 | 读 "Instructor: Structured LLM Outputs" 文档 | 用 Instructor 让 LLM 输出你的 Pydantic model |
| 2 | 读 "How to Evaluate LLM Applications" | 建一个 20 条的 Golden Set |
| 3-4 | 读他的 RAG 调优系列 | 跑一遍 Ragas 评估，记录 baseline 分数 |
| 5 | 读 "Prompt Optimization with promptfoo" | 用 promptfoo 跑 5 个 prompt 变体的对比 |
| 6 | 读 "Building an LLM eval pipeline" | 把评估管道挂到 CI 上 |

**动手练习——用 Instructor 做结构化输出**：

```python
from pydantic import BaseModel, Field
import instructor
from openai import OpenAI

client = instructor.from_openai(OpenAI())

class EmailAnalysis(BaseModel):
    category: str = Field(description="Type: inquiry/pricing/complaint/collaboration")
    sentiment: str = Field(description="positive/neutral/negative")
    urgency: str = Field(description="low/medium/high")
    needs_reply: bool
    suggested_action: str

result = client.chat.completions.create(
    model="gpt-4o-mini",
    response_model=EmailAnalysis,
    messages=[{"role":"user","content": "...email text..."}]
)
print(result.model_dump())
# Output: {'category':'collaboration','sentiment':'positive','urgency':'low',...}
```

**引用方式**：
```
Jason Liu. "Instructor: Structured Outputs for LLMs". GitHub, 2023-2026.
Jason Liu. "Practical LLM Engineering". jxnl.co, 2024-2026.
```

---

## 第 17 位：Addy Osmani

| 维度 | 内容 |
|------|------|
| **身份** | Google Chrome DevTools/Lighthouse → Google Cloud AI 总监。14+ 年 Google 工程经验 |
| **为什么必须学** | 在 AI 辅助编程时代，他是守护**代码质量**的旗帜人物。你能用 Cursor/Codex 写 10 倍代码，但不能让代码质量崩掉。他的新书 *Beyond Vibe Coding* 专门解决这个问题 |
| **与你的关联** | 对应 ADPS 的 A5 Guardrail Sandwich（AI 生成代码的质量门禁）、G4 Hooks Pipeline（pre-commit CI）、F1 Generator-Critic（代码审查） |
| **从哪里开始** | addyosmani.com，Substack |
| **优先级** | L4 / P0 必看 |

**核心贡献**：
- **"把 AI 当 junior developer"** — 这是 *Beyond Vibe Coding* 的核心。AI 写的代码你来做 code review，而不是反过来
- Chrome DevTools / Lighthouse / Core Web Vitals — 定义了"什么是好的网页"的工业标准
- *Learning JavaScript Design Patterns* — JS 设计模式圣经，现在出到第二版（含 React/Next.js 模式）
- *The Effective Software Engineer* — 不只写代码，而是**有效**地写代码

**详细的 L4 学习路径**：

| 天 | 任务 | 输出 |
|----|------|------|
| 1-3 | 读 *Beyond Vibe Coding*（免费 Sublime 版本在 substack） | 总结 10 条 AI 代码质量的检查清单 |
| 4 | 读 "Treat AI as a Junior Developer" | 设计一个 AI 代码的 code review 流程 |
| 5-6 | 读 *The Effective Software Engineer*（聚焦测试和验证章节） | 给当前项目加上 pre-commit + CI 检查 |
| 7 | 读 *Learning JavaScript Design Patterns* 的 Module/Observer/Facade 章节 | 理解设计模式在 AI 代码里的应用 |

**核心思想**：
> "AI won't replace developers who use AI. Developers who use AI will replace developers who don't."

> "Treat AI like a junior developer: review their code, test their output, and never assume correctness."

**引用方式**：
```
Addy Osmani. "Beyond Vibe Coding". addyosmani.com, 2026.
Addy Osmani. "Learning JavaScript Design Patterns, 2nd Ed.". O'Reilly, 2023.
Addy Osmani. "The Effective Software Engineer". addyosmani.com, 2025.
```

---

## 第 18 位：Shreya Shankar

| 维度 | 内容 |
|------|------|
| **身份** | UC Berkeley PhD，前 Google Brain，专攻生产 ML 工程 |
| **为什么必须学** | 她的博士研究和 blog 聚焦在生产 ML 系统的最难问题：数据漂移怎么检测、模型退化怎么发现、人工+AI 的反馈闭环怎么设计 |
| **与你的关联** | 对应 ADPS 的 G5 Observability——Agent 上线后的数据闭环和监控 |
| **从哪里开始** | shreya-shankar.com，Twitter: `@sh_reya` |
| **优先级** | L4 / 了解数据闭环 |

**核心贡献**：
- **ML 数据工程** — 数据标注、数据验证、数据漂移检测的工业最佳实践
- **Human-in-the-loop 的数据视角** — 不只是审批，而是用人的反馈持续优化模型
- **"ML Testing is not Software Testing"** — ML 系统的测试和传统软件测试的根本区别

**引用方式**：
```
Shreya Shankar. "Production Machine Learning Engineering". shreya-shankar.com, 2023-2026.
```

---

## 第 19 位：宝玉

| 维度 | 内容 |
|------|------|
| **身份** | 前微软/字节跳动 AI 产品负责人 |
| **为什么必须学** | 中文圈最早系统讨论 AI Agent **产品化**的人之一。大部分 AI 教程讲技术，他讲"这个产品到底解决什么问题"——你做 Dr. Pen 客服、达人邮件，最需要的就是这种产品思维 |
| **与你的关联** | 和 FDE 机制互补——宝玉讲"做什么产品"，FDE 讲"怎么交付到现场" |
| **从哪里开始** | 微信公众号：宝玉 |
| **优先级** | L5 / 每周跟 |

**核心贡献**：
- AI 产品设计方法论：如何定义 agent 的能力边界（什么它做，什么它不该做）
- Agent 评估的产品视角：不只是技术指标（准确率/召回率），还有用户满意度、留存、转化
- 中文 AI 产品圈的持续观察

**引用方式**：
```
宝玉. AI 产品设计与 Agent 实践. 微信公众号, 2024-2026.
```

---

## 第 20 位：梁博（东方屹腾）

| 维度 | 内容 |
|------|------|
| **身份** | 东方屹腾创始人，ADPS 企业落地案例的第一实践者 |
| **为什么必须学** | 他是真正的 FDE 式实践者——从业务现场出发，把 ADPS 的模式矩阵搬到真实企业的生产系统。黄佳给了理论框架，梁博给了"怎么做" |
| **与你的关联** | 对应你的 FDE 交付机制——他是把"现场取证→拆流程→接工具→最小验证→沉淀组件"走通了第一遍的人 |
| **从哪里开始** | adpsagent.com 案例库 |
| **优先级** | L5 / 持续参考 |

**核心贡献**：
- 执行型 Agent 的企业落地实践
- 从 ADPS 理论到可运行系统的完整转化
- FDE 交付过程的真实经验（踩过的坑）

**引用方式**：
```
梁博. ADPS 企业落地案例. adpsagent.com 案例库, 2026.
```

---

# 第二部分：5 层递进学习路线

## 时间安排

| 层 | 时长 | 目标 | 核心人物 |
|----|------|------|---------|
| **L1** | 3 周 | 理解 LLM 底层 + Agent 基本框架 | Karpathy, Lilian Weng, Logan Kilpatrick |
| **L2** | 4 周 | 能动手做 RAG、区分 Workflow/Agent | Simon Willison, Anthropic, Jerry Liu, Riley Goodside, Greg Kamradt |
| **L3** | 5 周 | 能用 ADPS 选型、编排 Agent | 黄佳, Harrison Chase, Swyx, Yohei Nakajima, Hamza |
| **L4** | 5 周 | 能建评估体系、CI/CD、监控 | Chip Huyen, Eugene Yan, Jason Liu, Addy Osmani, Shreya Shankar |
| **L5** | 持续 | 应用到真实业务、沉淀可复用资产 | 宝玉, 梁博, 黄佳（持续参考 ADPS） |

---

## L1：基础理论（3 周）

### 目标
完成 L1 后，你能：
1. 解释 Transformer 从 token 到输出的完整流程
2. 画出 Agent = LLM + Memory + Planning + Tool Use 的架构图
3. 理解为什么 Karpathy 说"Wiki 比 RAG 好"

### Week 1：LLM 底层原理

| 天 | 任务 | 材料 | 输出 | 预计时间 |
|----|------|------|------|---------|
| 1 | LLM 全景入门 | Karpathy "Intro to LLMs" (YouTube, 1h) | 笔记：pretraining vs finetuning vs RLHF | 1.5h |
| 2-3 | Transformer 手写 | Karpathy "Let's build GPT" (2h)，每 15 分钟暂停跟着写 | Colab 上跑通 nanoGPT；理解 tokenizer → embedding → attention → MLP → output | 6h |
| 4-5 | 自注意力的数学 | Jay Alammar "The Illustrated Transformer" + Karpathy "Attention" 章节 | 能手算一个简化的 attention 矩阵（Q×K/√d×V） | 4h |
| 6 | 回顾 + 写总结 | 把第1-5天的笔记整理成一篇 | 1500 字总结："LLM 是怎么工作的——从 token 到输出的完整旅程" | 2h |
| 7 | 休息 / 复习 | 看 LearnWithRen "Transformer 数学推导" (B站) | 可选 | — |

**Week 1 检查清单**：
- [ ] 能说出 Transformer 的 6 个组件（Input Embedding, Positional Encoding, Multi-Head Attention, Feed Forward, Add & Norm, Linear + Softmax）
- [ ] 能解释 Q、K、V 在 Attention 里各是什么角色
- [ ] 跑通了 nanoGPT 的训练循环
- [ ] 理解了 token 和 tokenizer 的关系

### Week 2：Agent 基本框架

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 8-9 | Agent 三组件框架 | Lilian Weng "LLM Powered Autonomous Agents" 全文 | 画出 Agent 架构图（LLM → Memory → Planning → Tool → LLM 循环） | 4h |
| 10 | Planning 详解 | Lilian Weng 博客：Task Decomposition + Self-Reflection | 笔记：CoT / ToT / ReAct / Plan-and-Solve 的区别和适用场景 | 2h |
| 11 | Memory 详解 | Lilian Weng 博客：Sensory/Short-term/Long-term Memory | 笔记：三种 memory 的存储、检索、更新机制 | 2h |
| 12 | Tool Use 详解 | Lilian Weng 博客：Function Calling / MRKL / Toolformer | 动手：用 Python 调一次真实的 function calling | 3h |
| 13 | 综合理解 | 把 Lilian Weng 的框架和 ADPS 框架做对比 | 笔记：两种框架的异同点；各自的优势 | 2h |
| 14 | 休息 / 复习 | Karpathy "How I use LLMs" (1.5h) | 模仿他的工作流 | — |

**Week 2 检查清单**：
- [ ] 能画出 Agent = LLM + Plan + Memory + Tool 的完整架构图
- [ ] 能解释 ReAct 循环的每一步（Thought → Action → Observation → ...）
- [ ] 知道短期记忆（in-context）和长期记忆（vector DB）的技术实现区别
- [ ] 自己调过一次 function calling API

### Week 3：工具链搭建 + LLM Wiki 模式

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 15 | 装环境 | pip install llm, openai, instructor, numpy | 能通过 llm CLI 调任何模型 | 1h |
| 16 | llm 工具实验 | 用 llm 做 20 个实验（见前面 Simon Willison 章节的练习列表） | llm 实验日志 | 3h |
| 17 | LLM Wiki 模式 | Karpathy GitHub gist + 你的 agent-engineering-framework 第一部分 | 理解 RAG vs Wiki 的根本区别 | 2h |
| 18-19 | 手写最简 RAG | 参考前面 Jerry Liu 章节的 50 行代码 | 跑通一个自己的 RAG | 3h |
| 20-21 | L1 综合回顾 | 把所有 L1 产出整理成一份文档 | "L1 结业报告：我理解的 LLM 和 Agent" | 4h |

**L1 结业标准**：
- 能不看资料说清楚"从用户提问到模型回答"的完整链路
- 能自己跑通 RAG 的最简实现
- 知道 Agent 的核心组件是什么、各解决什么问题

---

## L2：工程入门（4 周）

### 目标
完成 L2 后，你能：
1. 搭建一个可用的 RAG 系统（含切片策略、混合检索、引用来源）
2. 区分什么时候用 Workflow、什么时候用 Agent
3. 写出有效的 prompt，用 Instructor 做结构化输出

### Week 4：Agent 范式 + Prompt 工程

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 1-2 | Workflow vs Agent | Anthropic "Building Effective Agents" 全文 | 画出决策树：什么时候用 workflow、什么时候用 agent | 3h |
| 3 | Claude Code hooks | Anthropic hooks 文档 | 写一个 PreToolUse bash 脚本 | 2h |
| 4-5 | Prompt 工程系统性学习 | Riley Goodside 推文 + Anthropic prompt guide | 10 条 prompt 最佳实践清单 | 3h |
| 6-7 | 结构化输出 | Jason Liu 的 Instructor 库文档 | 用 Pydantic + Instructor 让 LLM 输出结构化数据 | 3h |

### Week 5-6：RAG 工程化

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 8-9 | RAG 101 | LlamaIndex Quick Start | 跑通第一个 LlamaIndex RAG | 3h |
| 10-12 | 切片策略对比 | Greg Kamradt "Chunking Strategies" | 对同一文本用 6 种策略切片，跑检索对比 | 6h |
| 13-14 | 12 种高级 RAG 模式 | Jerry Liu LlamaIndex 文档 | 笔记：每种模式的适用场景 | 4h |
| 15-17 | 动手：建你自己的客服 RAG | Dr. Pen FAQ + 产品文档 | 能回答 80% 简单问题、引用来源、无法回答时转人工 | 8h |
| 18-21 | 混合检索 + Agentic RAG | LlamaIndex + 小实验 | RAG 系统 v2：加 keyword search + iterative retrieval | 8h |

### Week 7：Simon Willison 实战

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 22-23 | SQLite + LLM | Simon Willison 博客系列 | 建一个 SQLite 存 embedding 的项目 | 4h |
| 24-25 | Prompt injection | Simon Willison 博客系列 | 5 种攻击 + 5 种防御的总结 | 3h |
| 26-28 | L2 综合项目 | 整合前面学的：RAG + Agent + 评估 | 一个能用的 Dr. Pen 客服 Agent | 10h |

**L2 结业标准**：
- 有一个能工作的 RAG 系统（含切片策略、混合检索、引用来源）
- 能解释 Workflow 和 Agent 的工程区别
- 能用 Instructor 做结构化输出
- 知道 6 种切片策略的选择条件

---

## L3：系统设计（5 周）

### 目标
完成 L3 后，你能：
1. 用 ADPS 六步选型法为任何 Agent 项目做模式选型
2. 用 LangGraph 实现多步骤 Agent 工作流
3. 区分 33 个模式各自的适用场景

### Week 8-9：ADPS 矩阵

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 1-3 | ADPS 7×6 矩阵 | adpsagent.com 白皮书 | 自己画出完整 7×6 矩阵，每个格子填上模式名称 | 5h |
| 4-5 | 认知功能深读 | 感知 4 + 记忆 5 + 推理 5 个模式 | 每个模式一句话总结 + Hermes 对应工具 | 4h |
| 6-7 | 拓扑功能深读 | 行动 5 + 反思 4 + 协作 6 + 治理 5 | 标注每个模式的 ADPS 坐标 | 4h |
| 8 | 五个工程契约 | adpsagent.com 契约章节 | 拿邮件 Agent 场景，检查 5 个契约 | 2h |
| 9-10 | 六步选型法 | 为邮件 Agent 做完整选型 | ADPS 选型报告 | 4h |

### Week 10-11：LangGraph 编排

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 11-12 | LangGraph Quick Start | LangGraph 文档 | 跑通第一个 StateGraph | 4h |
| 13-14 | 条件边 + 循环 | LangGraph tutorial | 写一个"分类→生成→审核→修稿"四节点图 | 4h |
| 15-16 | Human-in-the-loop | LangGraph interrupt/resume | 在流程中插入人工审批节点 | 3h |
| 17-18 | Multi-agent | LangGraph supervisor + workers | 层级委派的 LangGraph 实现 | 4h |
| 19-20 | 并行 + Checkpointing | LangGraph 进阶 | Fan-out/Gather + 中断恢复 | 4h |

### Week 12：行业全景 + 自治 Agent

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 21-22 | Latent Space 精选 | 5 期播客（见前面 Swyx 章节推荐） | 行业全景笔记 | 4h |
| 23 | Yohei BabyAGI | GitHub + 手写最简版本 | 理解自治 Agent 的循环模式 | 3h |
| 24-26 | Harrison Chase 演讲 | "State of AI Agents" + "What is LangGraph" | 总结 Agent 行业 5 个趋势 | 2h |
| 27-30 | L3 综合项目 | 用 ADPS 选型 + LangGraph 实现邮件 Agent | 可运行的邮件 Agent 原型 | 10h |

**L3 结业标准**：
- 能用 ADPS 独立完成一个新 Agent 的模式选型
- 能用 LangGraph 实现 5 节点以上的 Agent 工作流
- 知道 C1（层级委派）、C2（扇出聚合）、C4（交接链）的代码实现

---

## L4：生产落地（5 周）

### 目标
完成 L4 后，你能：
1. 为 Agent 建完整的评估体系（Golden Set + Ragas + promptfoo）
2. 挂上 CI/CD——每次改 prompt 自动跑评估
3. 用 Langfuse 做成本监控
4. 建立 AI 代码质量门禁

### Week 13-14：评估体系

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 1-2 | 建 Golden Set | Jason Liu 评估方法论 | 50 条真实问题 + 标注答案 | 4h |
| 3-4 | Ragas 入门 | Ragas 文档 | 跑通 Ragas 评估 pipeline | 3h |
| 5-6 | promptfoo | promptfoo 文档 | 对比 5 个 prompt 变体 | 3h |
| 7-8 | 评估 + CI | GitHub Actions + promptfoo | 每次 PR 自动跑评估 | 4h |

### Week 15-16：部署与监控

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 9-11 | 部署 Agent | Chip Huyen *AI Engineering* Ch 8 | 一个可被 API 调用的 Agent 服务 | 6h |
| 12-14 | Langfuse 监控 | Langfuse 文档 | Token 成本、响应时间、人工修改率的面板 | 6h |
| 15-16 | 数据闭环 | Shreya Shankar 博客 | 设计一个人工反馈→模型优化的闭环 | 4h |

### Week 17：AI 代码质量

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 17-19 | Beyond Vibe Coding | Addy Osmani 的 substack | AI 代码质量的 10 条检查清单 | 4h |
| 20 | Pre-commit 门禁 | pre-commit + Semgrep | 代码检查自动挂载 | 3h |
| 21 | Code review SOP | Addy Osmani 书 | "Review AI-generated code like a senior" 文档 | 2h |

### Week 18：L4 综合

| 天 | 任务 | 材料 | 输出 | 时间 |
|----|------|------|------|------|
| 22-28 | L4 综合项目 | 给 L3 做的邮件 Agent 加评估+CI+监控 | 生产级邮件 Agent v1 | 15h |

**L4 结业标准**：
- Golden Set 有 50 条标注数据
- CI 上挂了自动评估
- 有 Langfuse 成本监控
- 代码检查门禁已配置

---

## L5：企业实战（持续）

### 目标
把 L1-L4 的成果应用到真实业务，走通 FDE 循环，沉淀可复用资产。

### 持续任务

| 频率 | 任务 | 参考 |
|------|------|------|
| 每天 | Simon Willison 博客（5 分钟） | simonwillison.net |
| 每周 | 宝玉公众号（了解 AI 产品动态） | 微信公众号：宝玉 |
| 每周 | Latent Space 新播客（1 期） | latentspace.podcast |
| 每月 | Addy Osmani 新文章/substack | addyosmani.com |
| 每月 | ADPS 案例库更新 | adpsagent.com 案例库 |
| 每季度 | 回顾 4 个 ADPS 覆盖缺口 | 检查矩阵覆盖率 |

### FDE 循环

```
第 1 个月：选一个真实场景 → 进入现场 → 拆解流程
第 2 个月：做最小验证原型 → 用 Golden Set 评估
第 3 个月：上线 shadow 模式（只观察，不动作）→ 建监控
第 4 个月：半自动运行 → 沉淀组件（模板/MCP Server/Eval Case）
第 5 个月：复盘 → 降低下一次部署成本 → 开第二个场景
```

---

# 第三部分：4 个实战项目

## 项目 1：邮件 Agent（首选启动）

**参考专家**：Simon Willison + Jason Liu + 梁博
**ADPS 模式**：M2 RAG + A2 Plan-and-Execute + G1 Approval Gate + G3 Progressive Commitment

**里程碑**：

| 阶段 | 交付物 | L 层级 |
|------|--------|--------|
| M1 | 能读 Gmail、按达人分类 | L2 完成 |
| M2 | 能生成回复草稿（用 Instructor 结构化输出） | L3 完成 |
| M3 | Golden Set 50 条 + Langfuse 监控 | L4 完成 |
| M4 | 30 天渐进承诺：shadow → 草稿 → 半自动 → 全自动 | L5 完成 |

## 项目 2：客服 RAG

**参考专家**：Jerry Liu + Greg Kamradt + Jason Liu
**ADPS 模式**：M2 RAG + P1 Context Triage + A4 Minimal Tool Set

| 阶段 | 交付物 |
|------|--------|
| M1 | 知识库建好（FAQ + 产品 + 政策），能回答 80% 简单问题 |
| M2 | 引用来源 + 幻觉率 < 5% |
| M3 | Golden Set 100 条 + CI 自动评估 |
| M4 | 人工转接率下降 30% |

## 项目 3：AI 代码 Review Agent

**参考专家**：Addy Osmani + Anthropic + Harrison Chase
**ADPS 模式**：F1 Generator-Critic + C3 Adversarial Review + G4 Hooks Pipeline

| 阶段 | 交付物 |
|------|--------|
| M1 | 对 AI 生成代码做 code review |
| M2 | 代码质量门禁（pre-commit + CI + Semgrep） |
| M3 | 区分"风格问题"和"逻辑错误" |
| M4 | 沉淀 20 个常见 AI 代码错误模式 |

## 项目 4：视频/内容拆解 Agent

**参考专家**：黄佳 + Chip Huyen
**ADPS 模式**：P3 Progressive Discovery + P4 Multi-Modal Fusion + A3 Prompt Chaining

| 阶段 | 交付物 |
|------|--------|
| M1 | 能拆解视频字幕，提取关键帧 |
| M2 | 按 SOP 模板生成结构化报告 |
| M3 | 1 条视频从 2 小时降到 20 分钟 |
| M4 | 沉淀可替换的拆解模板（广告/评测/教程） |

---

# 附录 A：问题→人物速查

```
问题                                      →    查谁
─────────────────────────────────────────────────────
LLM 底层原理不清楚                         →    Andrej Karpathy
Agent 拆任务/记忆/工具怎么设计              →    Lilian Weng + 黄佳
RAG 检索不到 / 切片太大                    →    Jerry Liu + Greg Kamradt
Prompt 怎么写好                             →    Simon Willison + Jason Liu + Riley Goodside
Agent vs Workflow 边界怎么定                →    Anthropic Blog + 黄佳
Agent 部署后怎么监控                        →    Chip Huyen + Eugene Yan
多 Agent 怎么协同                           →    黄佳(C1-C6) + Harrison Chase(LangGraph)
AI 写的代码质量差                          →    Addy Osmani + Swyx
评估体系怎么建                              →    Jason Liu + Chip Huyen
Agent 产品该做什么                           →    宝玉 + 梁博
怎么从 Demo 到生产系统                      →    Chip Huyen + 梁博
企业级权限和安全怎么管                      →    黄佳(G1-G5) + Chip Huyen
Google AI 生态怎么用                        →    Logan Kilpatrick + Addy Osmani
技术趋势往哪走                              →    Swyx (Latent Space) + Yohei Nakajima
Agent 编排框架怎么选                        →    Harrison Chase + Hamza
数据漂移和模型退化怎么发现                  →    Shreya Shankar + Chip Huyen
```

---

# 附录 B：完整资源地图

## 免费资源

| 资源 | 作者 | 类型 | 链接 |
|------|------|------|------|
| Let's build GPT | Karpathy | 视频 | YouTube |
| LLM Powered Autonomous Agents | Lilian Weng | 文章 | lilianweng.github.io |
| Things we learned about LLMs | Simon Willison | 文章 | simonwillison.net |
| Building Effective Agents | Anthropic | 文章 | anthropic.com/research |
| ADPS 白皮书 | 黄佳 | 文档 | adpsagent.com |
| ADPS 代码 | 黄佳 | 代码 | GitHub |
| LangGraph 教程 | Harrison Chase | 文档+视频 | langchain.com |
| Latent Space 播客 | Swyx | 播客 | latentspace.podcast |
| Chunking Strategies | Greg Kamradt | 文章+代码 | gregkamradt.com |
| Prompt Engineering Tips | Riley Goodside | Twitter | @goodside |
| Google AI Studio | Logan Kilpatrick | 平台 | aistudio.google.com |

## 付费资源（最值得买的）

| 资源 | 作者 | 价格 | 理由 |
|------|------|------|------|
| *AI Engineering* | Chip Huyen & Eugene Yan | ~$50 | 全链路工程唯一权威 |
| *Beyond Vibe Coding* | Addy Osmani | 免费版有 | AI 代码质量 |
| *Learning JavaScript Design Patterns* | Addy Osmani | ~$40 | 设计模式圣经 |
| *The Effective Software Engineer* | Addy Osmani | ~$35 | 工程效能 |

---

# 附录 C：工具栈速查

| 层 | 工具 | 用途 | 学习顺序 |
|----|------|------|---------|
| LLM 接口 | llm CLI (Simon Willison) | 命令行调任何模型 | L1 |
| LLM 接口 | OpenAI / Gemini SDK | Python 原生调用 | L1 |
| RAG | LlamaIndex | 完整 RAG 框架 | L2 |
| RAG | Dify | 低代码 AI 应用 | L2 |
| 切片 | Greg Kamradt 的脚本 | 实验不同切片策略 | L2 |
| 结构化输出 | Instructor (Jason Liu) | Pydantic + LLM | L2 |
| Agent 编排 | LangGraph | 状态图编排 | L3 |
| 评估 | Ragas | RAG 评估 | L4 |
| 评估 | promptfoo | Prompt 对比 | L4 |
| 监控 | Langfuse | LLM 可观测性 | L4 |
| CI | GitHub Actions | 自动跑评估 | L4 |
| 代码质量 | Semgrep + pre-commit | AI 代码门禁 | L4 |

---

> **制作说明**：
> 本指南整合了 20 位 Agent 工程领域关键人物的公开观点和研究成果。
> 所有人物、著作、开源项目的归属均已标注。欢迎 PR 补充新的学习资源和实战案例。
>
> **版本**：v2.0
> **License**：MIT
> **维护者**：peterx998
