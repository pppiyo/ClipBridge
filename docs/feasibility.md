# ClipBridge 可行性验证（阶段 0）

状态：初步调查及剪贴板探针完成；Android 原生 NSD 已发现 Mac 发布的测试服务。双向连接与安全互操作实验待完成。本文不是客户端实现，也不代表阶段 0 已验收。

日期：2026-12-14  
范围：个人使用的 Android ↔ macOS，同一可信局域网，纯文本，不使用云中继，不保存剪贴板历史。

## 结论

目标可行，但“Android 复制后无操作、后台自动同步”不能作为可靠承诺。建议先验证并实现 Android 用户主动发送、Mac 收到后更新系统剪贴板；Mac → Android 的自动接收和写入需依目标手机、应用前后台状态继续实测。

Mac 的系统 API、本机 TCP 回环及通用剪贴板变化计数和合成文本读写均有初步验证。Android 浏览器到 Mac 临时服务的单向局域网 TCP 已通过；实体 Android 设备上的原生 `NsdManager` 探针发现并解析了 Mac 发布的测试服务，随后通过该服务建立 TCP 连接并完成固定请求/响应。API 37 模拟器与实体 Android 设备（Android 16/API 36）都验证了前台可读、回到主屏幕后后台检查为空；尚未验证 TLS、配对和真实剪贴板同步。

## 环境检查

| 项目 | 检查结果 |
|---|---|
| Mac | Apple Silicon Mac，macOS 27.x |
| Xcode | Xcode 27.x；`xcodebuild -version` 可用；macOS 27.x SDK 可用 |
| Xcode 模拟器 | `simctl` 无法连接 CoreSimulator 服务；本项目 Android ↔ macOS 阶段不依赖 iOS 模拟器 |
| Android 工具链 | Android Studio、API 37 SDK/系统映像、Build Tools 36.0.0 和 ADB 37.0.3 已安装；Studio 自带 Java Runtime |
| Android 模拟器 | `Medium_Phone_API_37.0` 已启动，ADB 识别为 `Android emulator`；Android 17/API 37 |
| Android 手机 | 实体 Android 设备、Android 16/API 36；ADB 已识别并获授权 |
| 同一 Wi-Fi | 用户确认 Mac 与 Android 手机接入同一 Wi-Fi；单向 TCP 探针成功 |

## 最小实验

### macOS 剪贴板 API

