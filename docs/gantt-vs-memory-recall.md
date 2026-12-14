# dsh-gantt 聚焦注入 vs dsh-memory-evolve：召回对比与去留

研判报告（2026-12-14，任务 3.2.1）。方法：直接读两插件源码 + 在
`tasks.db` 副本上跑真实 `renderFocusContext`（dsh-gantt 检出 main）实测注入
文本 + 计量 `/data/dsh-home/memories/` 落盘数据。结论先行，证据在后。

## 结论

1. **两套确实重叠，且键维度冲突。** 重叠点是"每轮向会话注入一段进展上下
   文"；冲突点是记忆键：memory-evolve 的 project/key 轨按 `sha1(cwd)[:12]`
   分桶（workspace 键，老板明确不要），dsh-gantt 按聚焦任务（任务键，老板
   想要的）。每轮收尾双轨记账（memory 写 daily+project vs gantt 写
   task_events）是同一职责记两次账。
2. **只用 dsh-gantt 可以跨会话、跨工作区召回，已实测。** 存储无任何 cwd 维
   度（focus / work_sessions / task_events / knowledge_entries 四表 schema
   均无工作区列）；本会话未聚焦，仅凭 SQLite 轨迹就召回了今早另一会话在
   3.2 上的四条架构结论——聚焦态注入（最近 5 条轨迹 + 链路 + 知识）只是把
   同一数据送到模型眼前。
3. **memory-evolve 当前实际贡献 ≈ 1.4KB 全局内容**（MEMORY.md 888B 一条
   AGENTS.md 规则 + USER.md 501B 一条人格），代价是：每轮任务无关注入
   （work 会话 ≈2.6KB，ws-plugin 会话 ≈6.5KB/≈3K tok）、62 工具里最大的
   memory 工具 schema（≈4.8K tok）、双轨收尾、KEY 确认队列积压 63 条无人
   处理。全局内容该住 L1 文件层（AGENTS.md / IDENTITY / SOUL / USER），不
   该由记忆插件每轮重播。
4. **memory-evolve 唯一值得搬进 gantt 的优点是确认门。** gantt 的
   knowledge_entries 目前无门（dispatcher 自动写）且只有 gantt-long-run
   preset 有写入面；补一个 suggest→confirm 门 + 普通工作会话写入面即可完
   成合并。gantt 侧另有两个待治噪声口：聚焦任务 description 无预算
   （3.1.3.1 实测单轮注入 17.5KB/≈7.5K tok）、知识注入切片（71f77f4）仍在
   检出未部署（3.3 承接）。

## 机制梳理

| 维度 | dsh-memory-evolve | dsh-gantt |
|---|---|---|
| 注入 seam | `memory:snapshot` order 500 + 收尾两步段 order 520，每轮、有会话即注入 | `gantt:focus` order 530（聚焦才有）+ `gantt:protocol` order 700 静态常驻 |
| 注入内容 | 会话 ID 段 + 全局 MEMORY.md + USER.md + 本 cwd 的 KEY.md（分支过滤）+ 固定提示 | 聚焦链路（含祖先 doneWhen）+ 任务详情 + 相关任务知识（有预算）+ 最近 5 条轨迹 |
| 记忆键 | `projects/<sha1(cwd)[:12]>` + git 分支（store.js） | 任务 id：focus / work_sessions / task_events / knowledge_entries，无 cwd 列 |
| 跨会话 | KEY 自动注入；project/daily 要模型主动读 | 聚焦即注入；`gantt_context`（8 条）与轨迹视图可深挖全量 |
| 跨工作区 | ✗ 四桶互不可见（work=72d2c0747ffa、personal=5ecdded47249、ws=8febe792748e、ws-plugin=ab59bdbac583）；仅全局/user/daily 跨区 | ✓ 任何工作区聚焦同一任务得到同一份上下文；外部 worker 经 MCP `get_task_context` 跨机同源 |
| 任务相关性 | ✗ workspace 桶内全量注入，与当前任务无关 | ✓ 全部围绕聚焦任务 + 祖先链 + 标签，宽到窄 |
| 确认门 | KEY 写入必须人工采纳（SUGGESTIONS.jsonl，当前 **63 条积压**，全部 hits:1） | 无；轨迹自动记账（可见、可改但未确认）；knowledge 由 dispatcher 自动写 |
| 上下文预算 | KEY 无硬预算（桶内全量） | 知识块硬预算（≤5 条 / 每条 240 cp / 整块 1200 B）；description **无预算**（待治） |
| 驱逐 | cwd 变则 KEY 换片；全局永远在场 | 聚焦变即整片替换（DSH 快照仅在文本变化时重新物化）；比 AGENTS.md 链（一碰永久驻留）干净 |
| 每轮写入职责 | daily + project 各一条 + KEY 建议（= 双轨记账的另一半） | track / update / decompose / create 四选一 |

