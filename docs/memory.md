# 记忆：写什么、写到哪一轨、落在哪个文件

DSH 记忆由 `dsh-memory-evolve` 插件提供，跨会话注入。记忆文件**不在本仓库**，
落盘在 `/data/dsh-home/memories/`（不进 git，改记忆只用 `memory` 工具，别手改文件）。

## 五轨分工

| 轨 | 存什么 | 何时注入 | 文件 |
|---|---|---|---|
| `user` | 用户是谁：偏好、习惯、沟通方式 | 每回合 | `memories/USER.md` |
| `memory` | 全局环境 / 工具 / 惯例（跨项目） | 每回合 | `memories/MEMORY.md` |
| `key` | 当前项目约定、决策、架构、踩坑（可按分支限定） | 每回合（摘要） | `memories/projects/<sha1(cwd)[:12]>/KEY.md` |
| `project` | 本项目逐轮进展日志 | 按需读 | 同项目目录 `MEMORY.md` |
| `daily` | 今天做了什么、临场观察 | 按需读 | `memories/daily/YYYY-MM-DD.md` |

本项目目录：`memories/projects/ab59bdbac583/`（= `sha1("/data/home/ws-plugin")` 前 12 位；
工作目录变了就是另一个目录）。个人空间的同套分层见 `/data/home/personal/AGENTS.md` 的「规矩」。

## 写入门槛（沉淀第 0 级）

- **稳定事实** → `user` / `key`：偏好、约定、决策、踩坑、路径、命令。判据：下次会话不知道它就会走错路。
- **跨项目通用** → `memory`：插件行为、工具用法、环境状态。
- **逐轮进展 / 一次性观察** → `daily` + `project`，每轮收尾各一条，不写完整回复。
- **不写**：聊天过程、试错路径、能从仓库文件直接读到的大段内容——记忆里放「去哪看」的指针，正文进 `docs/` 或 `README.md`。

## 确认与归档

`key` 写入必须过确认：模型 `add` 后进 `/data/dsh-home/memories/SUGGESTIONS.jsonl`，
用户在「记忆」Tab 采纳后才进 `KEY.md`（拒绝即消失）。归档用 `archive`，原文进
`MEMORY-archive.md` / `USER-archive.md` / `KEY-archive.md`，随时可移回。

## 与其它沉淀级的关系

memory 是第 0 级：**一句话结论进记忆，正文进仓库**。命令进脚本、流程进 `docs/`、
交互进插件 / 工作台，见 [workflow.md](workflow.md) 的「沉淀」一节。
