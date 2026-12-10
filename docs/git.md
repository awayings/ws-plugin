# Git 结构：两层，互不干扰

## 两层仓库

- **根仓库** `/data/home/ws-plugin`：只跟踪规则文档 —— `AGENTS.md`、`.gitignore`、`docs/`。
  所有项目目录（12 个独立仓库 + 临时目录）都在 `.gitignore` 里。
  origin：`awayings/ws-plugin`（PUBLIC）。
- **子仓库**：每个项目目录自己的 `.git`，正常 `git pull/push`，与根仓库无关。

## 对 CWD 有影响吗

没有。git 在哪个目录里跑就用离它最近的那个 `.git`，所以：

- 在 `k3s-lab/` 里执行 git 命令 → 操作的是 `k3s-lab`，不碰根仓库。
- 在根目录 `git add -A` → 不会吞掉子仓库（它们被忽略）。
- DSH 会话的工作目录仍是 `/data/home/ws-plugin`，文件路径一切照旧。

## 新增项目目录

1. 先在根 `.gitignore` 加一行（例如 `/newthing/`）。
2. 再 `git init` 那个目录（或 clone 上游）。

否则根仓库 `git status` 会看到一坨未跟踪文件。`.gitignore` 末尾是兜底 `/*` +
白名单（`!.gitignore`、`!AGENTS.md`、`!docs/`），所以新目录默认已被忽略，
显式加一行只是为了可读性和以后白名单化。

## 多端克隆：动手前先拉

`k3s-lab` 有两份克隆：宿主机 `pve-ub` 的 `k8s-lab`，和本 pod 里 `ws-plugin/k3s-lab`。
进任意应用目录前先：

```bash
cd /data/home/ws-plugin/k3s-lab && git pull --rebase
```

工作区会脏就先 commit 或 stash。改完 commit + push；推不动先 rebase，不要 force。
详细流程见 `k3s-lab/AGENTS.md`「进出仓库的操作顺序」。
