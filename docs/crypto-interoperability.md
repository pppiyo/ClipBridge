# ClipBridge 跨平台 TLS 与密码学互操作调查（阶段 1.2）

- 日期：2026-11-24
- 状态：官方 API 调查及一项实体 Android 真机最小互操作实验完成；TLS 1.3、SPKI pin 正反例与 P-256 挑战签名验证通过。完整 QR 配对、exporter、重放/撤销及应用协议仍未验证。
- 范围：仅临时测试参数；未访问系统剪贴板、未使用长期密钥、未安装依赖。

## 结论摘要

**推荐方案 B：标准 TLS 1.3 证书认证 + 配对二维码带外绑定 Mac 公钥指纹 + Android 长期设备签名认证。** Mac 使用 Apple Network.framework/Security；Android 使用平台 `SSLSocket`/`SSLContext`（或其上成熟 WebSocket 库）及 Android Keystore。TLS 验证服务器身份；Android 在 TLS 建立后以登记的设备签名密钥签署新鲜挑战和 TLS exporter 连接绑定值，Mac 校验其身份。二维码只在首次配对绑定 Mac 的 SPKI SHA-256 指纹并传递短时一次性配对秘密；不作为长期认证 token。

理由：Apple 官方技术说明明确写明 Network.framework 的 TLS-PSK 不支持 TLS 1.3；Android 平台文档明确有 TLS exporter API，但没有找到 Android 公共 `SSLSocket` API 配置 TLS 1.3 外部 PSK 的官方接口。方案 A 因此不能用两端原生 TLS 栈实现。方案 B 所需证书 TLS、公钥固定、TLS exporter 和设备签名在官方 API 层可用，但仍需跨平台实验验证。若 exporter 无法统一，应使用标准 TLS transcript 绑定机制的成熟库，或取消 exporter 依赖，改由配对时二维码指纹与 TLS 握手身份完成绑定；不可自己拼密码协议。

## 方案比较

| 方案 | macOS | Android | PSK / exporter | Android 客户端认证 | 首次信任与风险 |
|---|---|---|---|---|---|
| A. TLS 1.3 外部 PSK+(EC)DHE + exporter | Network.framework 暴露 PSK options/selection callback，但 Apple TN3213 明确说其 TLS-PSK 不支持 TLS 1.3；可考虑 OpenSSL，但将引入自带 TLS 库 | `SSLSocket` 明确支持 TLS 1.3（API 29+）；Android `SSLSockets.exportKeyingMaterial` 可导出 exporter；没有在 Android 公共 API 文档找到外部 TLS 1.3 PSK 配置入口。Conscrypt/BoringSSL 是否支持应用级外部 PSK仍需独立证明 | OpenSSL 3 明确支持 TLS 1.3 PSK session callbacks 和 `SSL_export_keying_material`；两端平台原生组合不成立 | PSK 只认证配对握手参与方，不适合作长期设备身份；还需设备签名身份 | QR 临时秘密作为外部 PSK，理论上可有 PSK+(EC)DHE 前向保密；但需跨平台两侧可配置 API。Mac 原生 API 是明确阻断项，且双平台自行携带 TLS 栈有维护成本 |
| B. TLS 1.3 证书认证 + QR 固定 Mac 公钥 + Android 签名认证 | Network.framework 可用 TLS 和 Keychain `SecIdentity`；Security/Network 有 TLS metadata secret exporter API；官方示例证实 TLS 1.2+ 证书 listener，TLS 1.3 默认能力需按最低系统版本/API 实测 | `SSLSocket` 默认支持/启用 TLS 1.3（API 29+）；`SSLSockets.exportKeyingMaterial` API 31+；`KeyPairGenerator` + `AndroidKeyStore` 支持 EC P-256 签名密钥 | 不用 PSK。exporter Android API 31+ 明确说明两端同 label/context 得相同值；Apple API 公开 `sec_protocol_metadata_create_secret`，需实测与 TLS 1.3 exporter 一致 | 应用层对 server challenge、连接 exporter 和 deviceId 做 ECDSA P-256 签名；Mac 用登记的 Android 公钥验证。TLS 服务器证书本身不自动认证客户端 | QR 携带 Mac SPKI 指纹/身份并用人工确认带外绑定。Bonjour/手工地址只是定位，不作信任。主要风险是信任回调/固定逻辑及 exporter API 跨栈实现差异 |
| C. Noise XX（成熟 Noise Protocol Framework）+ WebSocket/TCP | 没有 Apple 原生通用 Noise API；需引入第三方 Noise 库，并仍需本地 TLS 或为 Noise 自行承载 framing | 同样需第三方 Noise 库；与 TLS 栈/Android 平台信任 API 集成不是平台内建路径 | 不使用 TLS PSK/exporter，Noise 自带标准化握手模式与 transport keys | XX 模式可相互展示身份静态公钥；可用 QR 带外绑定静态公钥 | 规范成熟，但双方库、算法套件、证书/身份生命周期和测试矩阵均需另选。对只有两端点的 ClipBridge 比 TLS 证书方案增加依赖与集成面，暂不推荐 |

