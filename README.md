# creation · 个人创作总仓

> **创作没有定式。** 前期先 Vibe 探索真实体感，摸出规律后再切入 Harness Loop 系统深挖；机械脚本与工程基建只承接确定性的构建、校验、归档与发布体力活，玩法构思、听感探索与研究判断始终留给人与 Agent 自由碰撞。

本仓库通过 Git Submodule 聚合三块独立的创作工作区，对应个人站 [`wangjinghong.com/creation/`](https://www.wangjinghong.com) 下的作品与研究产出。跨创作领域的共性决策记录见 [`docs/adr/`](docs/adr/README.md)。

| 子仓库 | 领域 | 说明 |
| :--- | :--- | :--- |
| [`game`](https://github.com/ceilf6/game) | 游戏创作 | 从简单规则的化学反应出发，探索策略涌现与声画动觉体验 |
| [`music`](https://github.com/ceilf6/music) | 音乐创作 | 自由听感迭代、采样级无损 FLAC 归档与流媒体/个人站发行管线 |
| [`paper`](https://github.com/ceilf6/paper) | 学术研究 | 智能体协作机制实验、决策记录（ADR）与论文写作（私有子模块） |

## 创作决策记录（ADR）

- [ADR-0001：创作工作流分层——前期 Vibe 探索找感觉，摸出规律后再切入 Harness Loop 深挖](docs/adr/0001-vibe-first-then-harness-loop.md)
- [ADR-0002：作品独立审美原则——每件创作以自身实际体验为准，不迎合个人网站或外部风格](docs/adr/0002-independent-aesthetic-per-creation.md)
- [ADR-0003：人机创作团队的即时领域教学——随手把专业概念讲透，保持上下文同频](docs/adr/0003-just-in-time-domain-teaching.md)

## 拉取与更新

```bash
# 克隆公开工作区与有权限访问的私有子模块
git clone --recurse-submodules https://github.com/ceilf6/creation.git

# 同步各子模块远端最新主干
git submodule update --init --remote
```
