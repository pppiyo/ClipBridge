# ClipBridge 方案 B 密码学验证计划（阶段 1.3）

状态：计划执行中；真机临时探针已验证 TLS 1.3、正确/错误 SPKI pin、Android Keystore P-256 挑战签名由 Mac 验证、新 challenge 下的旧签名重放拒绝、撤销后和服务重启后的重连拒绝，以及活动 TLS 会话撤销后立即断开。完整 QR 配对、exporter 与应用协议测试仍未完成。仅使用虚构测试数据，不读取系统剪贴板。

## 推荐架构

Mac 作为 TLS 1.3 服务端，证书/私钥用于服务器身份；Android 首次配对扫描 QR 后，以 QR 中的 SPKI SHA-256 指纹固定并验证 Mac 公钥，后续连接继续 pin 同一公钥。Android 用 Keystore 中的 P-256 ECDSA 私钥签署 Mac 发出的新鲜 challenge，Mac 以配对期间登记的 Android 公钥验证签名，并检查撤销表。TLS 加密传输并认证服务器，应用层签名认证 Android 客户端。

建议不实现 TLS 双向客户端证书（mTLS）。mTLS 是成熟标准且可行，但 Android 客户端证书签发/安装、KeyStore `PrivateKeyEntry` 生命周期、服务端信任库更新和撤销处理更复杂。方案 B 的应用层签名身份与现有协议消息及 Mac 权威配对表更直接，且便于明确拒绝未配对/已撤销设备。若将来改 mTLS，仍需保留 QR pin 或等价首次信任绑定及撤销测试。

### API 与支持等级

| 项目 | 推荐 API | 官方资料能确认 | 尚未确认 |
|---|---|---|---|
| Mac TLS 1.3 server | macOS Network.framework `NWListener` + `NWProtocolTLS.Options` / `sec_protocol_options_set_min_tls_protocol_version`，设置 TLS 1.3 上下限 | Apple TN3151 说 Network.framework 2019 年加入 TLS 1.3；Apple 有 TLS listener / identity 示例 | 当前 macOS 27.x 的 TLS 1.3 server 实际协商、WebSocket 栈组合和证书 pin callback；见 [阶段 0 报告](feasibility.md) |
| Mac 证书私钥 | `SecKey`/`SecIdentity` 保存 Keychain；以证书公钥作为服务身份；Secure Enclave 可用时生成 P-256 signing key | Apple 文档支持 Keychain identity 和 Secure Enclave P-256 签名；不是所有 Mac 都有 Secure Enclave | 当前机器是否支持硬件保护；Network.framework listener 对 Keychain identity 的具体配置和生命周期 |
| Android TLS 客户端 | `SSLContext` / `SSLSocket`，强制 `TLSv1.3`；在标准 trust validation 中核对二维码固定公钥（不能接受全部证书） | Android `SSLSocket` 文档列明 API 29+ TLS 1.3 | Android 版本/厂商 TLS provider 实际协商，证书 pin 实际回调/实现 |
| Android 设备签名 | `KeyPairGenerator` provider `AndroidKeyStore` + `KeyGenParameterSpec`，EC `secp256r1`，`Signature` `SHA256withECDSA` | Android 官方 KeyGenParameterSpec 给出 P-256 ECDSA 完整生成/签名示例；私钥材料不可读出 | 目标设备是否硬件保护；跨平台 ECDSA 签名编码（DER）与 Mac Security 验签的互通 |
| Mac 验证设备签名 | Security `SecKeyVerifySignature` 或 CryptoKit `P256.Signing.PublicKey` | Apple CryptoKit/Security 支持 P-256 ECDSA | 对 Android 产出的标准 SubjectPublicKeyInfo 与 DER 签名完成端到端验证 |
| Challenge 防重放 | CSPRNG 32-byte nonce；绑定 deviceId、连接随机 sessionId、协议域标签；Mac 单次消费并短时缓存；TLS 会话内发送 | 通用随机数/签名机制由平台提供 | 全流程时序、并发及重连攻击测试 |
| TLS exporter/安全码 | Android API 31+ `SSLSockets.exportKeyingMaterial`；Apple `sec_protocol_metadata_create_secret[_with_context]` | 两侧均有 exporter 类 API 文档 | 本轮没有证据证明两端 TLS 1.3 exporter label/context 语义和输出能直接互操作 |

