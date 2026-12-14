# ClipBridge 测试计划（阶段 1）

状态：阶段 0 初步调查见 [feasibility.md](feasibility.md)，设备实验仍待完成；以下是计划，不代表已执行。所有实验使用无敏感内容的固定测试字符串；测试日志不得输出正文。

## 测试环境准备

| 项目 | 检测所需工具/条件 | 状态 |
|---|---|---|
| Mac 构建与测试 | Xcode、macOS SDK | ✅ Xcode 27.x 与 macOS 27.x SDK 可用 |
| Android 构建与模拟测试 | Android Studio、SDK、`adb`、API 37 模拟器 | ✅ 已安装；`Android emulator` 可用 |
| 真机验证 | Android device Android device、Android 16/API 36、USB 调试 | ✅ ADB 已识别并授权 |
| 局域网通信 | Mac 与手机连接同一可信 Wi-Fi | 🟨 本机 TCP 回环已测；双机 Wi-Fi 待验证 |

## 协议与安全

- 单元测试：JSON 版本/字段校验、超过上限拒绝、过期拒绝、重复 ID 只处理一次、错误结构拒绝、未知版本协商失败。
- 身份测试：未配对、撤销设备、错误 proof、重用 nonce、错误证书 pin、证书变化均不能建立可传输会话；合法重连成功。
- 配对测试：二维码限时、原子消费、重放/取消失效；TLS 证书与 QR 指纹不匹配拒绝；双方明确确认后才登记设备；重装后必须重新配对。错误尝试应限速。
- TLS 测试：按方案 B 验证 TLS 1.3、固定服务端公钥、Android 设备签名认证、错误 pin/身份拒绝及 0-RTT 不承载应用数据。TLS exporter 安全码仅在两端输出互操作验证后测试并启用；不使用外部 PSK 或自制密码协议。
- 隐私测试：检查应用日志、Logcat、崩溃诊断及错误界面不含测试正文、正文摘要、二维码秘密或密钥。

## 同步和循环

1. Mac 复制测试文本，Android 收到一次并 ACK；Android 写入后不反向触发 Mac 新消息。
2. Android 点「发送剪贴板」，Mac 仅在 NSPasteboard 写入成功后 ACK；Mac 变化监测不把刚收到的内容回送 Android。
3. 重复投递同一消息 ID，只应用一次；新 ID、相同正文可按摘要时间窗抑制循环，但不可永久丢弃用户再次主动复制同文的操作。
4. 两端近乎同时复制不同文本：Mac 按串行处理顺序分配 revision；后成功写入者覆盖前值并 ACK 对应 revision。重复运行应在事件顺序相同情况下得到相同结果；不依赖墙钟，不承诺合并。
5. ACK 超时、连接断开及重连时确认无正文自动重发；用户必须再次主动发送；重复 ID 返回既有结果且不二次写入。
6. 同步暂停时不传正文；恢复后只同步之后检测到的新变化，不补发暂停期间剪贴板。

## 手动设备矩阵

- macOS：权限首次允许/拒绝/设置中撤销；应用重启、睡眠唤醒；防火墙允许/拒绝；Bonjour 可用/不可用；手工地址；不同 Wi-Fi、访客网络和客户端隔离。
- Android：Android 10+，应用前台、切到后台、进程被杀、重启、锁屏/解锁；复制内容来自不同应用；前台服务通知及用户停止；剪贴板写入时应用前台/后台；Android 13+系统剪贴板提示/敏感标记；Android 15 FGS 超时；Android 17/API 37 本地网络权限授权、拒绝、撤销及 NSD picker 路径。
- 真实 Android 手机 + Mac 完成双向手工验收，并记录型号、系统版本、应用版本、操作步骤和结果，不记录正文。

## 阶段 0 实验进度

已通过：命名临时 pasteboard 的固定标记写入/读回；Mac 本机 TCP 合成消息与 ACK；API 37 模拟器及 Android device Android device（Android 16/API 36）前台读取成功、后台探针返回空。尚未通过或未执行：通用 pasteboard 变化监测、Android 收到文本后的写入体验及 Keystore、双机 Wi-Fi、mDNS、TLS 证书固定与配对。具体环境、风险和待办步骤见 [feasibility.md](feasibility.md)。
