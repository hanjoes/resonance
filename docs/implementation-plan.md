# Resonance 分阶段集成与实现方案（含 TDD 增补）

**资料来源与核对**
- 审定版 Page 用 WebFetch 打开时返回 403，所以以仓库 `hanjoes/resonance` 中的 `docs/architecture-report.md` 为准。这份文件自述是该 Page 的 Markdown 转换版。PR #1（`docs/architecture-report`）已合并进 `main`，这份文件和 `docs/research/` 下的旧报告现在都在 `main` 上。
- **截断核对**：本次增补前，我把现稿 `implementation-plan.md` 和仓库 `docs/implementation-plan` 分支（PR #2）逐字节比对过，两者一致，共 198 行、17676 字节，文件以「待用户决定」第 2 条结尾。P8 后半、依赖清单、冲突清单、未做清单和待决事项都在，**现稿本身没有截断**。被截掉约 2600 字的是转发消息，不是文件。本增补稿完整保留了原有内容。
- 我没有改仓库，也没有推送任何东西。

## 结论
1. **第一阶段直接用本机 `livekit-server --dev`，不做纯 WebRTC P2P。**
   - P2P 要临时搭一个信令服务器，可能还要 coturn，而这两样最终架构里都没有，做完只能扔掉。
   - `--dev` 同样不依赖公网，本机就能跑通信令、媒体和令牌，Electron 里写的语音代码可以一路保留到最终版。
   - P2P 唯一的额外价值，是把「Electron 麦克风权限问题」和「LiveKit 问题」分开排查。这件事用一个 `getUserMedia` 电平条就够了（见 P0）。
2. **一共 9 步（P0–P8），每一步都有可复现的验收标准。**
   - 顺序是：语音 → Hub → 文字 → 历史 → 40 人上限 → UI → 打包 → 上云。
   - 语音放在最前面，因为它是最大的未知项。
3. **「只开 443、走 TURN/TLS」这条路径本地无法真实复现，列为上云后的验证项。** `--dev` 默认不开 TURN（已证实）。
   - 40 人上限中，Hub 那部分可以在本地完整验证。
   - SFU 部分用 `lk perf load-test` 在本地粗测；带宽和 NAT 只能上云再验。
4. **Hub 用 Rust 写，客户端和 UI 用 TypeScript 写（都是用户已决定），只用 tsc 编译，不用打包工具。** Hub 测试用 `cargo test`，客户端测试只用 Node 标准库 `node:test`，不引入 Vitest、Jest，也不引入 Playwright。
   - Hub 的逻辑和协议用 `cargo test`，渲染进程里的纯函数用 `node:test` 自动化。
   - Electron 窗口层面的行为，比如系统权限框、「取消」退出、macOS「仍要打开」，保留手工验收。
   - 每一步都按「红 → 绿 → 重构」推进。
