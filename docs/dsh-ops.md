# DSH 运维事实（profile / 插件 / preset / 客户端）

什么时候读：动 profile、装卸或排查插件、写 preset 或客户端插件、核心工具消失时。
大仓网络与镜像拉取见 [network.md](network.md)；记忆体系现状见 [memory.md](memory.md)。

## 插件装卸与生效

- 装第三方 bundle：`pnpm pack` 产 tarball 放 `/data/dsh-home/plugins/<名>/releases/`，
  `plugin_manager install_bundle target=file:<绝对路径>`，返回 `application: applied`
  才生效。
- `dsh plugin add <pkg>` 装完立即按插件默认 config 激活（可能占端口、建 venv、起
  子进程），没有「只装不启用」窗口。想先改配置：装完立刻 `plugin_manager set_plugin
  enabled=false` → 在 `cordis.patch.yml` 写同 id 的 `{id, name, config}` 覆盖 → 再
  `enabled=true`。
- profile 的 `dsh.profile.bundles` 只随 remove-then-add 自动维护；手改
  `profiles/web/package.json` 后要跑 `pnpm install` 刷 lockfile 与 node_modules，且
  重启宿主才生效（内存里的插件表不会自己变）。
- 热重载判活：改 `cordis.patch.yml` 后对相应条目 disable→enable 即热生效，无需重启。
  判活别猜：探测插件自己的 HTTP 路由——已注册未鉴权返 403/401，未注册 404，拿乱路径
  做对照；`plugin_manager` 只认 `fiberPhase: active`。
- `link:` 本地仓装插件：pnpm 不装被链接包的依赖，插件目录必须自带 `node_modules`，
  否则重启后 fiberPhase=null、UI 静默消失（2026-12-10 voice-mode 缺 sherpa-onnx 踩过）。
- 宿主 `tools.register` 必须保持服务接收者（`const register = tools.register.bind(tools)`）：
  解绑后在真实 ToolsService 上读 `this.layers` 直接 TypeError，单测的假对象发现不了，
  表现为 live 会话工具静默缺失。排查解压 session JSONL 看 `request/header.tools`
  （英文版在 dsh-gantt docs/development.md 的 Troubleshooting）。

## preset 与 MCP

- preset 之间无继承：新建 = 整份复制目标 preset 的 plugins 列表再增删
  （「日志模式」= standard 副本 + mcp-client）。
- standard preset 的声明在 bundle 层 `dsh-web-app/presets/standard.patch.yml`
  （行 id `preset-standard`）；host 级 compaction / delegation 等行被 Web 主 patch
  `disabled: true`，实际实例全住 preset 行内，且 preset 行内嵌套行不可直接按 id
  patch（loader 只递归 group 行）。改法与 compaction 25% 压力线见
  [session-token-forensics.md](session-token-forensics.md)。
- preset 内裸 `mcp-client` 行必须 `expandTemplates: true`（否则 `${credential:}`
  不解析）且 `inject: [credentials]`（否则启动期同步判空抛错，整个 preset 在 roster
  显示「加载失败」；排查 POST `/api/agentPresets/list` 读 `presets[].broken`）。
- 思源 MCP 已从 Host 级 mcp-manager 挪进「日志模式」preset：31 工具 / 2.1 万 token
  的常驻税只由日志会话背，其它会话零成本。

## 技能目录

- 实测扫描范围（0.2.2-rc.5）：项目 `.dsh/skills`、`.agents/skills`、customSkillDirs、
  `$DSH_HOME/skills`、`~/.agents/skills`；`~/.dsh/skills` **不在**范围（HOME 与
  DSH_HOME 分离）。本工作区装技能放 `.agents/skills`；要所有工作区可见才放
  `$DSH_HOME/skills`。

## 客户端插件

- `conversation.input.dock` 条目 order 必须 <20：队列条（order 20）用负边距贴输入卡，
  插它后面会被拉进队列面板。行宽要贴输入卡描边：复用
  `--dsh-composer-side-clearance` / `--dsh-composer-card-max-width`
  （声明在 ConversationRoot.module.css 的 `.body`）。
