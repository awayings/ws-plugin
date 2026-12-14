# DSH 长会话 token 尸检（session a707ef9e）与大窗口模型 25% 压缩压力线

研判报告（2026-12-15，老六）。案例会话：`session-a707ef9e-7565-474b-b456-504ba25f2ee6`
（开场是 dsh-gantt 归因调研 39 步，主体是一个 375 步的自主实施轮次：编码 + vitest）。
什么时候读：会话 token 暴涨、成本异常、调压缩策略、查「自动压缩为什么没触发」时。
数字全部来自 session JSONL 实测，不用重新尸检。

## 一句话结论

一个 2.4 小时的自主编码轮次吃掉 **1.14 亿输入 token**（折公开价 ≈ ¥50+ 量级）。
根因不是泄漏，是三个数相乘：**1M 窗口 × 自动压缩线 80 万（thresholdRatio 0.8）×
编码任务的工具流量（终态 63% 是 tool 参数 + 结果）**。工具结果 96% 再没人引用
（「无用 tool 没被 pop」属实），但修剪器只随压缩触发，而压缩线在 1M 窗口上
数学不可达——整个会话一次都没弹。应对（老板 2026-12-15 拍板）：
**大窗口模型自动压缩压力线 = 窗口的 25%**。

## 账本（session.v4.jsonl 实测）

| 指标 | 数值 |
|---|---|
| 模型调用 | 414 步（turn 1 调研 39 步 + turn 2 实施 375 步），平均 20.8 s/步，总时长 143 min |
| 输入 | **114.2M token** = 789,796 miss + 113,447,872 cacheRead（**99.3% 命中**，append-only 保住了 KV 前缀） |
| 输出 | 333,554 token（reasoning 28.1 万字符 + 正文 27.7 万字符） |
| 终态 prompt | **420,844 token**（1M 窗口的 42%） |
| turn 2 轨迹 | 18.8k → 420.8k，净增 ≈1,070 token/步，**零自动压缩、零修剪** |
| 唯一一次压缩 | 老板手动 `/compact`（阴影 82,308 tok → 10KB 检查点）；压缩自身成本 ≈10.2 万 miss + 2,685 输出 |
| 成本 | 按公开 API 缓存价折算 ≈ ¥50+（老板口径；走自有 litellm 路由计价另算） |

## 终态 420k 的构成（校准 k=3.32 chars/token，与观测误差 0.2%）

| 构成 | est. token | 占比 |
|---|---|---|
| 工具调用参数 | 136,251 | 32.4% |
| 工具结果 | 128,802 | 30.6% |
| assistant 正文 | 77,504 | 18.4% |
| reasoning | 56,900 | 13.5% |
| 工具 schema（每步重发） | 9,129 | 2.2% |
| 系统 + 检查点 + 提醒 + 用户 | ≈11,400 | 2.7% |

工具流量 63% 的形状：edit×146（补丁 old/new 双写 ≈210KB）、write×26（≈152KB）、
read×33（≈297KB）、bash×245（≈201KB）。编码任务的固有形状：每打一个补丁，
全文进上下文两次。

## 为什么一次都没触发（根因数学）

- W：go-pro 在 profile 的 llm-pi-ai 配置里没有 `contextWindow` →
  dsh-llm-pi-ai 兜底 `defaultContextWindow: 1e6`（lib/index.js:702 与 :1165）。
- 自动压缩线 `thresholdTokens = floor(min(W × thresholdRatio, messageBudget − headroom))`
  = **min(80 万, ≈93 万) = 80 万**；本会话峰值 42 万，只有触发线的 53%——
  再跑一倍时长也不会自压。
- 修剪器（tool-result-pruner，thresholdChars 8192）只随压缩触发跑 → 同样从未跑。
- 日志佐证：全 session 无任何 compaction / prune 事件。

## 死重证据（「无用 tool 没被 pop」的尸检）

- 391 个 turn-2 工具结果做后向字面引用检测：**仅 17 个（4%）后来被引用**。
- >3KB 的 24 个大结果（合计 247KB）只有 1 个被复用 → **244KB 死重**
  （占结果字节 63%）；最大几个（54 / 39 / 25 / 11KB…）全是零复用，陪跑到最后一步。
- 探针脚本以相近形态重跑约 22 次，中间态输出全部滞留历史。
- 口径说明：字面引用率是复用的下界，真实死重只会更高。

## 栈 vs 队列（裁决记录）

- 段级生命周期判断（老板：「处理完的就近事情不再需要」）——数据支持：
  96% 结果零回看。
- 但提议的弹栈信号（「无工具 assistant 消息」）在本会话 **一次都没出现**：
  375 步自主轮次中途没有任何无工具回复，该 hook 挂上等于没挂。
