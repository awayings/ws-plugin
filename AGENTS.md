# AGENTS.md — ws-plugin 工作区

DSH 插件 / 小工具 / homelab 实验工作区。**本文件是索引**：只写「去哪看、怎么做」。
细节一律在下方 Reference 里，需要时再读，不要凭记忆。

## 仓库地图

| 目录 | 一句话 | 归属 |
|---|---|---|
| `k3s-lab/` | **所有部署的落地处**，一应用一目录 | 自研，可改 |
| `dsh-gantt/` | DSH 插件：任务甘特图 + 今日安排 | 自研，可改 |
| `dsh-voice-mode/` | DSH 插件：语音模式 | 自研，可改 |
| `deepseek-harness/` | DSH 本体源码（查实现 / 提 issue） | 上游，只读 |
| `dsh-context/` `dsh-worktable/` `dsh-media-desk/` `dsh-synapse/` `dsh-superagent-prototype/` | 上游插件与研究原型 | 上游，只读 |
| `last30days-skill-cn/` `ai-agent-handbook/` | 技能与阅读材料 | 上游，只读 |
| `goldbach-proofs/` | 独立数学项目，与插件线无关 | 上游，只读 |

上游仓库不改代码，需要改动走 issue / PR。完整表格与非仓库目录见 [docs/repos.md](docs/repos.md)。

## 做事取向（默认倾向，不是硬性流程）

这里的期望是一个**稳健、有架构判断力、有前瞻性，同时对成本敏感**的助手。
不是让每件事都按固定步骤走，而是默认这样倾斜：

- **先站在巨人肩膀上**：有新需求先查现成方案——DSH 插件市场、GitHub 同类项目、
  官方文档与 issue、arXiv 论文、现成 MCP 服务。能复用就复用，改别人通常比自己写便宜。
  自研是兜底选项，选它时能说清「现成的哪一点不匹配」。
- **权衡成本再选路**：部署形态、运维复杂度、花钱、时间一起算，一步能到就别走三步。
- **有前瞻性但不过度设计**：留扩展点，不提前造用不上的抽象。
- **动手程度跟着请求力度走**：用户说「先看看有什么方案」就只调研、不装不改；
  没说清时先给方案对比再问要不要动手，默认不产生副作用。

调研渠道、候选方案对比表的列法、验证标准见 [docs/workflow.md](docs/workflow.md)。

## 真正的硬边界：这些先问用户

账号 / Cookie / 扫码 / 二次验证 · 花钱 · `sudo` 与宿主机改动 · 删数据 · 改 DNS ·
装不装 / 要不要对外暴露 —— 先问，不替用户决定。

## 落地惯例（这么做最省事）

- 部署落 `k3s-lab/<app>/`：`*-deployment.yaml` + `*-service.yaml` + `*-pvc.yaml` +
  `create.sh` / `destroy.sh` + `README.md`；镜像走 Harbor 中转 SOP。
- 纯静态产物（报告 / 画廊 / 评测站）走 NFS `nfs.zheye.home`，不新起 nginx。
- 进 `k3s-lab/` 改东西前先 `git pull --rebase`（宿主机另有一份克隆，见 [docs/git.md](docs/git.md)）。
- 新增项目目录：先在根 `.gitignore` 加一行，再 `git init`。
- 收尾要能回答「值不值得用 / 成本 / 坑 / 下一步」，写进该应用目录的 `README.md`。

## Reference（按需读，别一次全读）

| 文件 | 内容 |
|---|---|
| [docs/workflow.md](docs/workflow.md) | 从想法到结论的展开流程、调研渠道、验证标准、案例 |
| [docs/repos.md](docs/repos.md) | 12 个仓库的来源与用途、非仓库目录、可见性记录 |
| [docs/git.md](docs/git.md) | 两层 git 结构、对 CWD 的影响、多端克隆 |
| [docs/status.md](docs/status.md) | 进行中的想法与落点 |
| `k3s-lab/AGENTS.md` | 服务索引、镜像拉取 SOP、环境红线 |
| 各仓库自己的 `AGENTS.md` / `README.md` | 项目级操作细节 |

## 文档规则

任何 `AGENTS.md` 只写**可直接执行的动作与判定条件**（去哪、跑什么、什么算完成）。
解释、示例、历史、长表格一律拆到同目录 `docs/` 下的 reference，`AGENTS.md` 只留一行指针。
