# 进行中的想法

状态表。完成并写出结论后从本表移除，结论留在对应目录的 `README.md` 里。

| 想法 | 状态 | 落点 |
|---|---|---|
| 闲鱼关注物品监控（等显卡降价） | 后端 `ai-goofish-monitor` 已部署并验证（pod 1/1、`/health` 200、NodePort 30848、模型 `go-free` 连通）；DSH 侧插件 `dsh-free-xianyu` **未安装**；Cookie 与淘宝/支付宝账号打通的风险**待用户决定** | `k3s-lab/goofish/` |
| 显卡目标 | < ¥7,000，24G 显存，等价格到位（"支持 strata 优化" 含义待确认） | — |
| LLM 评测（SWE-bench + three.js） | 已发布静态站 `nfs.zheye.chat/bench/` | `k3s-lab/llm-bench/` |
| 论文检索通道 | 未验证，仅记录（见 [workflow.md](workflow.md) Phase 1） | — |
| memory-evolve 去留（vs dsh-gantt 聚焦注入） | **已拍板执行（2026-12-14，方案 A）**：插件移出 profile（pnpm install 已刷，卸载随 3.3 部署重启生效）；全局记忆迁入文件层，63 条积压分诊完毕；de_notify / de_channel_send / dtodo / skill_manage 四工具面随插件消失，cron 已核对无依赖 | [gantt-vs-memory-recall.md](gantt-vs-memory-recall.md) |

## 下一步（等用户决定）

1. 装不装 `dsh-free-xianyu` 插件 —— 装了才有个面板能看，但插件硬编码
   `http://127.0.0.1:${serverPort}`，要 `serverPort: 8000`。
2. 用哪个闲鱼账号 —— 建议小号，cookie 与淘宝/支付宝打通。
3. 面板加固（可选）：`goofish-secrets` 里设真 `WEB_PASSWORD`，或把监听改回
   `127.0.0.1`（`uvicorn.run` 硬编码 `0.0.0.0`，需覆盖启动命令）。