- 正确形态：弹的单元 = 里程碑（测试全绿 / 文件落定）或压力线；
  弹法 = 最老优先 + 攒批（每次压缩要全价重读被压区间，碎弹不经济）；
  形式 = 降级成引用而非删除（surfaceOp replace + sourceEventSeqs + spill 可回捞）。
  DSH 原语都在，缺的是触发策略。

## 决定：大窗口模型 25% 压力线（老板 2026-12-15 拍板）

- **给 ~1M 窗口量级的模型配 `thresholdRatio: 0.25`**：prompt 超过窗口 25% 即自动压缩。
  案例模型 go-pro（当前默认 route）。
- 必须用 per-model `modelPolicies`，不要动行级默认：go-claude（20 万窗口）若按 0.25
  会在 5 万就压，过于频繁。
- 数学：go-pro threshold = floor(min(0.25×1M, ≈93.4 万)) = **25 万**；
  默认 retainRatio 0.16 → 每次压后保留 ≈15.8 万 token 原文，一轮回撤 ≈9 万。
  嫌回撤小可给同条目加 `retainTokens: 60000`（回撤 ≈19 万/轮，
  代价是近期原文细节更早进摘要）。
- 载入校验（配错直接抛错拒绝启动）：retainRatio < thresholdRatio；
  retainTokens < thresholdTokens。

### 配置片段（加到 preset 表内 compaction-basic 行）

```yaml
# preset-standard 表内 compaction 组里的这一行，加 config：
- id: compaction-basic
  name: '@deepseek-ai/dsh-compaction-basic'
  config:
    modelPolicies:
      - provider: litellm
        model: go-pro            # 案例 route；同窗口级其它 route 要纳入就照抄条目
        thresholdRatio: 0.25
        # retainTokens: 60000     # 可选：想要更大回撤就开
```

（若想整行默认 25% 而不是逐模型：把 `thresholdRatio: 0.25` 放 config 顶层——
但会把 go-claude 等小窗口也压到 5 万线，不建议。）

### 本部署的落点（已验证的机制事实）

- 标准会话吃的 compaction 实例住在 **preset 行内**：bundle 层
  `@deepseek-ai/dsh-web-app/presets/standard.patch.yml` 的 `preset-standard` 行
  → `plugins` → `compaction` 组（isolate: compaction）→ `compaction-basic`
  （**当前零 config**）。
- host 级行被 dsh-web-app 主 patch 全部 `disabled: true`；
  **顶层 `- id: compaction-basic` 的用户 patch 改不到标准会话**，且 loader 的
  id 寻址只递归 `group: true` 行（dsh-app-boot `applyPatches/buildMap`），
  preset 行内嵌套行不可直接按 id 定位。
- 两条实际落法（artifact 相同）：
  1. **Web 编辑器**：standard.patch.yml 头注原文「Edits saved from the Web editor
     override this row's `config.plugins` by id from the profile patch」——GUI 里改。
  2. **手写 profile patch**：cordis.patch.yml 追加
     `- id: preset-standard, name: '@deepseek-ai/dsh-agent-preset', config: {整表复述 + compaction-basic 带 config}`。
     config 整体替换不深合并，**DSH 升级后要对照新版 standard.patch.yml 重抄**
     （preset-log 已吃过同款苦，注释在案）。
- 生效：改 profile patch 后对相应条目 disable→enable 热生效，无需重启宿主
  （判活法见 [dsh-ops.md](dsh-ops.md)）。

## 验证指标（按「以数据为准则」）

上线后拿一个新长会话收数，判定 25% 生效：

- session JSONL 出现 `compaction/summary`（自动压缩事件），且触发时 prompt 在
  25 万 tok 量级；
- 全程 prompt 峰值 ≤ 25 万 + 检查点内容；对照案例：终态 42 万、输入 1.14 亿，
  每步重发基数从最高 42 万封顶到 25 万（≥40% 削减），输入总量预期显著下降
  （含压缩自身全价重读成本，实测定论）；
- 复算方法见下节。

## 复现方法（分析脚本是一次性的，方法即资产）

- 日志：`/data/dsh-home/sessions/--data-home-work--/session-a707ef9e-7565-474b-b456-504ba25f2ee6/session.v4.jsonl.zstd`
  （zstd 压缩 JSONL，追加式事件账本）。
- 解压：Node 24 `zlib.zstdDecompressSync`（本环境没有 zstd CLI / python zstandard）。
- 事件 schema 坑位：`assistant/message` 的 `usage = {inputTokens(=miss), outputTokens, cacheReadTokens}`，
  真实输入 = miss + cacheRead；工具名在 `e.data.message.source.callId`
  （**不在** `e.data.toolCallId`）；`system/message` 内容在 `data.message.content`；
  `tool/call` 参数与 assistant 消息里的 `tool_use` 是同一内容，计账要剔除一份。
- 校准：全文 chars ÷ 3.32 ≈ token，用终态 prompt 拟合（误差 0.2%）。
- 复用检测：结果做去空白切片，在后继 assistant 正文 / toolArgs 里查字面回显。
