# creation · 个人创作总仓准则

本仓库聚合 `game`（游戏创作）、`music`（音乐创作）、`paper`（学术研究）三个子仓库。跨创作领域的共性方法论与关键边界记录于 [`docs/adr/`](docs/adr/README.md)。

## 核心工作流原则：前期 Vibe 找感觉，摸出规律后再切入 Harness Loop 深挖

详见 [ADR-0001](docs/adr/0001-vibe-first-then-harness-loop.md)：

- **前期探索（Vibe First）**：创作不同于已有固定路线的成熟业务增量维护。在新作品、新玩法或新灵感的早期孵化阶段，默认跳过繁重的固定 SDD 拆单与多轮前置方案会审，优先以最短路径 Vibe 出可玩、可听、可直观感受的鲜活原型，由创作者亲自体验后再碰撞下一步决策。
- **后期深挖（Harness Loop）**：当核心化学反应被验证成立、摸索出明确规律，需要系统性深挖机制、收紧工程与逻辑边界或冲刺正式发布时，再切入 `/review-board`（`plan` / `--code`）与自动化校验组成的 Harness Loop。
- **创作无定式**：机械脚本与工程基建只承接确定性的构建、校验、归档与发布体力活，审美取舍与创造力留给人与 Agent 自由碰撞。

## 跨子仓生效说明

由于 `agy`、`claude`、`codex` 默认从当前会话工作目录向上查找规则至最近的 `.git` 根目录即停止，在独立打开 `game`、`music`、`paper` 子仓库会话时，**不会自动越过 `.git` 边界读取本总仓文件**。要让本总仓的 ADR 在子仓会话中生效，需在各子仓的 `AGENTS.md`（或本机全局规则 `~/.gemini/config/GEMINI.md`、`~/.claude/CLAUDE.md`、`~/.codex/AGENTS.md`）中保留对本总仓方法论的摘要或路径指引。