## 认证和挑战规则

TLS 完成且 Android 验证服务端公钥固定后，Mac 发出 32-byte 新鲜随机 challenge，另带 `deviceId`、随机 `sessionId`、协议版本及一次性 challenge ID。Android 用已配对 Keystore 私钥对规范编码的挑战结构签名（P-256 ECDSA with SHA-256）；Mac 根据配对表中公钥验证。签名输入必须有固定字段顺序/规范序列化和域分离标签，例如协议版本及用途标识，不可含有剪贴板正文。

Mac challenge ID 标记为单次使用，认证通过或失败后消费；至少在会话存活期不接受重放。challenge 超时建议 30 秒。超时、已消费 ID、旧 sessionId、未知 deviceId、撤销 deviceId、错误签名或签名公钥变化均关闭认证流程且不发送/接收剪贴板数据。随机 nonce 为主要重放防护；时间戳只作过期辅助，不作为唯一保护。失败日志只记错误类别和设备 ID 的非秘密形式。

配对完成后 Mac 权威表保存 Android deviceId、公钥、配对状态和撤销状态。撤销时先将身份置为拒绝，再关闭活动连接；下一次连接即使签名正确也因撤销状态失败。测试中重启服务后仍应拒绝该设备。

## 六位安全码评估

安全码不是保密或认证凭证，不输入任何密钥派生或加密计算。它的价值仅是帮助用户发现两块屏幕连到不同配对会话。二维码已通过摄像头带外带入 Mac 公钥指纹，TLS 又验证固定公钥，且用户需在双方确认；所以安全码可作为增强 UX，但不是基础安全成立的必要条件。

只有当两端已验证同一 TLS exporter 输出时才显示六位码：TLS 完成后使用固定的实验/产品 exporter label、同一规范 context（包括协议版本和 pairingId）及固定长度，双方各自导出，再按明确的用户可读映射生成验证码。映射只为展示，不能由六位码反推或生成密钥。RFC 8844 讨论 exporter channel binding，但不替应用定义任意六位码协议；不要把未注册/未审查的 label 宣称为标准认证。

如果 exporter API 无法互通，首版安全流程应**不显示伪造的“相同安全码”**：只用已验证的二维码公钥指纹、TLS 证书校验、Mac 显示 Android 设备请求、Android 显示 Mac 身份、双方明确确认。若认为缺少短码的 MITM 检测不能接受，则停止进入客户端阶段，选择一个两端都支持的成熟 TLS 库并重新验证 exporter；不要自行散列 TLS transcript，也不要用二维码六位短码替代高熵秘密。

## 环境准备

### 现在必须安装

阶段 0 所需 Android Studio、Android SDK、Platform Tools/`adb`、Build Tools 和 API 37 Emulator 已安装；模拟器剪贴板探针结果见 [阶段 0 报告](feasibility.md)。

### Mac 客户端与 TLS 互操作实验

- 当前已检测到完整 Xcode 27.x 与 macOS 27.x SDK；尚未执行 Network.framework TLS listener/pinning 实验。完整当前环境记录见 [阶段 0 报告](feasibility.md)。
- 本机 TCP 回环在受控环境下已用合成消息验证；这不能替代 Network.framework TLS 1.3、证书固定或 Android 互操作测试。
- OpenSSL 可用于独立参考实验和生成临时测试证书，但不是方案 B 客户端的必需依赖。不要把 OpenSSL 测试等同于 Apple Network.framework 实测。

### 进入 Android 开发时

