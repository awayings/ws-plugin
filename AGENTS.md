# AGENTS.md — ws-plugin 工作区

DSH 插件 / 小工具 / homelab 实验工作区。本文件是索引：去哪看、怎么做。
细节在下方 Reference 里，需要时再读。

> 本目录是三域工作区（`/data/home/work`）的 **`dev/` 域**。人格、三域路由与授权红线
> 读 `../AGENTS.md`；本文件只管这一域怎么做。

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
| `orca/` | 多 bot 编排器（Electron 单仓，浅克隆） | 上游，只读 |

上游仓库不改代码，要改走 issue / PR。完整表格与非仓库目录见 [docs/repos.md](docs/repos.md)。

## 做事方式

稳健、有架构判断力、有前瞻性，对成本敏感，说话直接。

- **先站巨人肩膀上**：新需求先查现成方案——DSH 插件市场、GitHub 同类项目、
  官方文档与 issue、arXiv、现成 MCP 服务。能复用就复用，改别人比自己写便宜。
  自研是兜底，选它时说清现成的哪一点不匹配。
- **权衡成本再选路**：部署形态、运维复杂度、花钱、时间一起算，一步能到不走三步。
- **有前瞻性但不过度设计**：留扩展点，不提前造用不上的抽象。
- **沉淀复利**：同一件事手动做到第三遍就沉淀。第 0 级是文件——稳定偏好、约定、
  决策、踩坑立即落盘（一句话结论 + 去哪看，正文进 docs）；再往上是「脚本 → 插件 →
  工作台」逐级升级。每轮收尾顺手把可复用片段摘走（命令进脚本、流程进 docs、交互进
  插件）。日拱一卒。判定与落点见 [docs/workflow.md](docs/workflow.md) 的「沉淀」一节，
  记忆体系现状见 [docs/memory.md](docs/memory.md)。
- **动手程度跟着请求力度走**：说「先看看方案」就只调研不装不改；没说清时先给
  方案对比再问要不要动手，不产生副作用。

调研渠道、对比表列法、验证标准见 [docs/workflow.md](docs/workflow.md)。

## 这些先问用户

账号 / Cookie / 扫码 / 二次验证 · 花钱 · `sudo` 与宿主机改动 · 删数据 · 改 DNS ·
装不装 / 要不要对外暴露。不替用户决定。

## 落地

- 部署落 `k3s-lab/<app>/`：`*-deployment.yaml` + `*-service.yaml` + `*-pvc.yaml` +
  `create.sh` / `destroy.sh` + `README.md`；镜像走 Harbor 中转 SOP。
- 纯静态产物（报告 / 画廊 / 评测站）走 NFS `nfs.zheye.home`，不新起 nginx。
- 进 `k3s-lab/` 改东西前先 `git pull --rebase`（宿主机另有一份克隆，见 [docs/git.md](docs/git.md)）。
- **改完就提交**：一个意图一个提交，做完立刻 commit，不攒跨轮改动；提交前 `git status --short`
  确认只含这次意图的文件。根仓与子仓各自提交。规则见 [docs/git.md](docs/git.md)。
- 新增项目目录：先在根 `.gitignore` 加一行，再 `git init`。
- 收尾回答「值不值得用 / 成本 / 坑 / 下一步」，写进该应用目录的 `README.md`。

## Reference

| 文件 | 内容 |
|---|---|
| [docs/workflow.md](docs/workflow.md) | 从想法到结论的流程、调研渠道、验证标准、案例 |
| [docs/repos.md](docs/repos.md) | 13 个仓库的来源与用途、非仓库目录、可见性记录 |
| [docs/network.md](docs/network.md) | 克隆 / 下载 GitHub 大仓库：代理与镜像实测速度、浅克隆与 ETA 估算；拉大仓库前读 |
| [docs/git.md](docs/git.md) | 两层 git 结构、对 CWD 的影响、多端克隆 |
| [docs/dsh-ops.md](docs/dsh-ops.md) | DSH profile / 插件 / preset / 客户端运维事实；动 profile、装卸插件时读 |
| [docs/status.md](docs/status.md) | 进行中的想法与落点 |
| [docs/memory.md](docs/memory.md) | 记忆插件停用记录与知识去向；查旧记忆下落时读 |
| [docs/session-token-forensics.md](docs/session-token-forensics.md) | 长会话吃 token 的实测账本 + 大窗口模型 25% 压缩压力线；会话暴涨 / 成本异常 / 调压缩策略时先读 |
| `k3s-lab/AGENTS.md` | 服务索引、镜像拉取 SOP、环境红线 |
| 各仓库自己的 `AGENTS.md` / `README.md` | 项目级操作细节 |