- 官方 API 提供 `NSPasteboard.changeCount`，系统通用剪贴板内容变化会更新该计数，可用来发现粘贴板所有权变化。[Apple：NSPasteboard.changeCount](https://developer.apple.com/documentation/appkit/nspasteboard/changecount)
- 本机 Swift 实验在唯一命名的临时 pasteboard 上成功写入、读回固定合成标记，随后清除并释放该临时对象；未读取或改动用户日常剪贴板。
- 该临时对象的 `changeCount` 在写入前后均为 1，所以本实验没有验证通用剪贴板的变化监测。
- 后续由用户在自己的 Terminal 中运行只比较 `NSPasteboard.general.changeCount` 的探针；复制合成标记后返回 `CHANGE_DETECTED`。探针没有读取或输出剪贴板正文。这验证了当前 Mac 用户会话中的变化计数信号，但没有验证 App 生命周期中的持续监测、通用剪贴板正文读取或写入。
- 用户随后在自己的 Terminal 中运行 `NSPasteboard.general` 合成文本写入/读回探针，结果为 `write_succeeded=true`、`readback_matches=true`。命令只输出布尔结果，没有输出正文；这验证了通用 pasteboard 的单次文本写入与读回，不代表 App 持续监测或双设备同步已经完成。

### 本机 TCP

- 首次在受限沙箱运行 `localhost` 本机回环测试时，系统返回 `Operation not permitted`。
- 获准在受控环境重跑后，本机 TCP 收发固定合成消息和 ACK 成功。
- 这只证明 Mac 本机 loopback TCP 可用；不证明 Wi-Fi 跨设备通信、Bonjour/mDNS、TLS 或配对。

### 跨设备 TCP

- 在用户确认 Mac 与 Android 手机接入同一 Wi-Fi 后，Android 浏览器访问 Mac 上限时启动的临时 HTTP 探针，页面返回固定成功标记。
- 结果：Android → Mac 的基本局域网 TCP 可达。测试未使用 ADB 传输正文，没有读取剪贴板，也没有记录本地 IP 或访问地址。
- 这不验证 Mac → Android、Bonjour/mDNS、TLS、证书固定、配对或应用协议。探针结束后临时服务关闭。

### Android 剪贴板与后台限制

- Android 官方说明：Android 10（API 29）及以上限制后台应用读取前台应用剪贴板内容；因此应把 Android 打开应用后主动点按发送作为可靠基线。[Android：安全处理剪贴板](https://developer.android.com/privacy-and-security/risks/secure-clipboard-handling)
- 在 API 37 模拟器上运行一次性探针（target API 37，无网络权限）：用户操作按钮写入固定合成标记，前台读取状态为 `readable`、字符数 35；安排一次读取并立即回到主屏幕后，状态为 `empty`、字符数 0。探针只在本地保存这两个元数据，不显示或保存正文。
- 该结果验证了本模拟器中前台主动读取可用、后台不能作为可靠读取路径；没有验证实体手机、不同来源应用、后台写入体验或其他厂商行为。
- 在实体 Android 设备（Android 16/API 36）运行一次性探针：用户先复制固定合成标记并确认后，前台读取为 `readable`、长度 34、与标记匹配；安排一次读取并回到主屏幕 12 秒后，结果为 `empty`、长度 0。探针只显示/保存状态、长度和匹配布尔值，不显示或保存正文；完成后已卸载。
- 该结果是这台设备当前系统版本下的实测，不代表所有 Android 设备、剪贴板来源应用或后台生命周期都完全相同。

### 局域网发现与权限

- Apple 的 Bonjour 注册、浏览和解析需要本地网络授权；应用须声明本地网络用途和 Bonjour 服务类型。[Apple：本地网络隐私说明](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy)
- Android 17（API 37）起，目标 API 37 的应用进行本地网络 TCP/UDP 通信通常需要 `ACCESS_LOCAL_NETWORK`；`NsdManager` 的系统服务选择器可让用户选择一个 mDNS 服务，避免广泛扫描权限。[Android：本地网络权限](https://developer.android.com/privacy-and-security/local-network-permission)
- 目标手机是 Android 16（API 36 代际）；Android 17 的强制授权行为不能直接代表该手机。Android 16 的本地网络 opt-in 测试路径已被新版官方说明标为过渡方案，仍需在实体设备上实测其实际系统行为。
- Mac 使用系统 DNS-SD 工具成功发布了临时测试服务；实体 Android 设备上的原生 `NsdManager` 探针发现并解析服务，随后在解析出的地址和端口上连接临时 TCP 监听器，收发固定测试标记与确认。结果验证了当前同一 Wi-Fi 下的服务发现、服务解析及 Android 发起连接后的双向 TCP 数据流；未验证 TLS 或应用协议。先前 `.local` 主机名解析探针失败，因此不能据此声称 Android 通用 `.local` 解析可用。访客网络和客户端隔离行为也未单独验证。

## 风险与建议

| 风险 | 等级 | 结论与处理 |
|---|---|---|
| Android 后台自动读取剪贴板 | 高 | 官方限制与 API 37 模拟器、实体 Android 16 设备实测均显示后台检查为空；以用户主动打开应用并点击“发送剪贴板”为首版可靠流程，不做隐蔽监听 |
| Android 后台接收/写入体验 | 中高 | 进程存活、通知和系统剪贴板行为尚未在目标手机实测；先以 Android 前台接收作为验收基线 |
| mDNS 与局域网可达性 | 低至中 | Android → Mac 的基本 TCP、当前网络下 Bonjour/mDNS 发现与服务解析、Android 发起的 TCP 请求/响应已实测；TLS、访客网络隔离和 API 37 授权路径待验证；保留手动地址作为发现失败的备选 |
| TLS、设备身份和配对互操作 | 高 | ADR 与安全设计草案倾向证书 TLS + QR 公钥指纹固定 + Android 设备签名；架构草案仍保留外部 PSK 表述，阶段 1 审核时必须统一。仍需实测 TLS 1.3、错误 pin 拒绝、P-256 签名和撤销。exporter 安全码只有在两端验证一致后才可采用；不自制密码协议 |
| 剪贴板监听与循环同步 | 中 | 通用 pasteboard 的变化计数及单次合成文本读写已验证；App 中的持续监测、接收后抑制回传仍待实验 |

## 完成阶段 0 还需的验证

1. 使用合成测试值验证 TLS、错误凭证拒绝及应用层通信；Bonjour/mDNS 发现、服务解析和 Android 发起的 TCP 请求/响应已由临时探针验证。访客网络或客户端隔离检查为可选项。
2. 在实体 Android 设备上验证收到文本后的前台/后台写入提示，并在应用集成测试中验证持续监测与循环抑制。Mac 通用 pasteboard 的单次合成读写、变化计数及 Android 前台/后台读取限制已有初步验证。测试不记录剪贴板正文。
3. 完成 TLS 证书 pin、Android P-256 签名/挑战、重放拒绝和撤销实验；exporter 安全码保持可选。

完成以上双机、系统剪贴板和认证实验后，再汇总阶段 0 验收结论，并交用户审核技术路线；此前不进入客户端开发。