### 方案 B 的 API 选择

- **Mac TLS 服务端/客户端**：`Network.framework` 的 `NWListener`、`NWConnection`、`NWProtocolTLS.Options`；设置最低 TLS 版本为 TLS 1.3（若当前 OS API 可用）。证书/私钥身份用 Security.framework `SecIdentity`/Keychain。客户端对自签名本地证书执行严格的 SPKI 指纹校验，仅允许二维码配对出的指纹；后续固定记录指纹，不接受任意证书。
- **Android TLS 客户端**：API 29+ `SSLContext`/`SSLSocket`，明确只启用 `TLSv1.3`；HTTP/WebSocket 封装若使用 OkHttp，需核对其配置后仍保留严格的 pin/trust 校验。TLS 服务器证书可以自签，但 trust manager 必须比较已配对的公钥指纹，禁止“全部信任”。
- **Exporter**：Android API 31+ `android.net.ssl.SSLSockets.exportKeyingMaterial`；Mac Security `sec_protocol_metadata_create_secret` 或 `..._with_context`。两端对同一标准 label、context、长度导出并比较。注意 API 描述分别指向 RFC 5705/TLS master secret 与 TLS metadata exporter，是否对 TLS 1.3 语义完全一致须在目标 OS 实测。
- **设备签名**：Android 生成 Android Keystore 中不可导出的 EC P-256 signing key（`KeyPairGenerator` + `KeyGenParameterSpec`）；Mac 使用 CryptoKit `P256.Signing`/Security.framework，私钥存 Keychain，支持时可选 Secure Enclave。选 P-256 是为成熟平台支持和跨平台 ECDSA 互操作；Android 硬件后端能力因厂商设备不同，不能假设硬件保护必定可用。
- **配对**：二维码公钥指纹绑定 Mac TLS 服务端身份；二维码还携带短时一次性随机值，用于限定配对窗口/会话，但不直接成为长期密钥。双方核对由 TLS 连接上下文生成的安全码，再分别确认。安全码仅供人工比对，永不用于加密或密钥派生。

## 官方依据