- Android Studio 的 SDK Manager 已提供 API 37 平台、Build Tools 36.0.0、Platform Tools 和 API 37 Emulator；后续互操作还需实体手机。
- Kotlin/Gradle 使用 Android Studio 项目模板所配套的版本；不必单独先安装全局 Gradle 或 Kotlin。
- 建议 API 37 Android Emulator 覆盖 TLS exporter 与 Android 17 本地网络权限路径；至少一台真机用于厂商 Keystore/硬件保护验证。Android TLS 1.3 最低 API 29，exporter 接口从 API 31 起可用。

## A–G 最小互操作实验

所有实验在独立临时工程/目录中执行，仅用随机临时证书、随机测试密钥和标注为虚构的字符串；不复用应用密钥，不读写系统剪贴板，不上传日志/测试材料。测试结束删除临时私钥及设备配对记录。A–F 可先用 Android Emulator；G 的 Keystore 逻辑可在模拟器测功能，但硬件安全性质需真机。

### 实验 A：Mac TLS 1.3 服务端与证书

- **前置条件：** 完整 Xcode、macOS SDK；本机允许的 loopback 测试环境。OpenSSL 3.3.1 仅供生成临时证书（不用于替代 Network.framework）。
- **执行方法：** 在临时实验工程生成随机 P-256 自签服务端证书，SAN 使用本机测试主机名；Swift/Network.framework `NWListener` 加载测试 identity，设 TLS 最低和最高版本均为 TLS 1.3。查看协商出的 TLS 版本和临时证书 SPKI SHA-256。
- **成功标准：** listener 成功启动；检查实际连接的 TLS negotiated version 为 TLS 1.3；服务端身份私钥没有写入项目或日志。
- **失败时可能原因：** Xcode/SDK 不完整，Network TLS identity 配置错误，证书/SAN 格式错，系统版本不支持配置项，沙箱/防火墙禁用 loopback。
- **真实手机：** 否；服务端本机实验可完成。
- **模拟器：** Android 模拟器可作为后续连接客户端；A 本身不依赖模拟器。

### 实验 B：Android TLS 1.3 客户端验证固定公钥

- **前置条件：** A 通过；Android API 29+ 模拟器/设备，`adb`；将 A 的测试 SPKI 指纹作为实验配置，不关闭系统/应用证书校验。
- **执行方法：** Android `SSLContext`/`SSLSocket` 连接 listener，显式启用 TLS 1.3；正常 trust validation 后比较服务端 SPKI SHA-256 与预置 QR 模拟指纹。另以错误指纹连接。
- **成功标准：** 正确指纹连接且记录 TLS 1.3；错误指纹在应用数据前失败。
- **失败原因：** 证书/SAN/信任配置、socket TLS provider、指纹取错（证书 DER 与 SPKI 混淆）、API 版本或网络限制。
- **真实手机：** 基础握手否；最终需至少一台 Android 真机确认厂商 provider。
- **模拟器：** 可验证应用逻辑和基本互通。

### 实验 C：双向测试数据与确认

- **前置条件：** A、B 通过；固定测试值如 `clipbridge-test-42`，绝不读系统剪贴板。
- **执行方法：** TLS 连接上用独立 framing/测试 WebSocket client 发送固定字符串；Android 原样返回 `ACK:clipbridge-test-42`。TLS 流量只在本机实验端点之间。
- **成功标准：** 两端收到完全相同固定数据并确认；协议日志只输出长度/状态，不输出 payload（测试控制台若不得不展示固定虚构值，应明确它不是用户数据）。
- **失败原因：** framing/WebSocket 不匹配、TLS 握手后 socket 生命周期、消息长度或网络问题。
- **真实手机：** 否。
- **模拟器：** 可以；用于端到端 API 通信。

### 实验 D：Android Keystore P-256 签名挑战

