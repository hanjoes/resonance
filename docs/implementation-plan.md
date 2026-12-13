# Resonance 分阶段集成与实现方案

资料来源：审定版 Page 用 WebFetch 打开返回 403，所以改用仓库 `hanjoes/resonance` 里 PR #1 分支 `docs/architecture-report` 上的 `docs/architecture-report.md`，这份文件自述是该 Page 的 Markdown 转换版。PR #1 目前仍是 OPEN，`main` 上还没有 `docs/`。我没有改仓库，也没有推送任何东西。

## 结论
1. **第一阶段直接用本机 `livekit-server --dev`，不做纯 WebRTC P2P。** P2P 要临时造一个信令服务器，可能还要 coturn，而这两样最终架构里都没有，做完只能扔掉。`--dev` 同样不依赖公网，在本机就能跑通信令、媒体和令牌，Electron 里写的语音代码可以一路保留到最终版。P2P 唯一的额外价值是把「Electron 麦克风权限问题」和「LiveKit 问题」分开排查，这件事用一个 `getUserMedia` 电平条就够了（见 P0）。
2. **一共 9 步（P0–P8），每一步都有可复现的验收标准。** 顺序是：语音 → Hub → 文字 → 历史 → 40 人上限 → UI → 打包 → 上云。语音放在最前面，因为它是最大的未知项。
3. **「只开 443、走 TURN/TLS」这条路径本地无法真实复现，列为上云后的验证项。** 已证实 `--dev` 默认不开 TURN。40 人上限中 Hub 那部分可以在本地完整验证；SFU 部分用 `lk perf load-test` 在本地粗测，带宽和 NAT 只能上云再验。
4. **和仓库现有文档有冲突，见第 4 节。** 最重要的一条：审定版说 electron-builder 默认会做 ad-hoc 签名，但现在的版本已经不做了。

