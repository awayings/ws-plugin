# AGENTS.md — ws-plugin 工作区

这个目录是「用户 + agent」一起做 **DSH 插件 / 小工具 / homelab 实验** 的工作区。
本文件只讲两件事：**目录结构**（有哪些仓库、各自干什么）和 **工作方式**（一个想法
怎么从"我想试试"走到"得出结果和结论"）。具体项目的操作细节写在各仓库自己的
`AGENTS.md` / `README.md`，不往这里堆。

> 工作区根目录 `/data/home/ws-plugin` 本身是一个 git 仓库，但**只跟踪规则文档**
> （`AGENTS.md`、`.gitignore`），所有项目目录都是各自的独立仓库并已在 `.gitignore`
> 里忽略。机制和影响见 §4。

## 1. 目录结构

### 1.1 自研仓库（用户自己的项目，可以随便改）

| 目录 | 是什么 | origin |
|---|---|---|
| `dsh-gantt/` | DSH 插件：任务甘特图 + 今日安排（右侧甘特 tab / 工作台） | `awayings/dsh-gantt` |
| `dsh-voice-mode/` | DSH 插件：语音模式（录音/转写/播报） | `awayings/dsh-voice-mode` |
| `k3s-lab/` | **所有部署的落地仓库**：一个目录一个应用，k3s homelab 的配置备份与 runbook | `awayings/k3s-lab` |

`k3s-lab/` 是落地的必经之地，进去先读它的 `AGENTS.md`（服务索引、镜像拉 SOP、
环境红线）和根 `README.md`（架构图）。近期的应用：`goofish/`（闲鱼监控）、
`llm/`（litellm + omniroute）、`llm-bench/`（模型评测）、`dsh/`、`harbor/`、`nfsfileserver/`。

### 1.2 上游仓库（别人的项目，改动要谨慎，以「读 + 必要时提 issue/PR」为主）

| 目录 | 是什么 | origin |
|---|---|---|
| `deepseek-harness/` | DSH 本体源码，查实现细节 / 提 issue 用 | `deepseek-ai/deepseek-harness` |
| `dsh-context/` | 插件：上下文管理与压缩 | `bowenliang123/dsh-context` |
| `dsh-worktable/` | 插件：工作台 | `Aisland-SJL/dsh-worktable` |
| `dsh-media-desk/` | 插件：媒体工作台（博主农场等） | `woniuniuniu/dsh-media-desk` |
| `dsh-synapse/` | 插件：会话/知识编排 | `liangmianya/dsh-synapse` |
| `dsh-superagent-prototype/` | 官方研究原型（参考，非产品） | `deepseek-ai/dsh-superagent-prototype` |
| `last30days-skill-cn/` | Skill：全网热榜 + 近 30 天跨平台研究 | `Jesseovo/last30days-skill-cn` |
| `ai-agent-handbook/` | 阿里《AI Agent 手册》，阅读材料 | `aliyun/ai-agent-handbook` |
| `goldbach-proofs/` | 数学猜想协作平台（独立项目，4.1G，与插件线无关） | `CGandGameEngineLearner/goldbach-proofs` |

### 1.3 非仓库目录

| 路径 | 内容 |
|---|---|
| `.agents/skills/` | DSH 技能库：`parallel-dev-orchestration`、`last30days-cn` |
| `infra/` | 零散 k8s yaml（`xiaohongshu-mcp/`），够不上一个应用就先放这儿 |
| `p2/` | 一次性脚本（如 `hermes_history.py`） |
| `自媒体工作台/` | 空目录，占位 |
| `.tmp/` `.tmp-backup/` `.worktrees/` `.npm-cache/` `.pnpm-store/` `.dsh-sandbox-media/` | 临时与缓存，全部忽略 |

## 2. 工作方式：想法 → 调研 → 落地 → 验证 → 结论

用户抛出一个想法（"我想试试 X"）是起点，**结论**才是终点。跑起来不算完成，
"值不值得用、花了多少、坑在哪、下一步选什么"写下来才算。

**Phase 0 · 接需求，先分清两种请求**

- 「先看看有什么方案」→ 只调研、只对比，**不装、不改、不部署**（用户说"先别装，
  我看完再说"就是这个意思）。
- 「开始搞」→ 才进入 Phase 1 之后的落地。

默认按第一种处理，除非用户明确说要动手。

**Phase 1 · 调研（先找现成的，别急着写代码）**

1. **DSH 生态**：插件市场/官方目录里有没有现成插件（本工作区已有 `dsh-gantt`、
   `dsh-voice-mode` 等先例；查 DSH 自身能力用 `dsh-doc` 技能）。