## 结果验证（实测数字）

- **跨会话（gantt）**：tasks.db 共 359 条 task_events、190 任务；3.1.3.1 任
  务甘特图插件跨 **15 个会话 36 条事件**；聚焦态真实渲染：3.2 注入 2229B
  （含今早 session-11cfd2cc 的 L2 结论四条，会话+轮次+时间可回查）。
- **跨工作区（gantt）**：四表无 cwd 列（schema 实证）；`renderFocusContext
  (store, sessionId)` 只认 focus 行。
- **跨会话（memory）**：work 桶无 KEY.md → 新会话自动召回为零；ws-plugin
  桶 KEY.md 3857B/5 条自动注入，但 5 条全是 dsh-gantt 运维事实——做语音/
  k3s 任务时照样全量进来，即老板说的"杂项"。
- **每轮注入成本**：memory ≈2.6KB（work）/ ≈6.5KB≈3K tok（ws-plugin），
  与任务无关；gantt:protocol 1472B 常驻 + gantt:focus 460 tok（新任务
  3.2.1）～980 tok（3.2）～7515 tok（3.1.3.1，description 臃肿所致，治
  理后归位）。
- **写入堆积**：ws-plugin project 轨 224KB（每轮收尾职责堆积、按需读轨道
  事实上没人读）；SUGGESTIONS 63 条待确认积压——"确认门"在实践中变成了
  漏斗瓶颈。

## 去留建议（等老板拍板）

- **方案 A（推荐终态）**：停用 dsh-memory-evolve。全局两条上移文件层：
  AGENTS.md 文档规则定稿进三域根 `AGENTS.md`；人格条目与既有
  `IDENTITY/SOUL/USER.md` 对齐合并。KEY.md 5 条按"正文进仓库"搬
  `dsh-gantt/docs/`（多为运维 SOP，本就该在 docs）。SUGGESTIONS 63 条捞
  有价值的环境事实进各域 docs（不少已有：network.md 等），其余废弃。
  **前置确认**：停插件同时失去 de_notify / de_channel_send / dtodo /
  skill_manage 四个工具面（都是 memory-evolve 提供的）——dtodo 已被
  lazy-tools 收纳、advisor/coi/session-orch 目录基本空置，请老板确认这四
  个是否在用。
- **方案 B（保守起步）**：保留插件，只关记忆面：`injectMemory` 关注入 +
  perTurnDailyWrites / perTurnProjectWrites / perTurnKeyWrites 关双轨记
  账（配置开关现成）。工具面不动，双轨与注入立即消失，之后再择机走 A。
- **gantt 侧补齐（合并收尾）**：① 部署 71f77f4（3.3 在办）；②
  knowledge_entries 加 suggest→confirm 门 + 普通工作会话写入面（搬
  memory 的确认优点）；③ 聚焦任务 description 预算治理（超长自动落 docs
  留指针，与全局 AGENTS.md 规则同构）。

迁移对照（memory 五轨 → 目标形态）：

| 轨 | 去处 |
|---|---|
| user / memory（全局两条） | L1 文件层：IDENTITY / SOUL / USER / 根 AGENTS.md |
| key（ws-plugin 5 条） | dsh-gantt/docs/（正文）+ AGENTS.md 一行指针 |
| project / daily | 停写；224KB 旧账归档不迁移 |
| SUGGESTIONS（63 条） | 人工捞一遍：有价值 → docs，其余废弃 |

## 拍板与执行（2026-12-14）

老板拍板**方案 A**（完全停用 dsh-memory-evolve），当日执行：

- **profile**：`/data/dsh-home/profiles/web/package.json` 移出 dependencies 与
  `dsh.profile.bundles`，`pnpm install` 已刷新 node_modules；插件随下一次宿主重启
  （3.3 部署）真正卸载。cron 已核对无 memory 工具依赖。
- **全局内容迁移**：MEMORY.md 的 AGENTS.md 文档规则定稿进根 AGENTS.md「文档怎么写」；
  USER 轨人格经核对已被根 SOUL/USER 完整覆盖，未迁移；KEY 五条经核对已被
  dsh-gantt docs 覆盖，唯一缺文的 tools.register 接收者教训补进 development.md
  Troubleshooting（commit 7447d93）。
- **63 条 SUGGESTIONS 分诊**：活事实迁入 docs/dsh-ops.md（插件装卸/preset/技能目录/
  客户端 API/voice-mode/lazy-tools/claude 无头/小红书）、docs/network.md（HF 镜像、
  ghcr 镜像）、k3s-lab goofish README（查价速取）；其余判定已覆盖（gantt schema/
  部署、lazy-tools fork README、根 TOOLS/AGENTS、本报告）或过时（siyuan 已挪 preset、
  1.8.10 编号坑、memory 插件自述）。历史文件原样归档，不删。
