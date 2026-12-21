# creation · 个人创作总仓准则

本仓库聚合 `game`（游戏创作）、`music`（音乐创作）、`paper`（学术研究）三个子仓库。跨创作领域的共性方法论与关键边界记录于 [`docs/adr/`](docs/adr/README.md)。

## 核心工作流原则（默认适用 `game` 与 `music`）：前期 Vibe 找感觉，摸出规律后再切入 Harness Loop 深挖

详见 [ADR-0001](docs/adr/0001-vibe-first-then-harness-loop.md)：

- **前期探索（Vibe First）**：创作不同于已有固定路线的成熟业务增量维护。在新作品、新玩法或新灵感的早期孵化阶段，默认跳过繁重的固定 SDD 拆单与多轮前置方案会审，优先以最短路径 Vibe 出可玩、可听、可直观感受的鲜活原型，由创作者亲自体验后再碰撞下一步决策。
- **后期深挖（Harness Loop）**：当核心化学反应被验证成立、摸索出明确规律，需要系统性深挖机制、收紧工程与逻辑边界或冲刺正式发布时，再切入 `/review-board`（`plan` / `--code`）与自动化校验组成的 Harness Loop。
- **创作无定式与作品独立审美**（详见 [ADR-0002](docs/adr/0002-independent-aesthetic-per-creation.md)）：每件创作作品都是独立的，色调、布局、听感与表达方式**一律以作品自身的实际体验为准**，无需迎合 `wangjinghong.com` 个人网站主题色或前序作品风格；机械脚本与工程基建只承接确定性的体力活。
- **人机团队即时领域教学与子仓知识沉淀**（详见 [ADR-0003](docs/adr/0003-just-in-time-domain-teaching.md)）：人类创作者对具体领域的专业术语、测量指标或工具机制未必熟悉；Agent 在协作中遇到领域概念（如 `Remix`、`Stems`、`LUFS / dBTP`、游戏手感机制等）时须**随场景顺手用直白语言讲清“是什么、有什么用、对当前作品意味着什么”**，保持创作者团队（人 + AI）上下文实时同步。**同时遵循「总规则留父仓，具体领域知识沉子仓」**：每次完成领域教学后，须将讲过的概念与当前作品实例增量沉淀到**对应子仓库自身**的领域笔记中（如 `music/docs/domain-notes.md`、`game/docs/domain-notes.md`、`paper/docs/domain-notes.md`），**严禁把与具体领域耦合的教学内容堆入 `creation` 父仓库**。

## 跨子仓生效说明

由于 `agy`、`claude`、`codex` 默认从当前会话工作目录向上查找规则至最近的 `.git` 根目录即停止，在独立打开子仓库会话时不会自动越过 `.git` 边界读取本总仓文件。本机统一全局规则（`~/.agents/AGENTS.md`，软链同步至 `GEMINI.md` / `CLAUDE.md` / `AGENTS.md`）与 `game`、`music` 的 `AGENTS.md` 已显式路由至本总仓 `docs/adr/`。