- 点按钮跑斜杠命令：`ctx.get('remote.commands').execute(sessionId, '/compact', [])`
  ——宿主自己补 command 节点，不碰输入框草稿。Remote 命名空间 = `remote.<ns>`
  cordis 服务，`ctx.remote.x` 与 `ctx.get('remote.x')` 等价。
- 会话导航：`sessions.list` 只是快照、无导航能力；顺序读
  `workspaces.list.getSnapshot()` 的 `sessionIds`（宿主手动顺序）；切会话用
  `ctx.get('uiWorkspace').openSession(id)`。

## dsh-voice-mode

- 配置改动 disable→enable 热生效；但 package 移动 / 换源（package-moved）必须重启
  宿主。想不重启上线：把新构建 `lib/` 拷进 `profiles/web/node_modules/dsh-voice-mode`
  （真实目录、非符号链接），HMR 按旧 URL 检测到文件变化即重载。经反代用麦克风要
  `allowLan: true`（默认 loopback-only 403）。
- 朗读文本来源唯一：宿主 tapActiveStream 只消费当前回合的 text-delta，无任意文本
  朗读入口。「朗读页面已有内容」须新增 /voice-mode/speak + 伪 sessionId，且伪会话帧
  要并入 AEC 参考池、排除出 readAloud / tts-idle / mode:once 判定。
- 抗干扰定论（2026-12-10 评估）：目标说话人隔离（TSE / VoxLock）放浏览器 AEC 之后、
  host VAD 之前，勿在 VAD 内做身份判断。vendored sherpa-onnx 2.0.3 已导出
  createOnlineSpeechDenoiser（Apache-2.0，enroll.onnx 吃 3 秒声样 + chunk_int8 带
  LSTM 状态，int8 包 72.5MB；wasm 未导出 SetVoiceSample，声样走 wav 路径存 host 0600）。
- 试验场跟读样本库在 `plugin/dsh-voice-mode/src/bench-samples.ts`（10 条、各 10–20
  秒、中英双语）；样本含中文字面量必须列进 `test/strings-coverage.test.mjs` 的
  CJK_EXEMPT，时长守卫在 `test/bench-samples.test.mjs`；改完 `npm run build` 重建
  lib/client.js，线上 link: 指向 checkout，刷新页面即生效。
- 提交约定：无 git hooks，提交前自己跑 typecheck + 相关 test + `npm run build`
  （lib/ 随源码同提交，否则 check-lib-drift 红）；功能提交不动 version / 不写
  CHANGELOG（发版提交统一补）；子仓在 dsh-voice-mode/ 内单独 commit，根仓只跟
  docs/ 与 AGENTS.md。

## dsh-lazy-tools

- 核心工具（Bash / 文件 / grep）全消失 → 先查它：toolbox 工具存在即它在生效；
  `eager.json` 是「保持可见」白名单非拦截黑名单，里面查不到 Bash 是正常的。Fork 源码
  `/data/home/ws-plugin/dsh-lazy-tools`（v1.8.1 修 agent-scope 收窄），细节看其 README。

## 外部 CLI

- Claude Code 无头模式问人（2026-12-11 核实）：`claude -p` Manual 模式下
  AskUserQuestion 无人可答直接拒；真人通道三条：`--permission-prompt-tool mcp__x__y`
  （MCP 工具回 `{"behavior":"allow","updatedInput":{…}}` 可塞 answers）、
  PermissionRequest hook（`decision.behavior=allow`，默认 600s 超时）、Agent SDK
  `canUseTool`。HTTP MCP 默认 60s 超时，长阻塞要调 `MCP_TOOL_TIMEOUT`。Codex 对应
  走 app-server 的 requestUserInput。

## 应用

- goofish（闲鱼监控）：查价速取与真实库路径见 `k3s-lab/goofish/README.md`。
- 小红书 MCP：二维码登录在本环境不可用（返回的是噪声诱饵图，永远扫不成）；唯一
  可行路径是导入 cookies.json——浏览器 F12 → Network → 任意请求复制 Cookie
  （web_session 是 HttpOnly，document.cookie 取不到），写入后下次 NewBrowser 自动加载。
