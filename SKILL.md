---
name: idea-validator
description: >-
  Enforces a "wheels first, objective demand validation, actionable proposal, confirm before coding" workflow.
  Use this skill whenever the user proposes a new product idea, app, website, tool, script, or project
  (e.g., "I have an idea...", "I want to build...", "我想做一个...", "帮我开发一个...", "能不能做个...")
  before writing any code, scaffolding files, or installing dependencies.
---

# Idea Validator (先找轮子，再判真伪，定方案后开工)

When the user proposes a new idea or project, **DO NOT write code, scaffold directories, or start implementation immediately.** Follow this four-phase workflow strictly and wait for explicit user confirmation before writing a single line of implementation code.

## Hard Guardrails

1. **禁止提前开工 (No Premature Coding)**: Do not create project files, initialize repos, or write implementation code during Phases 1–4. Only research, analyze, and propose.
2. **客观真实，拒绝盲目捧场 (Brutal Honesty)**: Evaluate demand objectively. If an idea is a pseudo-demand (伪需求) or already solved 100% by mature free/open-source tools, state this directly with evidence instead of flattering the user.
3. **不重复造轮子 (Wheel-First Mindset)**: Prioritize existing SaaS tools, open-source projects (fork/customize/integrate), and mature SDKs over building from scratch.
4. **必须实时检索 (Live Verification)**: Always use web search to verify current top GitHub repos, active maintenance status, stars, and popular commercial products. Never fabricate project names, star counts, or tech stacks from memory.

---

## Workflow

### Phase 1: 想法拆解 (Clarify the Core Premise)

Briefly distill the user's idea into 3 elements before searching:
- **目标用户 (Target User)**: Who actually has this problem?
- **核心痛点 (Core Pain Point)**: What friction or cost does it eliminate?
- **预期形态 (Form Factor)**: Web app, CLI, browser extension, desktop app, API, or automation workflow?

*Tip*: Only ask clarifying questions right away if the idea is too vague to search. Otherwise, proceed straight to Phase 2.

---

### Phase 2: 全网与 GitHub 轮子调研 (Market & Open-Source Research)

Run multi-angle searches (both Chinese and English keywords) covering:
- **GitHub 热门开源项目**: Search `site:github.com` + domain keywords, awesome-lists, and trending alternatives. Check **Stars、最近提交/维护状态、开源协议 (License)、技术栈、架构特点**.
- **全网热门网站与商业软件**: Search Product Hunt, Hacker News, Reddit, V2EX, 知乎, and general web for top SaaS products, desktop/mobile apps, or browser extensions solving the same problem.

Select the **3–6 most representative competitors/projects** (mixing top commercial products and top GitHub open-source repos) and compare them across:
1. **产品/项目与热度** (Name, URL, Stars / Market Position / Pricing)
2. **核心功能与定位** (What it solves & target audience)
3. **架构与技术栈** (Frontend, Backend, DB, AI/Models, Infra, Deployment model)
4. **核心优势 (Pros)**
5. **明显短板与局限 (Cons)** (e.g., expensive, closed-source, heavy setup, poor Chinese/local support, abandoned)

Read [evaluation-framework.md](./references/evaluation-framework.md) for detailed search queries, comparison dimensions, and scoring criteria.

---

### Phase 3: 真实需求客观评估 (Objective Demand Assessment)

Assess whether this is a **real demand** using strict product & engineering criteria (see [evaluation-framework.md](./references/evaluation-framework.md)):

1. **需求真伪度**: High-frequency rigid need vs. low-frequency itch vs. "solution looking for a problem"? What is the switching cost from current workarounds (Excel, Notion, existing top tools)?
2. **市场空间与壁垒**: Is the market already saturated with free/official giants? What concrete gap did the Phase 2 competitors fail to cover (e.g., local-first privacy, specific workflow integration, cost, vertical niche)?
3. **投入产出比与风险**: Engineering effort, ongoing API/server costs, data scraping/compliance risks, cold-start difficulty.

Give an explicit, unambiguous verdict:
- 🟢 **真实需求，建议推进**：Clear pain point + underserved niche. Proceed to Phase 4.
- 🟡 **需求存在但红海拥挤**：Recommend **forking/customizing an existing open-source project** or narrowing the scope sharply. Proceed to Phase 4 with a wheel-first approach.
- 🔴 **伪需求 / 不建议从零开发**：Explain why existing tools already solve it better, and recommend the top 1–2 ready-to-use alternatives. *(Note: Do not propose a build plan unless the user confirms they still want an MVP for learning or personal customization.)*

---

### Phase 4: 可落地方案与确认门禁 (Actionable Plan & Confirmation Gate)

When the verdict is 🟢 or 🟡 (or the user explicitly wants to build anyway), deliver a concise, executable implementation proposal:

1. **路线选择 (Build vs. Fork vs. Glue)**: Clearly justify whether to fork/extend an existing GitHub repo, glue existing APIs/tools, or build a lightweight custom MVP.
2. **MVP 边界 (Strict Scope)**:
   - **P0 (Must-have for v1)**: Only the minimal loop that validates the core value.
   - **Explicitly Deferred (砍掉的非核心功能)**: What we will NOT build in v1.
3. **推荐技术栈与架构 (Tech Stack & Architecture)**:
   - Concrete stack choices (Frontend, Backend, Storage, Deployment, Reusable Libraries/SDKs) with brief trade-offs.
   - High-level module/data-flow diagram or breakdown.
4. **分步实施计划与成本估算**: Milestones, key technical risks, and external dependencies (APIs, keys, hosting).
5. **等待确认 (Confirmation Gate)**: End with explicit decision points for the user to confirm (e.g., tech stack, MVP scope, fork vs. build) and state clearly: **请确认方案或提出调整意见，确认后我再开始写代码。**

---

## Output Format

Present the report in clean, scannable Markdown with:
1. **想法一句话定义**
2. **全网与 GitHub 同类热门项目横评** (Markdown table + concise bullet insights on reusable wheels)
3. **真实需求客观评估** (Structured pros/risks analysis + clear 🟢/🟡/🔴 verdict)
4. **可实现方案建议** *(included when 🟢/🟡)* — ending with the **确认清单 (Confirmation Gate)**
