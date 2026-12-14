# 记忆：dsh-memory-evolve 已停用（2026-12-14，方案 A）

对比研判见 [gantt-vs-memory-recall.md](gantt-vs-memory-recall.md)。老板拍板停用：
注入面任务无关（每轮 2.6–6.5 KB）、KEY 确认队列积压 63 条无人处理、与甘特聚焦注入
双轨重复。跨会话 / 跨工作区召回统一走甘特（focus 链路 + `task_events` 轨迹 +
`knowledge_entries`）。

## 知识去向（新写入规则）

| 内容 | 落点 |
|---|---|
| 人格、称呼、说话方式 | 根 `IDENTITY.md` / `SOUL.md` / `USER.md`（常驻文件层） |
| 全局规则、路由 | 根 `AGENTS.md`（常驻，只写可执行动作） |
| dev 域运维事实、踩坑 | 本目录参考文件（[dsh-ops.md](dsh-ops.md)、[network.md](network.md) 等） |
| 各仓项目事实 | 各仓自己的 `docs/` / `README.md` |
| 任务过程结论、跨会话任务上下文 | 甘特轨迹（每轮 summary）与 gantt knowledge（gantt-long-run preset） |

## 历史数据（只读归档，勿再写入）

`/data/dsh-home/memories/` 原样保留：`MEMORY.md` / `USER.md` /
`projects/*/KEY.md` / `daily/`。`SUGGESTIONS.jsonl` 63 条已于 2026-12-14 分诊
完毕——有价值条目迁入本目录与各仓 docs（dsh-ops.md / network.md / k3s-lab
goofish README / dsh-gantt development.md），其余判定为已覆盖、过时或随插件失效，
文件不再处理。USER 轨人格条目经核对已被根 `SOUL.md` / `USER.md` 完整覆盖，未迁移；
KEY 轨五条经核对已被 dsh-gantt docs 覆盖。

## 停用状态

- profile：`/data/dsh-home/profiles/web/package.json` 已于 2026-12-14 移出
  dependencies 与 `dsh.profile.bundles`，pnpm install 已刷新；插件随下一次宿主
  重启（3.3 部署）真正卸载，重启后新会话不再有 memory 工具与「两步收尾」注入段。
- 同插件提供的 `de_notify` / `de_channel_send` / `dtodo` / `skill_manage` 一并
  消失：通知改走 cron（已核对无依赖）、待办并进甘特、技能管理直接改
  `~/.agents/skills` 文件。
