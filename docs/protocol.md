# ClipBridge 消息协议（阶段 1.1）

状态：审核稿。协议 v1，JSON UTF-8 WebSocket 帧，强制 TLS 1.3；认证细节见 [security.md](security.md)。TLS 0-RTT 禁止承载应用数据。

## 角色与通用字段

Mac 是唯一剪贴板状态协调者和当前值写入仲裁者；Android 是发送方/接收方。`messageId` 为随机唯一业务消息 ID，用于幂等处理；`senderDeviceId` 标识直接发送方并须与认证身份一致；`originDeviceId` 保留剪贴板最初来源，禁止回送来源；`sessionId` 每次认证连接随机生成，防止跨连接消息混用；`sentAt`、`expiresAt` 是过期检查提示，不代替认证。Mac 对每个新消息串行处理，并按成功处理顺序更新当前文本。

## 连接握手

先完成 TLS 1.3（Mac 服务器指纹已固定/配对阶段核对 QR 指纹），然后以新鲜 challenge、TLS exporter 连接绑定值和已登记设备签名密钥完成应用层双向认证。握手成功后双方生成新的 `sessionId`。仅认证设备可发送业务消息。示例省略签名编码细节，规范字段顺序由客户端实现前冻结。

```json
{"v":1,"type":"hello","messageId":"随机ID","senderDeviceId":"android-ID","clientNonce":"随机值","supportedVersions":[1]}
{"v":1,"type":"challenge","messageId":"随机ID","senderDeviceId":"mac-ID","serverNonce":"随机值","sessionId":"本次会话ID"}
{"v":1,"type":"authenticate","messageId":"随机ID","senderDeviceId":"android-ID","sessionId":"本次会话ID","signature":"设备密钥签名"}
{"v":1,"type":"auth.ok","messageId":"随机ID","senderDeviceId":"mac-ID","sessionId":"本次会话ID","signature":"Mac密钥签名"}
```

## 剪贴板消息与确认

```json
{"v":1,"type":"clipboard.text","messageId":"随机ID","senderDeviceId":"android-ID","originDeviceId":"android-ID","sessionId":"本次会话ID","sentAt":1795500000100,"expiresAt":1795500060100,"text":"仅作格式示例"}
{"v":1,"type":"ack","messageId":"随机ID","senderDeviceId":"mac-ID","sessionId":"本次会话ID","status":"applied","currentRevision":42}
```

Mac 先验证授权、有效期、帧/文本大小、ID 去重和来源，再尝试写入 NSPasteboard。仅写入成功后回 `status=applied` 并增加单调递增的 `currentRevision`；失败回 error，不 ACK 为成功。建议最大 UTF-8 正文 256 KiB，具体需实现验证。ACK 表示本地系统剪贴板写入成功，不表示用户已粘贴。

Mac 监测到新本机文本时发送 `clipboard.text`，Android 成功写入后 ACK。同步写入产生的剪贴板变化带有内部抑制标记：确认当前值与刚写入值相同则不发回；不得依赖仅靠正文摘要永久丢弃用户以后主动复制相同文本。

## 状态、错误和冲突

```json
{"v":1,"type":"sync.state","messageId":"随机ID","senderDeviceId":"mac-ID","sessionId":"本次会话ID","enabled":true,"reason":"user_enabled"}
{"v":1,"type":"error","messageId":"随机ID","senderDeviceId":"mac-ID","sessionId":"本次会话ID","code":"MESSAGE_EXPIRED","retryable":false}
{"v":1,"type":"ping","messageId":"随机ID","senderDeviceId":"android-ID","sessionId":"本次会话ID"}
{"v":1,"type":"pong","messageId":"随机ID","senderDeviceId":"mac-ID","sessionId":"本次会话ID"}
```

冲突规则：Mac 按 WebSocket 接收/串行处理顺序作为确定性顺序，不依赖两端墙钟；后一个有效且成功写入的更新覆盖前一个，ACK 回报 revision。几乎同时的两条消息仍会获得稳定的实际处理顺序；不承诺用户意图合并或跨端因果排序。采用协调者合理，因为 Mac 是稳定服务端及目标粘贴板，避免双方独立仲裁；代价是 Mac 离线时无法协调 Android→Mac。

消息确认超时建议 5 秒。超时/断线后**不重发正文**；客户端不持久化未确认正文队列。用户若仍要发送，可重新打开 Android 并主动点击。重复到达的 ID 在去重期内不再次写入，但返回先前结果（如可用）。

去重记录只保存 `messageId`、来源、sessionId、处理结果和 revision 元数据，不存正文/正文哈希；存活 10 分钟或最多 1024 条，先到者淘汰。短有效期建议 60 秒，允许 2 分钟时钟偏差；sessionId 限定当前连接，TLS 保护传输序列。撤销设备立即关闭会话。

错误码至少含 `UNPAIRED_DEVICE`、`REVOKED_DEVICE`、`AUTH_FAILED`、`UNSUPPORTED_VERSION`、`MESSAGE_EXPIRED`、`MESSAGE_TOO_LARGE`、`SYNC_PAUSED`、`CLIPBOARD_WRITE_FAILED`、`BUSY`。正文不进入错误信息。暂停后不接受或发送正文；重连不补发暂停期间内容。