5. **和仓库现有文档有冲突，见第 5 节。** 最重要的一条：审定版说 electron-builder 默认会做 ad-hoc 签名，但现在的版本已经不做了。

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
| `livekit-client` 自带 UMD 单文件 `dist/livekit-client.umd.js`（已证实）。据此推断：页面里用 `<script>` 直接引入即可，不需要打包工具。类型从同一个 npm 包取，只写一行声明：`declare const LivekitClient: typeof import('livekit-client')`。全局变量名 `LivekitClient` 是推断，P1 核对 | 已核对 npm 包 |
| `Room.connect` 的 `rtcConfig` 可以设置 `iceTransportPolicy: 'relay'` | [RoomConnectOptions](https://docs.livekit.io/client-sdk-js/interfaces/RoomConnectOptions.html) |
| Electron 的 `autoplayPolicy` 默认是 `no-user-gesture-required`，远端音频不用用户点一下就能播放 | [webPreferences](https://www.electronjs.org/docs/latest/api/structures/web-preferences) |
| macOS 请求麦克风权限，Info.plist 里必须写 `NSMicrophoneUsageDescription` | [systemPreferences](https://www.electronjs.org/docs/latest/api/system-preferences) |

```mermaid
flowchart LR
  subgraph PC["一台电脑（或局域网两台）"]
    E1["Electron 实例 A"]
    E2["Electron 实例 B（不同 --user-data-dir）"]
    HUB["Hub：Rust + tokio-tungstenite + SQLite"]
    LK["livekit-server --dev 127.0.0.1:7880"]
    LKCLI["lk：令牌 / 假发言人 / load-test"]
    T["cargo test / node:test：单元 / 集成"]
  end
  E1 & E2 -- "ws 聊天/令牌" --> HUB
  E1 & E2 -- "WebRTC 信令+音频" --> LK
  LKCLI --> LK
  HUB -. "HS256 令牌" .-> E1
  T -- "ws 客户端" --> HUB
  T -- "lk CLI / 参与者列表" --> LK
```
本地环境里没有额外的信令服务器，也没有 coturn。`lk`、`cargo test` 和 `node:test` 只是开发与测试工具，不进产品。

## 2. 分阶段方案（每步含测试设计）
- 每一步都只建立在上一步已验收的基础上。
- 每步的测试按「先写测试（红）→ 实现（绿）→ 重构」推进，流程见第 3 节。
- **U** 表示单元测试，**I** 表示集成测试，**M** 表示手工验收。

### Rust 重写范围（按阶段）
Hub 用 Rust 写（用户已决定）。仓库目前只有文档，Hub 还没有代码，所以各阶段直接用 Rust 实现，不涉及迁移。
- **P2**：`tokio-tungstenite` WebSocket 服务端、内存 ID 表、`join` / `joined{token}` / `error`，令牌用 `livekit-api` 签发。
- **P3**：在线列表、聊天广播、用 `tokio::time` 做 30 秒心跳。
- **P4**：用 `rusqlite`（`bundled`）存历史和翻页，开启 WAL，先写库再广播。
- **P5**：40 人上限，超出返回 `room_full`；用 Rust 测试做本地的 40 连接容量测试。
- **P0、P1、P6、P7** 只涉及客户端，不受影响；P0 只多装 Rust 工具链和 C 编译器。
- **P8**：部署见 P8 的 Hub systemd 段。

### P0 Electron 壳 + 麦克风自检
- **交付物**
  - 一个窗口，显示「麦克风 OK：设备名」和电平条。
  - 主进程的权限处理只放行麦克风（依据 [Electron 安全清单](https://www.electronjs.org/docs/latest/tutorial/security)第 5 条）。
  - Mac 的 Info.plist 写好麦克风用途说明。
  - 开发机装好 Rust 工具链（`rustup`，stable）和 C 编译器。Hub 从 P2 开始用 Rust 写；`rusqlite` 的 `bundled` 特性会编译 SQLite 的 C 代码，所以需要 C 编译器。
  - 开发机需要 Node ≥ 22.18（推荐 24 LTS ≥ 24.12），这样 `node:test` 能直接运行 `.ts`。另外加上 `tsconfig.json` 和 `npm run build`（即 `tsc`）。
- **验收**
  1. 首次运行弹出系统麦克风授权。
  2. 说话时电平条跳动。
  3. 拒绝授权后显示明确的错误提示。
- **衔接**：电平条是一次性诊断，P1 合并时删掉；窗口壳和权限处理保留。
- **测试设计**
  - **U**：把权限判断抽成纯函数 `allowPermission(permission) => boolean`，断言：`media` 返回 true，`geolocation`、`notifications`、`midi` 返回 false。
    - 不建抽象层：这个函数只在权限处理回调这一处使用，抽出来只是为了能在 Node 里测它。
  - **M**：上面的验收 1–3。系统授权框和真实麦克风无法自动化，电平条跳动只能靠人眼看。
    - 假设备开关 `--use-fake-device-for-media-stream` 能让 getUserMedia 返回测试信号，但要判断的是「人说话时电平跳动」，所以 P0 仍以真人说话为准。
  - **覆盖率**：不设门槛。这一步几乎全是 Electron 和 DOM 代码。
  - **通过标准**：U 全绿，M 三条全部通过。

### P1 本地语音：Electron + `livekit-server --dev`（不含 Hub）
- **交付物**
  - 两个输入框（LiveKit 地址、令牌）和「加入」「静音」两个按钮。
  - 加入后发布麦克风，远端音轨绑定到 `<audio>` 播放。
  - 令牌用 `lk token create` 手工生成，SDK 用 `<script>` 引入 UMD 文件，类型来自上面那一行声明。
- **验收**
  1. 同一台机器开两个实例（各用不同的 `--user-data-dir`），用两个 identity 的令牌加入，**能互相听到**。测试时戴耳机，或者让其中一个静音。
  2. 跑 `lk perf load-test --room <房间> --audio-publishers 1 --url ws://localhost:7880 --api-key devkey --api-secret secret`，在 Electron 里能听到预录音频。
  3. `lk room participants list` 能看到自己的 identity，关掉窗口后这个参与者消失。
  4. 点静音后对方听不到，再点一次恢复。
  5. 局域网测试：服务端用 `--bind 0.0.0.0` 启动；如果音频不通，改成 `--bind <局域网 IP>`，必要时再加 `--node-ip`（推断）。
- **衔接**：这里的语音模块会一直保留到最终版。
- **测试设计**
  - **U（静音状态）**：纯函数 `nextMute(muted) => !muted`，再加一个把状态映射到音轨 `enabled` 的小函数。断言：连续调用两次回到原值；`muted=true` 时 `enabled=false`。
  - **I（LiveKit 通路，不经 Electron）**：Node 里用 `child_process` 起 `livekit-server --dev`（或者要求先手工起好），再 `lk perf load-test --audio-publishers 1`，轮询 `lk room participants list --json`。
    - 断言：出现 1 个模拟发言人，并且它有音频轨道。
    - 验证的是 SFU 能接受连接、发布和订阅，**不能**证明「听得到」。
  - **M**：验收 1–5，包括真人耳听、静音后对方是否真的听不到、局域网连通。
    - 自动化可以验证「轨道已发布」，但音频内容和可懂度要靠人听。
  - **覆盖率**：不设门槛。
  - **通过标准**：U 和 I 全绿，M 全部通过。

### P2 最小 Hub + ID 页
- **交付物**
  - **Hub**：Rust 单进程，用 `tokio` + `tokio-tungstenite` 加一张内存 ID 表。加入成功返回令牌；ID 已被占用返回 `id_taken`；ws 断开时释放 ID。
  - **令牌**：用 LiveKit 官方的 `livekit-api`（只开令牌功能）里的 `AccessToken` 签 HS256，不自己拼 JWT。令牌格式见[官方文档](https://docs.livekit.io/frontends/authentication/tokens/)。验收第 4 条会检验 LiveKit 认不认。
  - **ID 页**：一个输入框，加「生成」「确认」「取消」三个按钮。「生成」产生 `urn:uuid:` + `crypto.randomUUID()`，生成后仍可编辑。
  - **校验**：去掉首尾空白，不能为空，最长 128 个字符。
  - **协议**（这里一次定全，后面各步按需实现）：消息都是 JSON，用 `type` 字段区分。
    - 客户端发：`join{id}`、`chat{text}`、`history{before_id}`。
    - Hub 发：`joined{token, users, history}`、`user_joined{id}`、`user_left{id}`、`chat{id, sender_id, text, created_at}`、`history{messages}`、`error{code}`。
    - `error.code` 取值：`invalid_id`、`id_taken`、`too_long`、`invalid`、`room_full`。
    - P2 只实现 `join`、`joined{token}`、`error`；`chat`、`user_joined`、`user_left` 和 `joined.users` 在 P3 实现，`history` 和 `joined.history` 在 P4 实现。
  - **协议同步**：仓库里放一个 `protocol-fixtures/` 目录，每种消息一个 JSON 样例。Hub 的 Rust 测试用 `serde_json` 解析并往返这些样例，客户端的 `node:test` 也解析并往返同样的样例，两边对不上时测试就会失败。协议变更时先改样例。不用代码生成工具。客户端为每种消息手写一个 TS 类型；往返测试仍以样例为准，类型不替代测试。
- **验收**
  1. 同一个 ID 第二次登录收到 `id_taken`，页面停在 ID 页并给出提示。
  2. 点「生成」20 次，得到 20 个互不相同、格式合法的 ID。
  3. 点「取消」后进程退出。
  4. 用 Hub 签的令牌能加入 LiveKit，`lk room participants list` 里显示的 identity 就是填的 ID。
  5. 关窗后，同一个 ID 可以重新登录。
- **衔接**：用 Hub 签发的令牌替换手填令牌，删掉两个输入框，LiveKit 地址改成构建时写入的常量。
- **测试设计**
  - **U（ID 表）**
    - 首次 `join("alice")` 返回 ok。
    - 再次 `join("alice")` 返回 `id_taken`。
    - `release("alice")` 之后再 join 成功。
    - `" alice "` 和 `"alice"` 视为同一个 ID。
    - 空串、纯空白、129 个字符都返回 `invalid_id`。
  - **U（令牌）**
    - 解码 payload 后断言：`sub` 等于 ID，`video.room` 等于固定房间名，`video.roomJoin` 为 true，`exp` 大于 `nbf`。
    - 用同一密钥重算 HMAC，断言签名一致。
  - **U（生成按钮，渲染进程纯函数）**：`newId()` 返回值匹配 `^urn:uuid:[0-9a-f-]{36}$`；调用 1000 次，结果全部唯一。
  - **I（ws 协议）**
    - 在测试进程内起 Hub，监听 `127.0.0.1:0`，用 `tokio-tungstenite` 客户端连两次。
    - 断言：第一个客户端收到 `joined` 和令牌；第二个收到 `error`，`code` 为 `id_taken`。
    - 关闭第一个连接后，第二个重新加入成功。
  - **I（LiveKit 接受令牌）**：用 Hub 令牌执行 `lk room join`，断言 `lk room participants list` 里出现该 identity。
  - **M**：验收 3（「取消」退出进程），以及验收 4 的音频部分（能入房并且听得到）。
  - **覆盖率**：Hub 核心逻辑（ID 表、校验、令牌）行覆盖率 ≥ 85%，用 `cargo-llvm-cov` 统计（开发工具，不是依赖）。
  - **通过标准**：U 和 I 全绿，并达到覆盖率门槛，M 通过。
- **TDD 示例（id_taken）**
  1. **红**：先写测试，此时 `ids.rs` 里还没有 `Registry`。
     ```rust
     #[cfg(test)]
     mod tests {
         use super::*;

         #[test]
         fn 同一_id_第二次加入返回_id_taken() {
             let mut reg = Registry::new();
             assert_eq!(reg.join("alice"), Ok(()));
             assert_eq!(reg.join("alice"), Err(ErrorCode::IdTaken));
         }
     }
     ```
     运行 `cargo test`，因为 `Registry` 还不存在而编译失败，测试为红。
  2. **绿**：写最少的实现。`Registry` 内部用一个 `HashSet`：已有该 ID 就返回 `Err(ErrorCode::IdTaken)`，否则加入并返回 `Ok(())`。再次运行，测试通过。
  3. **继续红绿**：逐条补上规范化、释放、非法 ID 的测试，每条都先看它失败，再实现。
  4. **重构**：在测试全绿的前提下整理代码，比如把 trim 和长度检查合成一个 `normalize` 函数。不新增抽象层。
  5. 之后把同样的行为搬到 ws 协议层，写成集成测试，同样先红后绿。

### P3 在线列表 + 文字聊天（只存内存）
- **交付物**
  - Hub 广播 `user_joined`、`user_left`、`chat` 三种消息。
  - 聊天页分三块：消息区、输入框、在线列表。消息用 `textContent` 渲染，防 XSS。
  - 每 30 秒 ping/pong 一次，收不到回应就断开连接，用 `tokio::time` 计时。
  - 单条消息最长 2000 字；收到非法 JSON 时 Hub 不崩。
- **验收**（用 `cargo test` 写集成测试，Hub 在测试进程内起在 `127.0.0.1:0`，用 `tokio-tungstenite` 客户端连接）
  1. 3 个客户端看到一致的在线列表；关掉 1 个，其余两个在 1 秒内更新。
  2. 所有人看到的消息顺序一致。
  3. 用 `kill -STOP` 冻住一个客户端，大约 60 秒内 Hub 断开它并广播 `user_left`。
  4. 发送非法 JSON 或超长消息后，Hub 仍然存活。
- **衔接**：只是新增消息类型，P2 的逻辑保持不变。
- **测试设计**
  - **U（消息校验）**：`validateChat` 对 2000 字返回 ok，对 2001 字返回 `too_long`；对空串或非字符串返回 `invalid`。
  - **U（心跳，用假时钟）**：用 `tokio::time::pause` 暂停时间，再用 `tokio::time::advance` 推进，不用真等 60 秒。
    - 用一个假连接对象，记录 ping 和断开的调用次数。
    - 推进 30 秒后断言发出了一次 ping；再推进 30 秒且期间没有 pong，断言连接被断开。
    - 如果中间收到过 pong，断言连接没有被断开。
  - **U（渲染数据）**：`formatMessage({sender_id, text})` 这类纯函数在 Node 里测试。凡是调用 `textContent` 的 DOM 代码不做单测，放进 M。
  - **I（广播）**
    - 3 个 `tokio-tungstenite` 客户端加入，断言每个客户端收到的在线列表都是这 3 个 ID。
    - 依次发送 5 条消息，断言三个客户端收到的顺序完全一致，且都带 `sender_id`。
    - 关闭一个客户端，断言其余客户端收到 `user_left`。
  - **I（健壮性）**：发送 `"{bad json"` 和 5000 字的消息，断言发送方收到 `error`，Hub 进程仍在，其他客户端还能正常收发。
  - **M**：验收 3 的 `kill -STOP` 场景。自动化里用假时钟覆盖心跳逻辑；真实的 TCP 半开连接行为保留一次手工验证。
  - **M**：发送 `<img src=x onerror=alert(1)>`，页面上原样显示为文字，不弹窗。
  - **覆盖率**：Hub 行覆盖率 ≥ 85%。
  - **通过标准**：U 和 I 全绿，并达到覆盖率门槛，M 通过。

### P4 SQLite 历史 + 翻页
- **交付物**
  - 一张表 `messages(id, sender_id, text, created_at)`，开启 WAL（[sqlite WAL](https://www.sqlite.org/wal.html)）。
  - 先写库，再广播。
  - 新用户加入时只发最近 50 条（审定版给的范围是 50–100）；「加载更早」按 `before_id` 往前翻页。
  - SQLite 库用 `rusqlite`，开 `bundled` 特性（Hub 已定为 Rust）：编译时自带 SQLite，服务器上不用另装 SQLite 库。`bundled` 会编译 C 代码，构建机需要 C 编译器。
- **验收**
  1. 先发 120 条，新加入的人看到最近 50 条，一页页往前翻到最早一条，不重复也不漏。
  2. 重启 Hub 后历史还在，在线列表清空（审定版设计：在线状态只存在内存里）。
  3. 40 条消息并发发送，不丢失也不乱序。
- **衔接**：把 P3 的内存数组换成数据库表，广播路径不变。
- **测试设计**
  - **U（存储层，用内存库 `:memory:`）**
    - 插入 120 条后调用 `recent(50)`，断言返回 id 71–120，按 id 升序排列。
    - 调用 `before(71, 50)`，断言返回 id 21–70；再调用 `before(21, 50)`，断言返回 id 1–20。
    - 空库时 `recent` 返回空数组。
  - **U（WAL）**：对文件库断言 `PRAGMA journal_mode` 返回 `wal`。
  - **I（加入时的历史）**：先发 120 条，新客户端 join 后断言 `joined.history` 正好是 50 条，而且是最新的 50 条。
  - **I（持久化）**：写入若干条后结束 Hub 进程再重启，新客户端仍能拿到这些历史；在线列表为空。
  - **I（并发）**：40 个客户端同时各发 1 条，断言库里有 40 条，id 连续，并且每个客户端收到的顺序和 id 顺序一致。
  - **覆盖率**：存储层和 Hub 行覆盖率 ≥ 85%。
  - **通过标准**：U 和 I 全绿，并达到覆盖率门槛。

### P5 40 人上限 + 本地容量
- **交付物**
  - Hub 拒绝第 41 个人，返回 `room_full`。
  - 一个开 40 个 ws 连接的 Rust 测试（`cargo test`），Hub 侧只用一套工具链，不另写脚本。
  - 用 `lk perf load-test` 做一次本地容量测试。
- **验收**
  1. 40 个连接都进得去，第 41 个收到 `room_full`；退出一个人后，第 41 个能进。
  2. 跑 `lk perf load-test --audio-publishers 3 --subscribers 37`（3 人说话、37 人只听），同时开 1–2 个真实 Electron 客户端在里面听。可以参照官方基准：16 核机器上 10 个发布者、3000 个订阅者，CPU 约 80%（[benchmark](https://docs.livekit.io/transport/self-hosting/benchmark/)）。
  3. 极限场景跑 `--audio-publishers 40 --subscribers 40`。通过标准（推断）：CPU 有余量，真实客户端听着不卡。
- **局限**：压测工具和服务器在同一台机器上，CPU 数字只能算粗测；带宽（3 人说话约 5.3 Mbps，全员开麦约 70 Mbps）和 NAT 要上云后再核对。
- **测试设计**
  - **U（上限）**：上限值作为参数传入，测试里用 2 就能覆盖，不用真开 40 个。
    - 第 3 次 join 返回 `room_full`。
    - 释放 1 个后可以再 join。
    - `room_full` 的连接不占用 ID。
  - **I（40 个连接）**：40 个 `tokio-tungstenite` 客户端加入进程内起在 `127.0.0.1:0` 的 Hub，断言全部收到 `joined`；第 41 个收到 `room_full`。之后关闭 1 个，断言第 41 个重新加入成功。
  - **I（SFU 参与者数）**：`lk perf load-test --audio-publishers 3 --subscribers 37` 运行期间，轮询 `lk room participants list`，断言参与者数达到 40。这只说明 40 个参与者能同时在房间里，**不代表**音质达标。
  - **M**：验收 2 和 3 里真实客户端的听感，以及 CPU 观察。
  - **覆盖率**：Hub 行覆盖率 ≥ 85%。
  - **通过标准**：U 和 I 全绿，M 通过。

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
- **测试设计**
  - **U（错误码映射）**：纯函数 `errorText(code)`，断言 `id_taken`、`room_full`、`invalid_id`、`too_long` 各自映射到对应文案，未知错误码映射到兜底文案。
  - **U（页面切换状态）**：纯函数 `nextScreen(screen, event)`，断言 `chat` 页收到 `hub_closed` 后切到 `id` 页，并带上断开提示。
  - **M**：验收 1–3，包括真实关闭进程、断网恢复和 SDK 重连。
  - **覆盖率**：这两个纯函数要求行覆盖率 ≥ 90%，和 §3.4 渲染进程纯函数的门槛一致；不代表整个 UI 的覆盖率。
  - **通过标准**：U 全绿，M 通过。

### P7 打包三个目标平台
- **交付物**：用 electron-builder 出三个包：Windows x64 NSIS，macOS Intel dmg，macOS Apple Silicon dmg。平台范围按审定版 §4，已去掉 Windows ARM64。打包前先运行 `npm run build`，electron-builder 打包编译后的产物。
- **macOS 签名**（见冲突 1）
  - 需要显式设置 ad-hoc 签名：v26 写 `mac.identity: "-"`，v27 写 `mac.sign.identity: "-"`。
  - 同时设 `hardenedRuntime: false`。官方提醒，ad-hoc 签名配合 hardened runtime 可能导致应用起不来（[electron-builder 文档](https://www.electron.build/docs/features/code-signing/code-signing-mac)）。
  - 用 `mac.extendInfo` 写入 `NSMicrophoneUsageDescription`。
- **验收**
  1. 三个产物都能生成。dmg 在 Mac 上构建，arm64 包最好在 Apple Silicon 机器上构建（[官方建议](https://www.electron.build/mac.html)）。
  2. 在另一台干净的 Mac 上，用浏览器下载或 AirDrop 拿到 arm64 包，走「隐私与安全性 → 仍要打开」（[Apple 步骤](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac)），应用能启动并弹出麦克风授权。
  3. Windows 包在另一台 Windows 上能安装、能启动，SmartScreen 提示时点「仍要运行」。
  4. 装好的客户端连到 P1–P5 的局域网环境，能互相听到，也能聊天。
- **注意**：手上没有 Intel Mac 的话，对应平台标「未验证」。electron-builder 官方提醒不要指望一台机器打出所有平台的包（[多平台构建](https://www.electron.build/docs/features/multi-platform-build)），所以 Windows NSIS 包在用户自己的 Windows 机器上本地构建（用户已决定），不用 CI，也不在 Mac 上试。
- **测试设计**
  - **I（产物检查，脚本）**：构建后检查产物文件是否存在、文件名里的架构是否正确。
    - macOS 对 `.app` 执行 `codesign -dv`，断言输出里有 `Signature=adhoc`。
    - 用 `plutil -p Info.plist`（或等价方式）断言包含 `NSMicrophoneUsageDescription`。
  - **M**：验收 2–4，包括另一台机器上的 Gatekeeper 和 SmartScreen 行为、麦克风授权、真实通话。这些无法自动化，也不搭 CI。
  - **通过标准**：产物检查通过，各平台 M 通过；没有对应机器的平台标「未验证」。

### P8 上云
- **交付物**
  - 一台公网云服务器，2 vCPU / 4 GB，配三个域名：Hub、LiveKit、TURN。
  - 不用 Docker（用户已决定）：Hub、LiveKit、Caddy 三个都作为 systemd 服务运行，各一个 unit 文件，开机自启、崩溃自动重启。
  - Caddy 在 443 上按域名分流。TURN/TLS 依赖 Caddy 的 layer4 插件（推断，依据 [Caddy 社区帖](https://caddy.community/t/how-to-combine-layer4-module-with-tls-and-http-modules/16586)），标准版 Caddy 不带这个插件，带插件的二进制二选一：用 `xcaddy build --with github.com/mholt/caddy-l4` 自己构建，或者在 [Caddy 下载页](https://caddyserver.com/download) 勾选 layer4 模块后下载。
  - LiveKit 直接用官方发布的 `livekit-server` 二进制。官方 VM 部署生成器（[VM 部署](https://docs.livekit.io/transport/self-hosting/vm/)）只拿它产出的 `caddy.yaml` 和 LiveKit 配置内容做参考，它产出的 `docker-compose.yaml` 不用。
  - LiveKit 用正式密钥（**不能用 devkey**），并配置 `use_external_ip` 和 TURN `external_tls`（已证实：[config-sample](https://github.com/livekit/livekit/blob/master/config-sample.yaml)、[部署文档](https://docs.livekit.io/transport/self-hosting/deployment/)）。
  - Hub 是一个 Rust 发布二进制：用 `cargo build --release` 构建，产物是 `target/release/` 下的一个文件。在服务器上构建，或者在另一台 Linux 机器上构建后拷过去；`rusqlite` 的 `bundled` 特性要编译 C 代码，交叉编译需要对应的 C 交叉工具链，不能当成简单的事（推断）。运行 Hub 时服务器上不用装 Node；如果在别处构建，服务器上也不用装 Rust。
  - 把二进制拷到服务器，Hub 的 systemd unit 里 `ExecStart` 指向它。Hub 只监听 127.0.0.1，由 Caddy 反代；密钥放在 `EnvironmentFile` 指定的环境文件里。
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
- **测试设计**
  - **I（上云后的冒烟脚本，`node:test` 或 shell）**
    - 对三个域名执行 HTTPS 请求，断言证书校验通过、状态码正常。
    - 用 `wss://` 连生产 Hub：同一 ID 第二次加入，断言收到 `id_taken`。
    - 用 `lk room join` 加生产令牌连接 `wss://livekit域名`，断言参与者列表里出现该 identity。
  - **I（回归）**：本地全部 U 和 I 测试在部署前重跑一遍，要求全绿。
  - **M**：验收 4、5、6、8，包括跨网络耳听、只开 443 时走 TURN/TLS 的路径、UDP 对比和朋友实测。这些只能上云后手工验证。
  - **通过标准**：冒烟脚本全绿，M 全部通过，或者对未验证项明确标注。

## 3. TDD 方法与测试选型

### 3.1 测试先行流程
每一步都按下面的顺序做：
1. 从这一步的验收标准里挑出可以自动化的行为，写成测试。
2. 运行测试，**确认它失败（红）**，而且失败原因是功能缺失，不是测试本身写错。
3. 写最少的实现，直到测试通过（绿）。
4. 在测试全绿的前提下重构，删掉多余代码。
5. 把这一步的手工验收跑一遍，再进入下一步。

适用范围：
- Hub 逻辑、协议、存储、令牌、渲染进程纯函数，严格测试先行。
- Electron 窗口、系统权限、打包和上云路径以手工验收为主，能写的检查脚本事后补上即可，不硬套红绿流程。

### 3.2 框架选型
| 选项 | 结论 | 依据 |
|---|---|---|
| **cargo test**（Hub 的单元和集成测试） | **采用** | Rust 自带，零新增依赖。Hub 集成测试在测试进程内把 Hub 起在 `127.0.0.1:0`，用 `tokio-tungstenite` 客户端连接。心跳等计时测试用 `tokio::time::pause`，需要在 `[dev-dependencies]` 给 `tokio` 开 `test-util` 特性。覆盖率用 `cargo-llvm-cov` 统计，它是开发工具，不是依赖 |
| **node:test**（客户端纯函数、集成） | **采用** | 标准库，零新增依赖。测试运行器从 v20 起稳定；watch 模式（`--watch`）从 v26.14.0 起稳定；MockTimers 从 v23.1.0 起稳定；覆盖率 `--experimental-test-coverage` 仍是实验特性，但够用；`--test-coverage-lines=N` 可设门槛，低于门槛时退出码为 1；`--test-coverage-include` 可限定统计文件（已证实：[Node 测试文档](https://nodejs.org/api/test.html)、[CLI 文档](https://nodejs.org/api/cli.html)）。Node 自带的类型擦除可以直接运行 `.ts`：从 v23.6.0/v22.18.0 起默认开启，从 v25.2.0/v24.12.0 起稳定（已证实：[Node TypeScript 文档](https://nodejs.org/api/typescript.html)）。限制：只支持可擦除语法，不能用 enum、参数属性、含运行时代码的 namespace；类型导入必须写 `import type`；导入必须带 `.ts` 扩展名。`tsconfig.json` 打开 `erasableSyntaxOnly`、`verbatimModuleSyntax` 和 `rewriteRelativeImportExtensions`。类型检查单独用 `tsc --noEmit`。类型会被替换成空白，所以覆盖率行号不受影响（推断，P0 验证） |
| Vitest / Jest | 不用 | 功能上 node:test 已经够用，引入它们只会多一个第三方依赖和配置 |
| `mock.module` | 不用 | 仍是早期开发状态，而且需要 `--experimental-test-module-mocks`（已证实：Node 测试文档）。用参数传入依赖即可，不需要模块级打桩 |
| **Playwright `_electron.launch`** | 不用 | 官方说明 Playwright 对 Electron 的支持是**实验性**的（已证实：[Playwright Electron](https://playwright.dev/docs/api/class-electron)）。它会新增依赖和浏览器下载，而要自动化的窗口行为很少，手工验收成本更低 |

**Electron 各部分怎么测**
- **主进程**：只把权限判断抽成纯函数，在 Node 里测。窗口创建、退出这类行为手工验证。
- **渲染进程**：把不依赖 DOM 的逻辑写成纯函数，比如 ID 生成、错误文案、页面切换、静音状态。这些纯函数写在 `.ts` 文件里，经 tsc 编译后，页面用 `<script type="module">` 引入，测试直接 import 源 `.ts`。DOM 操作和 LiveKit SDK 调用不做单测。
- **主进程和 preload 的编译**：主进程、preload 和渲染进程都由 tsc 编译到同一个构建输出目录。沙箱里的 preload 不能用 ES 模块，所以保持单文件、不写 import；具体模块格式在 P0 决定（推断）。
- **麦克风与无头环境**：
  - Chromium 的 `--use-fake-ui-for-media-stream` 会跳过麦克风授权，`--use-fake-device-for-media-stream` 会用测试信号代替真实麦克风（已证实：[WebRTC 官方测试页](https://webrtc.github.io/webrtc-org/testing/)）。
  - 这两个开关只在手工调试或以后自动化时使用，**不能**替代真实麦克风和真人耳听。
  - 本方案不搭无头 CI，所以它们不是必需的。

**LiveKit 怎么隔离**
- **单元测试不碰 LiveKit。** 客户端的 LiveKit 调用集中在语音模块里，逻辑很少，直接放到集成测试和手工验收里验证。
- 不为了打桩去建 `Room` 接口或封装层，因为只有一个调用点，违反防过度设计原则。如果以后确实需要隔离某个调用，用 `mock.fn` 替换传入的函数即可，不新建接口。
- **集成测试真跑 `livekit-server --dev`**，用 `lk room participants list`（必要时加 `--json`）或 `lk perf load-test` 做断言。
- **令牌**：Hub 用 `livekit-api` 的 `AccessToken` 签发，单元测试解码 payload 并重算 HMAC；再用 `lk room join` 确认 LiveKit 真的接受。

### 3.3 本地测试命令
| 命令 | 作用 |
|---|---|
| `cargo test` | Hub：跑 Hub 的全部单元测试和不依赖 LiveKit 的集成测试 |
| `cargo llvm-cov --ignore-filename-regex 'main\.rs' --fail-under-lines 85` | Hub：统计行覆盖率，低于 85% 时失败。排除只做启动的 `main.rs`，它没有单测，覆盖率为 0%，计入会拉低总数（推断：参数名以 `cargo-llvm-cov` 实际版本为准） |
| `npm test` | 客户端：`node --test`，跑渲染进程纯函数测试 |
| `npm run test:watch` | 客户端：`node --test --watch`，开发时使用 |
| `npm run test:coverage` | 客户端：`node --test --experimental-test-coverage --test-coverage-lines=90 --test-coverage-include='src/renderer/**/*.ts' --test-coverage-exclude='test/**'`，只统计渲染进程纯函数文件，排除测试目录（路径按实际目录调整）。不限定范围时，Node 22.18 会把测试文件也计入，覆盖率被抬高（代码审核员实测：73.7% 被抬到 80%） |
| `npm run test:livekit` | 需要先起 `livekit-server --dev`，跑依赖 LiveKit 的集成测试 |
| `npm run test:smoke:cloud` | P8 上云后运行的冒烟脚本 |
| `npm run typecheck` | 客户端：`tsc --noEmit`，只做类型检查 |
| `npm run build` | 客户端：`tsc`，把 `.ts` 编译成 `.js` |

不搭 CI 平台，所有命令都在开发机上手工运行。

### 3.4 覆盖率门槛
| 范围 | 门槛 | 说明 |
|---|---|---|
| Hub 核心逻辑（ID、校验、令牌、消息、存储、上限），用 `cargo test` + `cargo-llvm-cov` | 行覆盖率 ≥ 85% | 分支多、出错代价高，值得设门槛 |
| 渲染进程纯函数，用 `node:test` | 行覆盖率 ≥ 90% | 函数小，容易覆盖 |
| Electron 主进程、DOM、SDK 调用 | 不设门槛 | 靠集成测试和手工验收 |
| 一律 100% | 不采用 | 会逼着为防御性分支写没有价值的测试 |

### 3.5 无法自动化、保留手工的项目
- 真人耳听：互相能听到、静音生效、40 人压测时的音质。
- 系统麦克风授权框，以及拒绝授权后的提示。
- 「取消」按钮退出应用。
- macOS 在另一台机器上的「仍要打开」，以及 Windows 的 SmartScreen。
- 跨网络通话、只开 443 时走 TURN/TLS、UDP 对比。
- 断网后 SDK 自动重连。

## 4. 依赖清单
| 依赖 | 理由 |
|---|---|
| `electron`、`electron-builder` | 审定版指定 |
| `livekit-client` | 实现 LiveKit 的信令和媒体协议，标准库没有替代 |
| `tokio`（Hub） | 异步运行时。Rust 标准库没有异步运行时，`tokio-tungstenite` 也依赖它。`[dev-dependencies]` 里的 `tokio` 要开 `test-util` 特性，`tokio::time::pause` 需要它；只开 `full` 会编译失败（`full` 不含 `test-util`） |
| `tokio-tungstenite`（Hub） | WebSocket 服务端和测试客户端。Rust 标准库没有 WebSocket |
| `rusqlite`，开 `bundled` 特性（Hub） | 读写 SQLite 历史。Rust 标准库没有 SQLite；`bundled` 自带 SQLite 源码，会编译 C 代码，构建机需要 C 编译器 |
| `serde_json`（Hub，需要时加 `serde` 的 derive） | 解析和生成 JSON 协议消息。Rust 标准库没有 JSON |
| `livekit-api`，只开令牌功能（Hub） | 用官方库签 LiveKit 的 HS256 令牌，不自己拼 JWT |
| `node:test`（客户端） | 标准库，不新增依赖 |
| `typescript`（客户端，开发依赖） | 用户要求客户端用 TypeScript，只有 tsc 能做类型检查和编译 |

Hub 不用 axum 等 Web 框架，不用 ORM，也不用连接池。

另外，`livekit-server`、`lk` 和 `cargo-llvm-cov` 只是开发和部署、测试时用的工具，不进入产品。

## 5. 与仓库文档的冲突
1. **macOS 签名（审定版 §6）**
   - 审定版写的是「electron-builder ad-hoc signs by default」。但 2026-06-02 合并的 [PR #9822](https://github.com/electron-userland/electron-builder/pull/9822) 已经去掉了自动 ad-hoc 回退：没有证书时直接跳过签名。
   - 未签名的 arm64 应用从浏览器下载后会提示「已损坏」，在图形界面里无法绕过（[PR #9007](https://github.com/electron-userland/electron-builder/pull/9007)）。所以必须像 P7 那样显式配置 ad-hoc 签名。
   - 另外，electron-builder 文档说 ad-hoc 签名的应用「只能在构建它的那台机器上运行」，这和 Apple 的「仍要打开」流程看起来矛盾，以 P7 验收第 2 条的实测结果为准。
2. **旧报告 `docs/research/architecture-researcher-report.md`**：里面还写着 coturn、PostgreSQL、断线后保留 ID 30–60 秒、说话指示、Redis、「先通文字再接语音」。这些都和审定版冲突，这份报告应视为已被取代。本方案的顺序是语音先行。
   - 旧报告的「MVP 落地步骤」5 步已按下表并入 P0–P8，作废的部分没有带回：

   | 旧报告步骤 | 并入位置 | 不采纳的部分 |
   |---|---|---|
   | 1 定协议 | P2「协议」一次定全消息格式；ID 规则就是 P2 的校验 | 无 |
   | 2 先通文字 | P3 聊天页和文字广播；P4 SQLite 历史，后加入的人能一直翻到最早一条 | 「先文字后语音」的顺序，本方案语音先行 |
   | 3 接语音 | P1 客户端发布和订阅音频；P2 由 Hub 签发令牌 | 容器化部署 LiveKit；本地改用 `livekit-server --dev`，上云用 systemd（见 P8） |
   | 4 补完善 | 静音见 P1 和 P6；心跳见 P3；SDK 重连见 P6；TLS 下跨网络通话见 P8 验收 4–5 | coturn（由 LiveKit 内置 TURN 承担）、说话指示和 Hub 自动重连（见未做清单） |
   | 5 压测扩容 | P5 本地容量；P8 验收 7 | 多节点、Redis |

3. **Windows ARM64**：审定版 §4 已经去掉这个平台，本方案只做 x64。推断 ARM64 的 Windows 机器可以通过 x64 仿真运行。
4. **额外 UDP 端口**：审定版里这是一个待决项，现已决定（用户）：P8 验收两种端口配置都测。一种只开 TCP 443，走 TURN/TLS；另一种加开 UDP 443 或 7882，让连接改走 UDP。两种都用抓包对比，见 P8 验收第 5 条。不算冲突。

## 6. 未做清单（供用户否决）
| 考虑过但没做 | 原因 |
|---|---|
| 纯 WebRTC P2P 冒烟测试 | 要临时搭信令，最终架构里没有，划不来。如果一定要做，就在同一个页面里放两个 RTCPeerConnection 做回环，约 30 行，测完即删 |
| 多人 Mesh、coturn | 审定版已否决 |
| Hub 自动重连 | 审定版没有要求；要做就得处理「旧连接还占着 ID」的约 60 秒窗口，太复杂 |
| 说话指示、输入中提示、已读、消息编辑/删除/搜索 | 不在需求里 |
| ID 保留、密码认证 | 审定版的设计是加入时检查 ID 是否被占用 |
| 限流 | 熟人圈子使用；只保留单条消息长度上限 |
| 多房间、多节点、Redis | 审定版是单房间、单节点 |
| 前端框架、打包工具、ORM、日志库、配置库 | 页面简单；TS 只用 tsc 编译，SDK 继续用 UMD |
| tsx、ts-node、从 protocol-fixtures 生成类型、typescript-eslint | Node 自带类型擦除已够跑测试，手写类型就够，属于多余依赖 |
| 用 Docker 部署（Hub、LiveKit、Caddy 都不用） | 用户已决定全部用 systemd；单机三个进程，systemd 就够 |
| CI/CD、自动更新、Apple 公证、Windows 代码签名 | 审定版 §6：发给朋友用不强制要求 |
| E2EE | 审定版没采纳 |
| 监控 | 当前规模不需要 |
| **TDD：Vitest 或 Jest** | node:test 已满足需求，属于多余的第三方依赖 |
| **TDD：Playwright Electron 自动化** | 官方标注为实验性，要新增依赖；窗口行为少，手工验收更省事 |
| **TDD：为 LiveKit 建 Room 接口或封装层** | 只有一个调用点，违反防过度设计原则 |
| **TDD：`mock.module` 模块级打桩** | 仍是早期开发状态；用参数注入即可 |
| **TDD：覆盖率一律 100%** | 会催生没有价值的测试；按范围分别设 85% 和 90% |
| **TDD：CI 上自动跑测试、覆盖率上报** | 审定版已排除 CI/CD，本地用 `cargo test` 和 npm scripts 运行 |
| **TDD：变异测试、快照测试、性能基准测试** | 当前规模不需要 |

### 待用户决定
1. ~~SQLite 用哪个库~~ 已被取代：Hub 定为 Rust，SQLite 改用 `rusqlite`（`bundled` 特性）。原先决定的 `better-sqlite3` 不再使用。
2. ~~Windows NSIS 安装包在哪里构建~~ 已决定：在用户自己的 Windows 机器上本地构建，不用 CI，也不在 Mac 上试。
3. ~~是否接受 `livekit-server-sdk` 作为 devDependency~~ 已被取代：Hub 定为 Rust，用官方 `livekit-api` 签令牌，离线交叉验证去掉；真正的验收仍是 P8 用 `lk room join` 确认 LiveKit 接受令牌。
