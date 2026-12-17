# creation · 个人创作总仓

> **创作没有定式。** 机械脚本与工程基建只承接确定性的构建、校验、归档与发布体力活，玩法构思、听感探索与研究判断始终留给人与 Agent 自由碰撞。

本仓库通过 Git Submodule 聚合三块独立的创作工作区，对应个人站 [`wangjinghong.com/creation/`](https://www.wangjinghong.com) 下的作品与研究产出：

| 子仓库 | 领域 | 说明 |
| :--- | :--- | :--- |
| [`game`](https://github.com/ceilf6/game) | 游戏创作 | 从简单规则的化学反应出发，探索策略涌现与声画动觉体验 |
| [`music`](https://github.com/ceilf6/music) | 音乐创作 | 自由听感迭代、采样级无损 FLAC 归档与流媒体/个人站发行管线 |
| [`paper`](https://github.com/ceilf6/paper) | 学术研究 | 智能体协作机制实验、决策记录（ADR）与论文写作（私有子模块） |

## 拉取与更新

```bash
# 克隆公开工作区与有权限访问的私有子模块
git clone --recurse-submodules https://github.com/ceilf6/creation.git

# 同步各子模块远端最新主干
git submodule update --init --remote
```
