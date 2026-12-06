# Idea Validator (`idea-validator`)

> **先找轮子，再判真伪，定方案后开工。**  
> An AI Agent Skill that stops your coding assistant from blindly rushing into code—forcing competitor research on GitHub & the web, brutal honesty on demand validation, and a wheel-first MVP plan before writing a single line of code.

---

## 为什么需要这个 Skill？ / Why Idea Validator?

大多数 AI 编程助手在听到“我想做一个……”时，会立刻迎合你并开始脚手架建项目、写代码。结果往往是：
- 写了一半才发现 **GitHub 上早已有几万 Star 的成熟开源项目**；
- 花了几天才意识到这是一个 **伪需求** 或现有免费工具已经解决得更好；
- 从零手撸了大量本可以直接复用的轮子。

**`idea-validator`** 为 AI Agent 加上一道“产品与架构刹车片”，强制按以下四步执行：

1. **想法拆解**：提炼目标用户、核心痛点与预期产品形态。
2. **全网与 GitHub 找轮子**：实时检索最火的商业网站/SaaS、成熟软件与高 Star 开源项目，横向对比功能、架构、技术栈、维护状态与优缺点。
3. **真实需求客观评估**：拒绝盲目捧场，从痛点刚性、迁移成本、市场壁垒和 ROI 给出明确判断（🟢 值得推进 / 🟡 建议二开或缩小范围 / 🔴 伪需求劝退）。
4. **可落地方案与确认门禁**：给出“二开 vs 胶水集成 vs 轻量自研”的 MVP 规划与技术栈选型，**必须等你明确确认后才开始写代码**。

---

## 目录结构 / Structure

```text
idea-validator/
├── SKILL.md                           # Skill 核心指令与四阶段工作流
├── references/
│   └── evaluation-framework.md        # 多维度检索策略与真伪需求判断清单
├── README.md
└── LICENSE
```

---

## 快速安装 / Installation

### 1. Google Antigravity（全局生效）

将本仓库克隆到 Antigravity 全局 Skills 目录：

```bash
# macOS / Linux
git clone https://github.com/2879966312/idea-validator.git ~/.gemini/config/skills/idea-validator

# Windows (PowerShell)
git clone https://github.com/2879966312/idea-validator.git "$env:USERPROFILE\.gemini\config\skills\idea-validator"
```

### 2. 项目级使用（适配 Antigravity / Claude Code / Codex / Cursor 等支持 Agent Skills 标准的工具）

将本目录放入项目的 `.agents/skills/idea-validator` 下即可：

```bash
git clone https://github.com/2879966312/idea-validator.git .agents/skills/idea-validator
```

---

## 使用方式 / Usage

安装后开启新对话，直接用自然语言提出你的想法即可自动触发，例如：

- `我想做一个自动整理科研论文并生成播客的工具`
- `帮我开发一个本地优先的个人记账桌面应用`
- `I have an idea for a Chrome extension that summarizes GitHub PRs`

Agent 会先输出一份完整的**竞品对比 + 需求真伪评估 + MVP 方案**，并在最后停下来等你确认，确认后再动手写代码。

---

## License

MIT License