- **前置条件：** Android Studio/SDK、API 23+（建议 API 31+）；临时应用 ID；随机临时 challenge。
- **执行方法：** Android Keystore 用 `KeyPairGenerator`/`KeyGenParameterSpec` 生成 `secp256r1` signing key；`Signature.getInstance("SHA256withECDSA")` 签名 32-byte 随机挑战及固定域分离/身份字段；导出公钥和签名到本机实验通道。
- **成功标准：** 私钥不可导出；签名可由标准 P-256 验签实现验证；保存公钥格式为可解析 SPKI，签名格式记录为 DER 或明确的标准编码。
- **失败原因：** API/provider/设备实现不支持参数，测试序列化不一致，权限/KeyStore 状态错误。
- **真实手机：** 算法功能不必需；硬件 backed/StrongBox 状态必须真机核验。
- **模拟器：** 可以测功能，不可证明硬件保护。

### 实验 E：Mac 验证 Android 签名

- **前置条件：** D 产生的临时 SPKI、公钥与签名；完整 Xcode/Security/CryptoKit。
- **执行方法：** Mac 使用 `SecKeyVerifySignature` 或 CryptoKit P-256 ECDSA 验签；输入严格相同 challenge 编码。
- **成功标准：** 原始签名成功；跨端传输/解析不改变字节语义。
- **失败原因：** DER 与 raw 签名格式不匹配、摘要被重复/漏算、SPKI 解析或字节编码不一致。
- **真实手机：** 否，D 可先由模拟器生成。
- **模拟器：** 可生成输入；Mac 独立验签。

### 实验 F：错误身份和过期 challenge 拒绝

- **前置条件：** A–E 通过；临时正确/错误证书、签名、公钥及过期挑战样本。
- **执行方法：** 逐项尝试错误服务端 pin、过期/已用 nonce、修改一位签名、使用不匹配公钥、旧 sessionId、未知设备 ID。确认失败发生在接受任何同步消息之前。
- **成功标准：** 每类负向用例都失败关闭；无凭证绕过、无进入已认证态，不输出 payload。
- **失败原因：** 验证回调未执行、错误路径宽松处理、nonce 缓存丢失、测试误把握手失败和应用认证失败混为一类。
- **真实手机：** 否，应用逻辑可模拟器测；最终仍需真机回归。
- **模拟器：** 可以。

### 实验 G：撤销后拒绝原设备

阶段 0 临时真机实验已验证：Mac 登记 Android 测试公钥后撤销，再连接返回 `REVOKED_DEVICE`；停止并重启 Swift/Network.framework TLS 1.3 服务后，同一设备仍被拒绝。另在已认证的活动 TLS 会话期间触发撤销，用户确认 Mac 关闭会话且手机探针报告收到撤销事件、连接关闭。完整重新配对流程仍未验证。

- **前置条件：** E/F 通过；Mac 测试授权表有一台临时 Android 公钥登记；可重启 Mac server。
- **执行方法：** Android 正常认证；Mac 撤销该 deviceId、关闭已连接会话、持久化撤销状态；同一 Android 随即重连，再重启 Mac 服务后重连。
- **成功标准：** 现有会话立即断开；两次重连均在剪贴板消息前被 `REVOKED_DEVICE` 拒绝；重新配对生成新身份/授权后才可连接。
- **失败原因：** 撤销只在 UI 删除、服务端缓存未更新、活动连接未关、撤销表未持久化或只按可伪造设备名检查。
- **真实手机：** 否，撤销逻辑可模拟器验证；用户体验和 KeyStore 持久性建议真机复验。
- **模拟器：** 可以测逻辑；不可证明厂商设备安全属性。

## 阶段 2 进入条件

阶段 2 的 Mac 最小客户端开发开始前，至少完成 A、B、C、F 的本机/模拟器测试，并明确验证 TLS 版本、公钥 pin 错误拒绝和双向数据交换。Android 客户端阶段开始前完成 D、E、F、G（D/G 含真机 Keystore 属性检查）。TLS exporter/六位安全码是可选项；只有两端导出值互操作验证通过才可采用，否则不显示安全码。任何失败都回到方案/技术验证，不通过关闭验证、接受任意证书或自制密码算法来“修通”。
