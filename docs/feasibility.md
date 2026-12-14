# ClipBridge 可行性验证（阶段 0）

状态：初步调查完成；真实 Android 与局域网设备实验待完成。本文不是客户端实现，也不代表阶段 0 已验收。

日期：2026-12-14  
范围：个人使用的 Android ↔ macOS，同一可信局域网，纯文本，不使用云中继，不保存剪贴板历史。

## 结论

目标可行，但“Android 复制后无操作、后台自动同步”不能作为可靠承诺。建议先验证并实现 Android 用户主动发送、Mac 收到后更新系统剪贴板；Mac → Android 的自动接收和写入需依目标手机、应用前后台状态继续实测。

Mac 的系统 API 和本机 TCP 回环均有初步证据；本轮没有 Android SDK、已连接手机或双机 Wi-Fi 测试，因此尚未验证 mDNS、跨设备 TLS、配对及真实剪贴板行为。

## 环境检查

| 项目 | 检查结果 |
|---|---|
| Mac | Apple Silicon Mac（Apple Apple Silicon，<REDACTED>），macOS 27.x |
| Xcode | Xcode 27.x；`xcodebuild -version` 可用；macOS 27.x SDK 可用 |
| Xcode 模拟器 | `simctl` 无法连接 CoreSimulator 服务；本项目 Android ↔ macOS 阶段不依赖 iOS 模拟器 |
| Android 工具链 | 未发现 Android Studio、Android SDK、`adb`、Android Emulator、Kotlin/Gradle 命令或 Android SDK 环境变量；`java` 命令提示没有 Java Runtime |
| Android 手机 | 用户有一台手机；本轮未连接到 Mac，型号和 Android 版本未知 |
| 同一 Wi-Fi | 本轮无法确认；系统未能读取当前 Wi-Fi 状态 |

## 最小实验

### macOS 剪贴板 API

- 官方 API 提供 `NSPasteboard.changeCount`，系统通用剪贴板内容变化会更新该计数，可用来发现粘贴板所有权变化。[Apple：NSPasteboard.changeCount](https://developer.apple.com/documentation/appkit/nspasteboard/changecount)
- 本机 Swift 实验在唯一命名的临时 pasteboard 上成功写入、读回固定合成标记，随后清除并释放该临时对象；未读取或改动用户日常剪贴板。
- 该临时对象的 `changeCount` 在写入前后均为 1，所以本实验**没有验证通用剪贴板的变化监测**。下一步需用用户主动复制的合成标记，在只观察通用 pasteboard 计数、不读取正文的条件下验证；或由用户手动执行并报告结果。

### 本机 TCP

- 首次在受限沙箱运行 `localhost` 本机回环测试时，系统返回 `Operation not permitted`。
- 获准在受控环境重跑后，本机 TCP 收发固定合成消息和 ACK 成功。
- 这只证明 Mac 本机 loopback TCP 可用；不证明 Wi-Fi 跨设备通信、Bonjour/mDNS、TLS 或配对。

### Android 剪贴板与后台限制

- Android 官方说明：Android 10（API 29）及以上限制后台应用读取前台应用剪贴板内容；因此应把 Android 打开应用后主动点按发送作为可靠基线。[Android：安全处理剪贴板](https://developer.android.com/privacy-and-security/risks/secure-clipboard-handling)
- 本轮没有 Android SDK/模拟器，也没有连接手机，未执行 `ClipboardManager` 前台/后台实验。Android 收到文本后写入系统剪贴板时的实际用户提示与前后台行为仍待目标手机验证。

### 局域网发现与权限

- Apple 的 Bonjour 注册、浏览和解析需要本地网络授权；应用须声明本地网络用途和 Bonjour 服务类型。[Apple：本地网络隐私说明](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy)
- Android 17（API 37）起，目标 API 37 的应用进行本地网络 TCP/UDP 通信通常需要 `ACCESS_LOCAL_NETWORK`；`NsdManager` 的系统服务选择器可让用户选择一个 mDNS 服务，避免广泛扫描权限。[Android：本地网络权限](https://developer.android.com/privacy-and-security/local-network-permission)
- 本轮没有在 Mac 与 Android 之间发布/发现服务或建立连接。家用路由器的访客网络和客户端隔离也尚未验证。

## 风险与建议

| 风险 | 等级 | 结论与处理 |
|---|---|---|
| Android 后台自动读取剪贴板 | 高 | 系统限制明确；以用户主动打开应用并点击“发送剪贴板”为首版可靠流程，不做隐蔽监听 |
| Android 后台接收/写入体验 | 中高 | 进程存活、通知和系统剪贴板行为尚未在目标手机实测；先以 Android 前台接收作为验收基线 |
| mDNS 与局域网可达性 | 中高 | Apple/Android 都有本地网络权限要求；访客网络、路由器隔离和 API 37 授权路径待真机验证；保留手动地址作为发现失败的备选 |
| TLS、设备身份和配对互操作 | 高 | ADR 与安全设计草案倾向证书 TLS + QR 公钥指纹固定 + Android 设备签名；架构草案仍保留外部 PSK 表述，阶段 1 审核时必须统一。仍需实测 TLS 1.3、错误 pin 拒绝、P-256 签名和撤销。exporter 安全码只有在两端验证一致后才可采用；不自制密码协议 |
| 剪贴板监听与循环同步 | 中 | `changeCount` 是可用的变化信号，但通用 pasteboard 监听、接收后抑制回传仍需合成文本实验 |

## 完成阶段 0 还需的验证

1. 安装 Android Studio，并通过 SDK Manager 安装 Android SDK、Platform Tools/`adb`、Build Tools 和 API 37 Android Emulator；API 37 可覆盖 API 31+ 的 TLS exporter 接口，也能验证当前本地网络权限路径。
2. 用 USB 数据线连接 Android 手机，开启 USB 调试并确认授权；记录手机型号和 Android 版本。
3. 在 Mac 与手机接入同一可信 Wi-Fi 后，使用合成测试值验证双向 TCP/TLS、Bonjour/mDNS 发现及错误凭证拒绝；再检查访客网络或客户端隔离（可选）。
4. 以合成文本验证 Mac 通用 pasteboard 的变化计数和写入；Android 前台读取、后台读取受限表现及前台/后台写入提示。测试不记录剪贴板正文。
5. 完成方案 B 的 TLS 证书 pin、Android P-256 签名/挑战、重放拒绝和撤销实验；exporter 安全码保持可选。

完成以上双机、系统剪贴板和认证实验后，再汇总阶段 0 验收结论，并交用户审核技术路线；此前不进入客户端开发。
