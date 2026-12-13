# 仓库与目录清单

工作区根 `/data/home/ws-plugin` 是「用户 + agent」做 DSH 插件 / 小工具 / homelab 实验的地方。
本文件是 [AGENTS.md](../AGENTS.md) 仓库地图的完整版：来源、用途、能改不能改。

## 自研仓库（可以随便改）

| 目录 | 是什么 | origin |
|---|---|---|
| `dsh-gantt/` | DSH 插件：任务甘特图 + 今日安排（右侧甘特 tab / 工作台） | `awayings/dsh-gantt` |
| `dsh-voice-mode/` | DSH 插件：语音模式（录音 / 转写 / 播报） | `awayings/dsh-voice-mode` |
| `k3s-lab/` | **所有部署的落地仓库**：一个目录一个应用，k3s homelab 的配置备份与 runbook | `awayings/k3s-lab` |

`k3s-lab/` 是落地必经之地，进去先读它的 `AGENTS.md`（服务索引、镜像拉 SOP、环境红线）
和根 `README.md`（架构图）。近期应用：`goofish/`（闲鱼监控）、`llm/`（litellm + omniroute）、
`llm-bench/`（模型评测）、`dsh/`、`harbor/`、`nfsfileserver/`。

## 上游仓库（别人的项目，以「读 + 必要时提 issue/PR」为主）

| 目录 | 是什么 | origin |
|---|---|---|
| `deepseek-harness/` | DSH 本体源码，查实现细节 / 提 issue 用 | `deepseek-ai/deepseek-harness` |
| `dsh-context/` | 插件：上下文管理与压缩 | `bowenliang123/dsh-context` |
| `dsh-worktable/` | 插件：工作台 | `Aisland-SJL/dsh-worktable` |
| `dsh-media-desk/` | 插件：媒体工作台（博主农场等） | `woniuniuniu/dsh-media-desk` |
| `dsh-synapse/` | 插件：会话 / 知识编排 | `liangmianya/dsh-synapse` |
| `dsh-superagent-prototype/` | 官方研究原型（参考，非产品） | `deepseek-ai/dsh-superagent-prototype` |
| `last30days-skill-cn/` | Skill：全网热榜 + 近 30 天跨平台研究 | `Jesseovo/last30days-skill-cn` |
| `ai-agent-handbook/` | 阿里《AI Agent 手册》，阅读材料 | `aliyun/ai-agent-handbook` |
| `goldbach-proofs/` | 数学猜想协作平台（独立项目，4.1G，与插件线无关） | `CGandGameEngineLearner/goldbach-proofs` |
| `orca/` | Orca：用自己的订阅跑一群 bot（Claude Code / Codex / Grok）的编排器，Electron 单仓（`src` 3.1 万文件）；**浅克隆** `--depth 1`，要历史先 `git fetch --unshallow` | `stablyai/orca` |

## 非仓库目录

| 路径 | 内容 |
|---|---|
| `.agents/skills/` | DSH 技能库：`parallel-dev-orchestration`、`last30days-cn` 等 |
| `infra/` | 零散 k8s yaml（`xiaohongshu-mcp/`），够不上一个应用就先放这儿 |
| `p2/` | 一次性脚本（如 `hermes_history.py`） |
| `自媒体工作台/` | 空目录，占位 |
| `docs/` | 本工作区的 reference 文档（被根仓库跟踪） |
| `.tmp/` `.tmp-backup/` `.worktrees/` `.npm-cache/` `.pnpm-store/` `.dsh-sandbox-media/` | 临时与缓存，全部忽略 |

## 仓库可见性（2026-12-10 实测）

- `awayings/k3s-lab` → **PRIVATE**
- `awayings/dsh-gantt`、`awayings/dsh-voice-mode`、`awayings/ws-plugin` → PUBLIC

可见性一律用 `gh repo view <repo> --json isPrivate,visibility` 现查，别凭印象断言。
