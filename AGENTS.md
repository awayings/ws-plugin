# AGENTS.md — ws-plugin 工作区

DSH 插件 / 小工具 / homelab 实验工作区。**本文件是索引**：只写「去哪看、按什么顺序做」。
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

## 硬性操作顺序

1. **接需求先分类**：「先看看有什么方案」= 只调研，不装不改不部署；「开始搞」才动手。未明说时按只调研。
2. **进 `k3s-lab/<app>/` 动手前先拉**：`cd /data/home/ws-plugin/k3s-lab && git pull --rebase`（宿主机另有一份克隆）。
3. **部署一律落 `k3s-lab/<app>/`**：`*-deployment.yaml` + `*-service.yaml` + `*-pvc.yaml` + `create.sh` / `destroy.sh` + `README.md`；镜像走 Harbor 中转 SOP。
4. **收尾必须有结论**：跑通只是中间态，`README.md` 里要写清「值不值得用 / 成本 / 坑 / 下一步」。不回写不算完成。
5. **下列事项停下来问用户**：账号 / Cookie / 扫码 / 二次验证、花钱、`sudo` 与宿主机改动、装不装 / 要不要对外暴露。
6. **新增项目目录**：先在根 `.gitignore` 加一行，再 `git init` 它。

## Reference（按需读，别一次全读）

| 文件 | 内容 |
|---|---|
| [docs/workflow.md](docs/workflow.md) | 想法 → 调研 → 落地 → 验证 → 结论 的完整流程、调研渠道、验证标准 |
| [docs/repos.md](docs/repos.md) | 12 个仓库的来源与用途、非仓库目录 |
| [docs/git.md](docs/git.md) | 两层 git 结构、对 CWD 的影响 |
| [docs/status.md](docs/status.md) | 进行中的想法与落点 |
| `k3s-lab/AGENTS.md` | 服务索引、镜像拉取 SOP、环境红线 |
| 各仓库自己的 `AGENTS.md` / `README.md` | 项目级操作细节 |

## 文档规则

任何 `AGENTS.md` 只写**可直接执行的动作与判定条件**（去哪、跑什么、什么算完成）。
解释、示例、历史、长表格一律拆到同目录 `docs/` 下的 reference，`AGENTS.md` 只留一行指针。
