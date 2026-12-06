# Evaluation Framework & Search Playbook

Use this reference during Phases 2–4 to ensure thorough research and consistent, unsentimental evaluation.

## 1. Multi-Angle Search Strategy

Run at least 2–3 distinct search queries covering both open-source and commercial ecosystems:
- **GitHub Open Source**: `"<English core concept>" site:github.com`, `"awesome-<domain>" site:github.com`, `"<concept> open source alternative"`
- **Commercial / SaaS / Indie**: `"<concept> best tools"`, `"<concept> product hunt"`, `"<concept> alternative reddit"`
- **Chinese Ecosystem**: `"<中文核心概念> 开源 github"`, `"<中文概念> 工具 推荐 替代"`

When inspecting a GitHub project, verify whenever available:
- Star count & recent commit date (avoid recommending unmaintained/archived repos as active wheels without warning the user).
- License (MIT / Apache-2.0 for commercial-friendly reuse vs. AGPL / GPL / proprietary).
- Deployment complexity (single binary / Docker Compose / SaaS-only / heavy microservices).

---

## 2. Demand Authenticity Checklist (需求真伪判断维度)

Evaluate each dimension honestly:

| Dimension | Real Demand Signals (真需求特征) | Pseudo-Demand Red Flags (伪需求信号) |
| :--- | :--- | :--- |
| **痛点频率与刚性** | 高频发生，当前人工处理耗时、易错或成本高 | 低频场景，或只是“有个这功能好像挺酷” |
| **现有替代方案** | 现有工具割裂、昂贵、不开源、或不支持关键本地/垂直场景 | 已有免费、成熟、一键可用的官方或主流工具覆盖 95% 需求 |
| **用户迁移意愿** | 痛点足够大，用户愿意迁移数据/改变工作流甚至付费 | 迁移成本高于收益，用户宁愿继续用微信/Excel/现有工具 |
| **核心驱动力** | 围绕具体业务结果（省时间、赚钱、降风险）设计 | 为了套用某个热门技术（如硬塞 AI Agent / 区块链）而找场景 |
| **商业/可持续性** | 成本可控，有清晰留存或自用长期价值 | 依赖高昂 API 成本、脆弱爬虫或灰色合规边界 |

---

## 3. Wheel-First Decision Matrix (轮子复用决策)

Before proposing custom code, evaluate:
1. **Direct Adoption (直接用现成的)**: If a free SaaS or open-source repo already fits >= 85% of needs, recommend using it directly (possibly with minor config/plugins).
2. **Fork / Secondary Dev (基于开源二开)**: If an MIT/Apache-2.0 repo fits 60%–85% of needs, propose forking or building a plugin/wrapper around it.
3. **Glue / Low-Code / Script (胶水层集成)**: If the essence is connecting existing APIs/services, prefer lightweight scripts, workflows, or existing SDKs over full-stack apps.
4. **Custom MVP (轻量自研)**: Only choose custom development when existing wheels are overly bloated, incompatible in license/architecture, or miss the core differentiator—and still maximize mature libraries (auth, UI, ORM, parsers).
