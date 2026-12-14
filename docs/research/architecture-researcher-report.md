# 实时语音聊天软件：架构方案

客户端用 Web 技术加浏览器原生 WebRTC；服务端是轻量的「信令 + 聊天」服务（WebSocket + JSON），语音交给自托管的 LiveKit SFU 转发，coturn 负责 TURN 中继。

来源：架构拆解研究员，2026-12-14（北京时间）

## 结论

文字消息走信令 WebSocket，由服务端落库，这样后加入的用户也能看到全部历史。LiveKit 自带的文本流不保存消息，单靠它满足不了这条需求。Mesh 只适合 4 人以内的原型；需求没给人数上限，所以推荐直接上 SFU。

## 整体架构

```mermaid
flowchart LR
  ui["客户端界面<br/>ID 输入页 → 聊天页（消息框、用户列表、语音控制）"]
  rtc["WebRTC 引擎<br/>采集、Opus 编码、播放"]
  app["信令/聊天服务<br/>ID 校验、会话、在线状态、消息存储、签发令牌"]
  db["消息库<br/>SQLite / PostgreSQL"]
  sfu["LiveKit SFU<br/>转发音频"]
  turn["coturn<br/>STUN/TURN"]
  ui -- "wss：加入、文字、在线状态" --> app
  app -- "读写消息" --> db
  app -- "签发 JWT" --> sfu
  ui --> rtc
  rtc -- "SRTP/UDP 音频" --> sfu
  rtc -. "穿透失败时中继" .-> turn
```

## 加入与聊天流程

```mermaid
sequenceDiagram
  participant u as 客户端
  participant a as 信令/聊天服务
  participant d as 消息库
  participant s as LiveKit SFU
  Note over u: 输入 ID 后点确认；点取消则退出软件
  u->>a: wss 连接 + join{id, room}
  Note over a: 校验 ID 格式和唯一性；被占用时返回 id_taken，退回输入页
  a->>d: 读取历史消息
  a-->>u: joined{在线列表, 历史, LiveKit 令牌}
  u->>s: 凭令牌入房，发布麦克风音轨
  s-->>u: 订阅其他人的音轨
  u->>a: chat{text}
  a->>d: 保存
  a-->>u: 广播 chat{from, text, ts}
```

## 技术选型

| 层面 | 选型 | 说明 |
| --- | --- | --- |
| 信令 | WebSocket (wss) + JSON | 消息类型有 join、chat、user_list、ping；WebRTC 不规定信令协议，由应用自己实现（RFC 8825） |
| 媒体 | WebRTC + Opus | ICE（RFC 8445）加 STUN/TURN（RFC 8656），用 DTLS-SRTP 加密；Opus 是必须实现的编码，码率 6–510 kbps |
| 音视频引擎 | 浏览器原生 WebRTC | 桌面端可套 Electron；原生 App 用 LiveKit SDK 或 libwebrtc |
| 服务器拓扑 | LiveKit SFU（Go，基于 Pion） | Apache-2.0 协议、可自托管，自带房间、JWT 鉴权和说话人检测 |
| 中继 | coturn | 对称 NAT 或防火墙后中继媒体，使用短期凭据 |
| 持久化 | SQLite → PostgreSQL | MVP 用 SQLite，正式环境换 PostgreSQL，按房间加序号查询 |
| 前后端划分 | 前端只管界面和音频 | 后端负责 ID 占用、房间状态、消息存储、令牌签发和 SFU 调度 |

## Mesh 和 SFU 怎么选

按每路 Opus 约 32 kbps 估算

| 人数 | Mesh 每人上/下行 | Mesh 每人连接数 | SFU 每人上行 |
| --- | --- | --- | --- |
| 4 人 | 约 96 kbps | 3 | 约 32 kbps |
| 10 人 | 约 288 kbps | 9 | 约 32 kbps（服务器出站约 2.9 Mbps） |

4 人以内 Mesh 还能用，5 到 6 人以上建议上 SFU。

## 关键模块

| | 模块 | 说明 |
| --- | --- | --- |
| 客户端 | ID 输入页 | 校验格式，点确认进入聊天页，点取消退出 |
| 客户端 | 聊天页与用户列表 | 消息按时间排列，回车发送；用户列表随 user_joined 和 user_left 实时更新，标出正在说话的人 |
| 客户端 | 音频 | 用 getUserMedia 采集，远端音轨绑到 audio 播放；静音即停用本地音轨 |
| 服务端 | 连接与会话 | WebSocket 心跳，把连接映射到用户 ID 和房间 |
| 服务端 | 房间、在线状态与消息 | 成员变化时广播；消息先落库再广播，用户加入时按序号补发历史 |
| 服务端 | ID 唯一性 | 对「房间 + 规范化 ID」做原子占用；要区分 ID 被他人占用和同一个人断线重连 |
| 服务端 | 断线重连 | 按指数退避重连；ID 保留 30–60 秒，重连后补发漏掉的消息 |
| 安全 | TLS、JWT、限流 | 全链路走 https/wss；短期 JWT 由服务端签发，Secret 只放服务端；限制消息长度和频率，转义文本防 XSS |

## MVP 落地步骤

1. **定协议**：WebSocket 消息格式（join/joined/chat/history/user_joined/user_left/error）和 ID 规则
2. **先通文字**：ID 页、聊天页、信令服务和 SQLite，跑通后加入的人能看到全部文字
3. **接语音**：用 Docker 部署单节点 LiveKit，由服务端签发令牌，客户端发布和订阅音频
4. **补完善**：静音、说话指示、心跳、重连和 coturn，在 TLS 环境下测跨网络通话
5. **压测扩容**：按目标人数压测；多节点时引入 Redis

## 可参考的开源项目

- [LiveKit：Go 写的 WebRTC SFU，首选](https://github.com/livekit/livekit)（GitHub）
- [LiveKit JS SDK：浏览器端](https://github.com/livekit/client-sdk-js)（GitHub）
- [mediasoup：Node.js/C++ 的 SFU 库，信令要自己写](https://mediasoup.org/)（mediasoup.org）
- [Janus：C 写的通用 WebRTC 网关](https://janus.conf.meetecho.com/)（meetecho）
- [Jitsi Meet：完整的开源会议系统](https://github.com/jitsi/jitsi-meet)（GitHub）
- [Pion WebRTC：纯 Go 实现，适合自研](https://github.com/pion/webrtc)（GitHub）
- [Galene：轻量的 Go 会议服务器](https://galene.org/)（galene.org）
- [coturn：STUN/TURN 服务器](https://github.com/coturn/coturn)（GitHub）
- [Mumble：经典低延迟语音软件，可参考频道和用户列表设计](https://www.mumble.info/)（mumble.info）
- [simple-peer：P2P 封装，适合 Mesh 原型](https://github.com/feross/simple-peer)（GitHub）

只参考了开源项目和公开文档，没有逆向任何闭源产品，也没写代码。