## 1. 本地开发环境（已证实）
| 事实 | 来源 |
|---|---|
| `livekit-server --dev` 的默认密钥是 `devkey` / `secret` | [本地运行文档](https://docs.livekit.io/transport/self-hosting/local/) |
| 默认绑定 `127.0.0.1:7880`，局域网访问要加 `--bind 0.0.0.0` | 同上 |
| `--dev` 只是开 debug 日志、改控制台格式、开 `/debug/pprof`，官方注明「不可用于生产」 | [main.go](https://github.com/livekit/livekit/blob/master/cmd/server/main.go) |
| 有 `--node-ip`、`--udp-port` 参数；绑定非回环地址时，RTC IP 会跟随绑定地址 | 同上 |
| `--dev` 不开 TURN：`turn.enabled` 默认是 false，dev 分支也没有打开它 | [config-sample.yaml](https://github.com/livekit/livekit/blob/master/config-sample.yaml)、main.go |
| 官方 CLI 叫 `lk`，常用命令有 `lk token create`、`lk room join`、`lk perf load-test`；旧的 `load-test` 已移除 | [livekit-cli](https://github.com/livekit/livekit-cli) |
| `lk` 3.x 默认走账号登录；连自托管服务要用 `--dev` 或 `--api-key/--api-secret`，或者设置 `LIVEKIT_LEGACY_AUTH=1` | 同上 |
| 生成令牌：`lk token create --api-key devkey --api-secret secret --join --room test_room --identity test_user --valid-for 24h` | [CLI 文档](https://docs.livekit.io/reference/developer-tools/livekit-cli) |
| `lk perf load-test --audio-publishers N --subscribers M` 会让 N 个模拟发言人循环播放预录音频；`lk room join --publish-demo` 发的是视频，对本项目没用 | livekit-cli |
| 当前版本：server v1.14.0（2026-12-10 UTC），lk v3.0.1（2026-12-11 UTC），livekit-client 2.26.3 | GitHub/npm，2026-12-14 查询 |
| `livekit-client` 自带 UMD 单文件 `dist/livekit-client.umd.js`（已证实）。据此推断：页面里用 `<script>` 直接引入即可，不需要打包工具 | 已核对 npm 包 |
| `Room.connect` 的 `rtcConfig` 可以设置 `iceTransportPolicy: 'relay'` | [RoomConnectOptions](https://docs.livekit.io/client-sdk-js/interfaces/RoomConnectOptions.html) |
| Electron 的 `autoplayPolicy` 默认是 `no-user-gesture-required`，远端音频不用用户点一下就能播放 | [webPreferences](https://www.electronjs.org/docs/latest/api/structures/web-preferences) |
| macOS 请求麦克风权限，Info.plist 里必须写 `NSMicrophoneUsageDescription` | [systemPreferences](https://www.electronjs.org/docs/latest/api/system-preferences) |

```mermaid
flowchart LR
  subgraph PC["一台电脑（或局域网两台）"]
    E1["Electron 实例 A"]
    E2["Electron 实例 B（不同 --user-data-dir）"]
    HUB["Hub：Node + ws + SQLite"]
    LK["livekit-server --dev 127.0.0.1:7880"]
    LKCLI["lk：令牌 / 假发言人 / load-test"]
  end
  E1 & E2 -- "ws 聊天/令牌" --> HUB
  E1 & E2 -- "WebRTC 信令+音频" --> LK
  LKCLI --> LK
  HUB -. "HS256 令牌" .-> E1
```
本地环境里没有额外的信令服务器，也没有 coturn。`lk` 只是开发工具，不进产品。

## 2. 分阶段方案
每一步都只建立在上一步已验收的基础上。

### P0 Electron 壳 + 麦克风自检
- **交付物**
  - 一个窗口，显示「麦克风 OK：设备名」和电平条。
  - 主进程的权限处理只放行麦克风（依据 [Electron 安全清单](https://www.electronjs.org/docs/latest/tutorial/security)第 5 条）。
  - Mac 的 Info.plist 写好麦克风用途说明。
- **验收**
  1. 首次运行弹出系统麦克风授权。
  2. 说话时电平条跳动。
  3. 拒绝授权后显示明确的错误提示。
- **衔接**：电平条是一次性诊断，P1 合并时删掉；窗口壳和权限处理保留。

### P1 本地语音：Electron + `livekit-server --dev`（不含 Hub）
- **交付物**
  - 两个输入框（LiveKit 地址、令牌）和「加入」「静音」两个按钮。
  - 加入后发布麦克风，远端音轨绑定到 `<audio>` 播放。
  - 令牌用 `lk token create` 手工生成，SDK 用 `<script>` 引入 UMD 文件。
- **验收**
  1. 同一台机器开两个实例（各用不同的 `--user-data-dir`），用两个 identity 的令牌加入，**能互相听到**。测试时戴耳机，或者让其中一个静音。
  2. 跑 `lk perf load-test --room <房间> --audio-publishers 1 --url ws://localhost:7880 --api-key devkey --api-secret secret`，在 Electron 里能听到预录音频。
  3. `lk room participants list` 能看到自己的 identity，关掉窗口后这个参与者消失。
  4. 点静音后对方听不到，再点一次恢复。
  5. 局域网测试：服务端用 `--bind 0.0.0.0` 启动；如果音频不通，改成 `--bind <局域网 IP>`，必要时再加 `--node-ip`（推断）。
- **衔接**：这里的语音模块会一直保留到最终版。

### P2 最小 Hub + ID 页
- **交付物**
  - **Hub**：Node 单进程，用 `ws` 加一张内存 ID 表。加入成功返回令牌；ID 已被占用返回 `id_taken`；ws 断开时释放 ID。
  - **令牌**：用 `node:crypto` 自己签 HS256，不引 SDK。令牌格式见[官方文档](https://docs.livekit.io/frontends/authentication/tokens/)，推断十几行代码就够，验收第 4 条会检验 LiveKit 认不认。
  - **ID 页**：一个输入框，加「生成」「确认」「取消」三个按钮。「生成」产生 `urn:uuid:` + `crypto.randomUUID()`，生成后仍可编辑。
  - **校验**：去掉首尾空白，不能为空，最长 128 个字符。
- **验收**
  1. 同一个 ID 第二次登录收到 `id_taken`，页面停在 ID 页并给出提示。
  2. 点「生成」20 次，得到 20 个互不相同、格式合法的 ID。
  3. 点「取消」后进程退出。
  4. 用 Hub 签的令牌能加入 LiveKit，`lk room participants list` 里显示的 identity 就是填的 ID。
  5. 关窗后，同一个 ID 可以重新登录。
- **衔接**：用 Hub 签发的令牌替换手填令牌，删掉两个输入框，LiveKit 地址改成构建时写入的常量。

### P3 在线列表 + 文字聊天（只存内存）
- **交付物**
  - Hub 广播 `user_joined`、`user_left`、`chat` 三种消息。
  - 聊天页分三块：消息区、输入框、在线列表。消息用 `textContent` 渲染，防 XSS。
  - 每 30 秒 ping/pong 一次，收不到回应就 `terminate()`（做法见 [ws README](https://github.com/websockets/ws#how-to-detect-and-close-broken-connections)）。
  - 单条消息最长 2000 字；收到非法 JSON 时 Hub 不崩。
- **验收**（用 `node:test` 写集成测试）
  1. 3 个客户端看到一致的在线列表；关掉 1 个，其余两个在 1 秒内更新。
  2. 所有人看到的消息顺序一致。
  3. 用 `kill -STOP` 冻住一个客户端，大约 60 秒内 Hub 断开它并广播 `user_left`。
  4. 发送非法 JSON 或超长消息后，Hub 仍然存活。
- **衔接**：只是新增消息类型，P2 的逻辑保持不变。

### P4 SQLite 历史 + 翻页
- **交付物**
  - 一张表 `messages(id, sender_id, text, created_at)`，开启 WAL（[sqlite WAL](https://www.sqlite.org/wal.html)）。
  - 先写库，再广播。
  - 新用户加入时只发最近 50 条（审定版给的范围是 50–100）；「加载更早」按 `before_id` 往前翻页。
  - SQLite 库默认用 `node:sqlite`。它是 Node 标准库，不需要原生编译，从 v25.7.0 起是 Release Candidate（已证实：[Node 文档](https://nodejs.org/api/sqlite.html)），在 Node 24 上还是实验特性（推断）。
- **验收**
  1. 先发 120 条，新加入的人看到最近 50 条，一页页往前翻到最早一条，不重复也不漏。
  2. 重启 Hub 后历史还在，在线列表清空（审定版设计：在线状态只存在内存里）。
  3. 40 条消息并发发送，不丢失也不乱序。
- **衔接**：把 P3 的内存数组换成数据库表，广播路径不变。

### P5 40 人上限 + 本地容量
- **交付物**
  - Hub 拒绝第 41 个人，返回 `room_full`。
  - 一个开 40 个 ws 连接的小脚本。
  - 用 `lk perf load-test` 做一次本地容量测试。
- **验收**
  1. 40 个连接都进得去，第 41 个收到 `room_full`；退出一个人后，第 41 个能进。
  2. 跑 `lk perf load-test --audio-publishers 3 --subscribers 37`（3 人说话、37 人只听），同时开 1–2 个真实 Electron 客户端在里面听。可以参照官方基准：16 核机器上 10 个发布者、3000 个订阅者，CPU 约 80%（[benchmark](https://docs.livekit.io/transport/self-hosting/benchmark/)）。
  3. 极限场景跑 `--audio-publishers 40 --subscribers 40`。通过标准（推断）：CPU 有余量，真实客户端听着不卡。
- **局限**：压测工具和服务器在同一台机器上，CPU 数字只能算粗测；带宽（3 人说话约 5.3 Mbps，全员开麦约 70 Mbps）和 NAT 要上云后再核对。

### P6 UI 收尾
- **交付物**
  - 加入失败、`room_full`、`id_taken`、Hub 断开这几种情况都有明确提示。
  - 静音按钮挪到聊天页。
  - Hub 断开时不自动重连，只提示并回到 ID 页。
  - LiveKit SDK 自带的重连保持默认设置。
- **验收**
  1. 杀掉 Hub，2 秒内弹出提示并回到 ID 页。
  2. 重启 Hub 后能重新进入。
  3. 拔掉网线再插回，SDK 自动恢复语音。

### P7 打包三个目标平台
- **交付物**：用 electron-builder 出三个包：Windows x64 NSIS，macOS Intel dmg，macOS Apple Silicon dmg。平台范围按审定版 §4，已去掉 Windows ARM64。
- **macOS 签名**（见冲突 1）
  - 需要显式设置 ad-hoc 签名：v26 写 `mac.identity: "-"`，v27 写 `mac.sign.identity: "-"`。
  - 同时设 `hardenedRuntime: false`。官方提醒，ad-hoc 签名配合 hardened runtime 可能导致应用起不来（[electron-builder 文档](https://www.electron.build/docs/features/code-signing/code-signing-mac)）。
  - 用 `mac.extendInfo` 写入 `NSMicrophoneUsageDescription`。
- **验收**
  1. 三个产物都能生成。dmg 在 Mac 上构建，arm64 包最好在 Apple Silicon 机器上构建（[官方建议](https://www.electron.build/mac.html)）。
  2. 在另一台干净的 Mac 上，用浏览器下载或 AirDrop 拿到 arm64 包，走「隐私与安全性 → 仍要打开」（[Apple 步骤](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac)），应用能启动并弹出麦克风授权。
  3. Windows 包在另一台 Windows 上能安装、能启动，SmartScreen 提示时点「仍要运行」。
  4. 装好的客户端连到 P1–P5 的局域网环境，能互相听到，也能聊天。
- **注意**：手上没有 Intel Mac 或 Windows 机器的话，对应平台标「未验证」。electron-builder 官方提醒不要指望一台机器打出所有平台的包（[多平台构建](https://www.electron.build/docs/features/multi-platform-build)），NSIS 能不能在 Mac 上出包要实测。

### P8 上云
- **交付物**
  - 一台公网云服务器，2 vCPU / 4 GB，配三个域名：Hub、LiveKit、TURN。
  - Caddy 在 443 上按域名分流。官方 VM 部署生成器会产出 `caddy.yaml` 和 `docker-compose.yaml`（已证实：[VM 部署](https://docs.livekit.io/transport/self-hosting/vm/)）。TURN/TLS 依赖 Caddy 的 layer4 插件（推断，依据 [Caddy 社区帖](https://caddy.community/t/how-to-combine-layer4-module-with-tls-and-http-modules/16586)）。
  - LiveKit 用正式密钥（**不能用 devkey**），并配置 `use_external_ip` 和 TURN `external_tls`（已证实：[config-sample](https://github.com/livekit/livekit/blob/master/config-sample.yaml)、[部署文档](https://docs.livekit.io/transport/self-hosting/deployment/)）。
  - Hub 用 systemd 运行，只监听 127.0.0.1，由 Caddy 反代；密钥放在环境文件里。
  - 客户端构建时把服务地址换成生产环境的 `wss://`。
- **验收**
  1. 三个域名的证书都有效，`curl -I` 能正常返回。
  2. 在生产 Hub 上复现 `id_taken` 和 `room_full`。
  3. 用生产令牌执行 `lk room join` 能连上 `wss://livekit域名`。
  4. 两个处在不同网络的客户端能互相听到。
  5. 对比两种端口配置：
     - 只开 TCP 443 时，通话仍然成功，`ss -tn` 能看到 443 上的连接，`tcpdump` 抓不到 UDP 包。
     - 加开 UDP 443 或 7882 后，在 WebRTC 统计里能看到选中的候选对变成 UDP。可选：人为制造 5% 丢包，对比两种情况的音质。
  6. 用一个临时测试页设置 `iceTransportPolicy: 'relay'`，单独验证 TURN 是否可用。这个页面不进仓库。
  7. 从笔记本跑 `lk perf load-test --audio-publishers 3 --subscribers 37`，确认服务器出站带宽接近 5.3 Mbps。全员开麦约 70 Mbps，这个要从另一台云机去压，先看清流量套餐再测。
  8. 把 P7 的安装包装到异地朋友的电脑上，实际通话一次。

## 3. 依赖清单
| 依赖 | 理由 |
|---|---|
| `electron`、`electron-builder` | 审定版指定 |
| `livekit-client` | 实现 LiveKit 的信令和媒体协议，标准库没有替代 |
| `ws` | Node 标准库没有 WebSocket 服务端（推断） |
| `node:sqlite`、`node:crypto`、`node:test` | 都是标准库，不新增依赖 |
另外，`livekit-server` 和 `lk` 只是开发和部署时用的工具，不进入产品。

## 4. 与仓库文档的冲突
1. **macOS 签名（审定版 §6）**：审定版写的是「electron-builder ad-hoc signs by default」。但 2026-06-02 合并的 [PR #9822](https://github.com/electron-userland/electron-builder/pull/9822) 已经去掉了自动 ad-hoc 回退：没有证书时直接跳过签名。未签名的 arm64 应用从浏览器下载后会提示「已损坏」，在图形界面里无法绕过（[PR #9007](https://github.com/electron-userland/electron-builder/pull/9007)）。所以必须像 P7 那样显式配置 ad-hoc 签名。另外，electron-builder 文档说 ad-hoc 签名的应用「只能在构建它的那台机器上运行」，这和 Apple 的「仍要打开」流程看起来矛盾，以 P7 验收第 2 条的实测结果为准。
2. **旧报告 `docs/research/architecture-researcher-report.md`**：里面还写着 coturn、PostgreSQL、断线后保留 ID 30–60 秒、说话指示、Redis、「先通文字再接语音」。这些都和审定版冲突，这份报告应视为已被取代。本方案的顺序是语音先行。
3. **Windows ARM64**：审定版 §4 已经去掉这个平台，本方案只做 x64。推断 ARM64 的 Windows 机器可以通过 x64 仿真运行。
4. **额外 UDP 端口**：审定版里这是一个待决项，已放进 P8 验收第 5 条，不算冲突。

## 5. 未做清单（供用户否决）
| 考虑过但没做 | 原因 |
|---|---|
| 纯 WebRTC P2P 冒烟测试 | 要临时搭信令，最终架构里没有，划不来。如果一定要做，就在同一个页面里放两个 RTCPeerConnection 做回环，约 30 行，测完即删 |
| 多人 Mesh、coturn | 审定版已否决 |
| Hub 自动重连 | 审定版没有要求；要做就得处理「旧连接还占着 ID」的约 60 秒窗口，太复杂 |
| 说话指示、输入中提示、已读、消息编辑/删除/搜索 | 不在需求里 |
| ID 保留、密码认证 | 审定版的设计是加入时检查 ID 是否被占用 |
| 限流 | 熟人圈子使用；只保留单条消息长度上限 |
| 多房间、多节点、Redis | 审定版是单房间、单节点 |
| TypeScript、前端框架、打包工具、ORM、日志库、配置库 | 页面简单，原生 JS 加 UMD 就够 |
| 用 Docker 跑 Hub | systemd 就够；Docker 只用在官方生成的 LiveKit 和 Caddy 部分 |
| CI/CD、自动更新、Apple 公证、Windows 代码签名 | 审定版 §6：发给朋友用不强制要求 |
| E2EE | 审定版没采纳 |
| 监控 | 当前规模不需要 |

### 待用户决定
1. SQLite 用哪个库：`node:sqlite`（标准库，但在 Node 24 上还是实验特性），还是 `better-sqlite3`（稳定，但要原生编译）。默认建议用前者。
2. Windows NSIS 安装包在哪里构建：找一台 Windows 机器、用 CI，还是在 Mac 上试（需要实测）。