1. Apple [TN3213](https://developer.apple.com/documentation/technotes/tn3213-moving-from-multipeer-connectivity-to-network-framework)：明确指出 Network.framework TLS-PSK 有限制，不支持 TLS 1.3，只适用于较旧 API 的 NWConnection。
2. Apple [Security Options](https://developer.apple.com/documentation/network/security-options)：公开 PSK 配置和 selection callback API；存在 API 不等于 TLS 1.3 PSK 能力，受 TN3213 明确限制。
3. Apple [TLS exporter API](https://developer.apple.com/documentation/security/sec_protocol_metadata_create_secret)：Security metadata 可导出连接相关 secret；需实测与 Android/TLS 1.3 exporter 对齐。
4. Apple [本地网络 TLS 身份示例](https://developer.apple.com/documentation/network/creating-an-identity-for-local-network-tls)：展示 Network.framework TLS listener、Keychain identity 及本地证书信任配置。
5. Apple [Secure Enclave](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave)：Secure Enclave 支持签名及 P-256；硬件支持取决于 Mac 型号。
6. Android [`SSLSocket`](https://developer.android.com/reference/javax/net/ssl/SSLSocket)：TLS 1.3 自 API 29 起支持并默认启用。
7. Android [`SSLSockets`](https://developer.android.com/reference/android/net/ssl/SSLSockets)：`exportKeyingMaterial` API 31；说明同 label/context 两端得到相同材料。
8. Android [Keystore system](https://developer.android.com/privacy-and-security/keystore)：介绍不可导出密钥及用 `KeyPairGenerator`/`KeyGenParameterSpec` 生成 Android Keystore EC 密钥。
9. OpenSSL [TLS 1.3 PSK callbacks](https://docs.openssl.org/master/man3/SSL_CTX_set_psk_client_callback/) 与 [`SSL_export_keying_material`](https://docs.openssl.org/master/man3/SSL_export_keying_material/)：官方文档说明 TLS 1.3 PSK session callback 和 exporter。
10. IETF [RFC 8446 TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)、[RFC 9257 PSK 使用指南](https://www.rfc-editor.org/rfc/rfc9257)、[RFC 8844 TLS exporter channel binding](https://www.rfc-editor.org/rfc/rfc8844)。

## 历史本机环境评估（阶段 1.2 快照）

以下环境和实验记录对应本文件最初调查时的快照；已由 [阶段 0 可行性报告](feasibility.md) 中 2026-12-14 的当前环境检查更新。不可将下述旧机器状态当作当前状态。

调查命令检查到：macOS 15.x，Xcode 命令行工具路径 `/Library/Developer/CommandLineTools`，Swift 命令存在，OpenSSL 3.3.1（Homebrew，<REDACTED>），Java 存在。Android `adb`、Gradle、Kotlin 命令及 Android SDK 环境变量未发现。`xcodebuild -version` 因当前选择的是 Command Line Tools 而不是完整 Xcode 失败；所以不能在本机建立常规 Xcode 工程构建测试。

OpenSSL CLI 的 help 明确具有 `-tls1_3`、`-psk`、`-keymatexport` 选项；本机 OpenSSL 头文件/库存在。可在本机验证 OpenSSL↔OpenSSL TLS 1.3 PSK、应用数据与 exporter；这不能证明 Apple Network.framework↔Android TLS 栈互操作，也不能证明 Android Keystore 签名。

当时的最小本地握手尝试使用 loopback `localhost:18443` 和虚构 PSK `001122...eeff`、测试字符串 `synthetic-test-payload`。当时沙箱阻止本机 TCP，实验未建立连接。当前受控环境已通过独立的纯 TCP 回环测试，但 TLS 和 Android 互操作仍未验证；最新记录见 [阶段 0 可行性报告](feasibility.md)。

## 验证状态表

| 项目 | 官方支持/依据 | 本轮实际验证 | 仍缺少 |
|---|---|---|---|
| Apple TLS 1.3 外部 PSK | Apple TN3213 明确说 Network.framework TLS-PSK 不支持 TLS 1.3 | 官方资料核实 | 若要坚持需另带 OpenSSL/BoringSSL 并做集成审查；不推荐 |
| Android TLS 1.3 | Android `SSLSocket` API 29+ | 未跑 Android | Android SDK/模拟器/真机 |
| TLS exporter | Android API 31 明确；Apple Security API 有 metadata exporter | 未实际比较两个导出值 | 本机 Xcode/Network 实验与 Android 端互通 |
| TLS 1.3 外部 PSK 两端互通 | OpenSSL 官方 API 支持；Android公共API未查到 setter，Apple原生限制 | 未连接 | 不作为推荐路径 |
| P-256 签名/Android KeyStore | Apple CryptoKit/Security 与 Android Keystore 官方支持 | 未生成 Android key | Android SDK/真机，Apple编译小样例 |
| QR 指纹及双端安全码 | 使用标准 SHA-256 指纹、TLS exporter 和用户比对的设计推断 | 未实现/未验证 | 配对 UI、编码与双设备验证 |
| TLS 证书固定 | Network/Security 可验证证书/公钥；客户端实现责任 | 未进行证书互操作 | 必须测试错误 pin 拒绝与轮换 |

## 方案选择及替代

选择 B，不选择 A：A 在 Apple 原生 TLS 栈上有明确 TLS 1.3 PSK 限制，Android 外部 PSK 配置入口也未从官方公共 API 文档确认。选择 B 而非 C：证书 TLS、Keychain/Keystore 和签名 API 已由两平台维护，减少额外密码协议依赖。替代 B 的简化路径是仅用标准证书 TLS + QR 公钥 pin，仍保留应用层 Android 签名身份，但不依赖 exporter；客户端可在实验后决定安全码是否有足够必要性。不得把外部库是否“支持 TLS”误当作支持 TLS 1.3 外部 PSK。

## 阶段 2 前的门槛（阶段 1.2 原建议）

1. 在可运行 Network.framework TLS 的完整 Xcode 环境及 Android API 31+ 模拟器/手机上，用临时证书和虚构测试数据验证 TLS 1.3、连接数据交换、exporter 相等。
2. Android Keystore 生成 P-256 临时签名密钥，Mac 验证正确签名；错误公钥、错误签名、错误证书 pin 均拒绝。
3. 验证安全码从 exporter 取值的两端一致，且用户确认前不登记设备。安全码不得成为密钥。
4. 若 exporter 互操作不成立，去掉 exporter 依赖或使用双方支持的成熟 TLS 库；不可自行拼 HMAC/KDF/握手。

阶段 1.2 的实际跨平台互操作未完成。环境状态已在 [阶段 0 可行性报告](feasibility.md) 更新；本文件中的旧 Xcode/loopback 限制不代表当前状态。安全码/exporter 是否作为强制项，应在阶段 1 方案审核时统一。