2. **GitHub**：搜同类开源实现，看 star / 最近提交 / License / 是否还在维护。
3. **官方文档和 issue**：README、docs、issue 里往往已经写着"这个方案不行"。
4. **论文**：arXiv 检索页找接近的思路（这条路目前**还没走通**，留作后续选项，
   真走了再补具体入口和关键词模板）。
5. **MCP / 外部服务**：像 `xiaohongshu-mcp` 那样，先看有没有别人做好的服务端。

产出一张**候选方案对比表**（能力、部署形态、依赖、成本、风险、维护状态），
交给用户选。选哪条、要不要装，是用户的决定。

**Phase 2 · 落地（本地 k3s，和 Docker 镜像部署同构）**

- 有新代码/脚本 → 在**工作区根新建一个想法目录**（如 `goofish/` 之于 `k3s-lab`），
  目录里放 `README.md`（问题、调研、方案、结果、结论）+ 实现。
- 部署形态 → 一律落 `k3s-lab/<app>/`：`*-deployment.yaml`、`*-service.yaml`、
  `*-pvc.yaml` + `create.sh` / `destroy.sh` + `README.md`。镜像部署是首选形态，
  与 docker 写法一致；其他资源形态（ConfigMap/PVC/CronJob）同理。
- 镜像 → 按 `k3s-lab/AGENTS.md` 的「镜像拉取加速 SOP」走，优先 Harbor 中转。
- 纯静态产物（报告/画廊/评测站）→ 走 NFS `nfs.zheye.home`，不新起 nginx。
- **动手前先 `git pull`**（见 §3）。

**Phase 3 · 用户介入点（必须停下来问，不要替用户决定）**

- 账号 / Cookie / 扫码登录 / 二次验证 —— 强账号绑定的服务（闲鱼、淘宝等）尤其要
  停下来讨论风险，别默认"粘个 cookie 就行"。
- 花钱：API 计费、买机器、订阅。
- `sudo` / 宿主机改动 / 删数据 / 改 DNS。
- 装不装、上不上线、要不要对外暴露端口。

**Phase 4 · 验证 + 结论（真正的交付物）**

- 跑通证据：Pod `Ready`、`/health` 200、关键接口实测输出、日志无报错。
- 结论回写到该想法目录的 `README.md`：**值不值得用 / 成本 / 坑 / 后续选项**。
- 踩到的 k3s 通用坑回流 `k3s-lab/`：速查进 `AGENTS.md`，细节进 `docs/`。

## 3. k3s 操作前置（强制）

进任意应用目录动手前，先拉一次远端：

```bash
cd /data/home/ws-plugin/k3s-lab && git pull --rebase
```

原因：宿主机 `pve-ub` 上还有一份 `k3s-lab` 克隆（`k8s-lab`），dsh pod 里这一份是
另一份克隆，两边都会改。先拉再改、改完 commit + push，能把冲突压到最小。
详细流程见 `k3s-lab/AGENTS.md`「进出仓库的操作顺序」。

## 4. Git 结构：两层，互不干扰

- **根仓库** `/data/home/ws-plugin`：只跟踪 `AGENTS.md`、`.gitignore`（以后可能的
  `docs/`）。所有项目目录（12 个独立仓库 + 临时目录）都在 `.gitignore` 里。
- **子仓库**：每个项目目录自己的 `.git`，正常 `git pull/push`。
- **对 CWD 有影响吗**：没有。git 在哪个目录里跑就用离它最近的那个 `.git`，所以
  在 `k3s-lab/` 里执行 git 命令操作的是 k3s-lab，不会碰根仓库；反过来在根目录
  `git add -A` 也不会吞掉子仓库（它们被忽略）。DSH 会话的工作目录仍是
  `/data/home/ws-plugin`，文件路径一切照旧。
- **唯一要注意的**：新增项目目录时，先在根 `.gitignore` 加一行，再 `git init` 它；
  否则根仓库 `git status` 会看到一坨未跟踪文件。

## 5. 当前进行中的想法

| 想法 | 状态 | 落点 |
|---|---|---|
| 闲鱼关注物品监控（等显卡降价） | 后端 `ai-goofish-monitor` 已部署并验证；DSH 侧插件 `dsh-free-xianyu` **未安装**；Cookie 与淘宝/支付宝账号打通的风险待用户决定 | `k3s-lab/goofish/` |
| 显卡目标 | < ¥7,000，24G 显存档，等价格到位 | — |
| LLM 评测（SWE-bench + three.js） | 已发布静态站 `nfs.zheye.chat/bench/` | `k3s-lab/llm-bench/` |
| 论文检索通道 | 未验证，仅记录（见 §2 Phase 1） | — |
