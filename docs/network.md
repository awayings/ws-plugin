# 网络：GitHub 拉取（代理、镜像、大仓库）

什么时候读：要从 GitHub 克隆 / 下载大仓库、或网络慢到怀疑人生时。

## 实测事实（2026-12-13，pod 内）

| 项 | 数值 |
|---|---|
| 直连 GitHub | 基本不可用（curl 28 KB/s；git clone 不加代理起不来） |
| 代理 | 环境已注入 `HTTPS_PROXY=http://127.0.0.1:7897`，git 走 libcurl 自动读环境变量，**不用** `git config http.proxy` |
| 单连接速度 | ~65–140 KB/s，且与目标站无关（cloudflare / npm / codeload 都一样）→ 是出口限速 |
| 并发叠加 | 近似线性：4 连接 ~375 KB/s，8 连接 ~670 KB/s |
| 镜像源 | `ghfast.top`、`gh-proxy.com` 单连接同样 ~120 KB/s，**不会更快**；`ghproxy.net`/`ghproxy.cc`/`github.moeyy.xyz`/`kkgithub.com` 不可用 |
| 国内直连 npm | `registry.npmjs.org` 不走代理可达 ~360 KB/s（比走代理快） |

## 怎么拉大仓库

1. 先量体积，别看 `git clone` 开始跑：
   - `gh api repos/<o>/<r>` 的 `size` = 仓库总体积（KB，**含全部历史**）；
   - `gh api repos/<o>/<r>/git/trees/<branch>` 逐目录递归求 blob size 之和 = tip（工作树）体积。
2. 历史远大于 tip 时用浅克隆：`git clone --depth 1 --single-branch <url>`，之后要历史再 `git fetch --unshallow`。
3. ETA：pack ≈ tip 未压缩 × 0.35 ÷ 速度。例：orca tip 314 MB → pack 107 MB → 67 KB/s 下约 27 min。
4. git 的下载不能分片并行，单连接就是天花板；想要并发只能下 tarball 分片（但拿不到真正的 git 仓库，`git pull` 会血缘不符），只在「只要文件不要历史」时用。

## 坑

- 克隆中途不显示总量，只有 `Receiving objects: N% (x/y objects)`；对象数和字节数不成正比，按字节估更准（看 `.git` 目录增长）。
- 4.9 GB 的仓库（如 `stablyai/orca`）全历史克隆在本网络下要 20 h 以上，直接放弃全量。
- 镜像代理不支持 `Content-Length`，分片下载要先自己探边界。

## HF 模型下载（2026-12-10 实测）

- `huggingface.co` 直连被墙；走代理单流仅 80–120 KB/s（宿主 PID1 的
  `NODE_USE_ENV_PROXY=1` 使插件 fetch 也强制走代理，改 `modelHost` 没用）。
- `hf-mirror.com` **绕开代理**才快：`env 清空 + curl --noproxy '*'`，单流 834 KB/s、
  2 路并行峰值约 7 MB/s；走代理反而降到 ~90 KB/s 且 6 路并发只有 547 KB/s
  （CDN 对单客户端限速，并行不线性叠加）。
- 大文件续传：`curl -C -` 接着 `.part` 下（服务端支持 Range，返回 206）。
- 坑：bash 里 `--noproxy *` 不加引号会被 shell 展开成文件名列表，curl 挂死；
  必须 `--noproxy '*'`。

## k3s 拉 ghcr 长尾镜像（2026-12-10 实测）

- `ghcr.m.daocloud.io` 有白名单，长尾 GitHub 项目会被拒；`ghcr.nju.edu.cn`
  9.6 MB/s 首选（451 MB / 48s）；`ghcr.dockerproxy.net` 1.25 MB/s 且忽略 Range；
  `ghcr.chenby.cn` / `ghcr.1ms.run` 不可用；ghcr.io 直连 ~966 KB/s 且大层 reset，
  kubelet 永远 ImagePullBackOff。
- 必须两段式：`skopeo copy --retry-times 8 docker://ghcr.nju.edu.cn/<repo>@<digest>
  dir:/tmp/img`，再 `skopeo copy --dest-creds=… --dest-tls-verify=false
  --dest-precompute-digests dir:/tmp/img docker://hub.zheye.home/library/<name>:<tag>`；
  一步直推会因源站慢报 499。
