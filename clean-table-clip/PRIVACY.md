# Clean Table Clip — Privacy Policy / 隐私政策

- **适用版本 / Applicable Version**：Clean Table Clip v1.1.4
- **公开隐私政策地址 / Public Policy URL**：`https://github.com/liziqi6503/extension-policies/blob/main/clean-table-clip/PRIVACY.md`
- **联系与支持邮箱 / Contact & Support Email**：`ayingdawang@outlook.com`

## 一、简体中文版

### 1. 数据处理角色划分
本产品的隐私边界划分为两个相互独立的主体：
1. **Clean Table Clip 浏览器扩展客户端（本机运行）**：在用户本地浏览器内按需解析所选 HTML 表格、导出 CSV / TSV / Markdown，并在可信隔离存储中维护最小化许可激活状态、纯格式导出偏好与界面语言选择。
2. **外部结账服务商 Gumroad（独立第三方）**：在用户访问 `https://xiyingdawang.gumroad.com/l/clean-table-clip` 购买 US$2.99 一次性买断许可时，由 Gumroad 独立处理订单支付、收据发送、税务合规与许可密钥签发。

### 2. 扩展客户端本地处理与存储的数据
- **零网页内容与表单数据采集**：扩展客户端不采集、不持久化、不外传任何网页文本、HTML 表格内容、页面 URL、表单控件输入值（如 `<input>` / `<textarea>` / `<select>` 的用户输入值）、Cookie、账号凭据或浏览历史。表格提取仅在用户主动操作时于本地内存执行，关闭弹窗、退出页内点选器或停用许可即释放全部内存数据结构与节点引用。
- **离线首选显示语言匹配与零遥测切换**：在用户未主动保存语言偏好时，扩展仅在本地离线读取浏览器/系统单一首选界面语言标识以匹配 6 种内置离线语言（`en`、`zh-CN`、`ja`、`ko`、`fr`、`de`；若首选语言不受支持或为繁体中文则直接回退 `en`，不遍历次选语言列表），不向任何外部服务器发送语言或设备指纹。
- **冷启动可信隔离的最小本地存储**：扩展在安装、浏览器启动及每次读写存储前均强制执行 `chrome.storage.local.setAccessLevel({ accessLevel: "TRUSTED_CONTEXTS" })`，将本地存储锁定在扩展可信上下文，禁止网页与内容脚本环境读取，且仅保存三类技术记录：
  1. **最小许可校验记录（`ctc_commercial_license_v1`，9 项固定字段）**：`schemaVersion`、`status`、`productId`（`5h4VvZsgBT1a2YC9iUHaDg==`）、`licenseKey`（界面仅动态渲染脱敏掩码）、`usesCount`、`activatedAt`、`lastVerifiedAt`、`lastCheckAttemptAt`、`lastCheckOutcome`。
  2. **纯界面导出格式偏好（`ctc_export_prefs_v1`，9 项布尔/枚举开关）**：合并格填充策略、表头模式、表头分隔符、公式防护模式、列对齐覆盖、嵌套表模式、CSV BOM 开关、空行列裁剪开关与 Markdown 宽字符补齐开关（不含任何网页内容或个人信息）。
  3. **显式界面语言偏好（`ctc_ui_language_v1`）**：仅在用户主动通过弹窗顶栏切换语言且写入回读校验一致后，存储六语白名单代码之一（`'en' | 'zh-CN' | 'ja' | 'ko' | 'fr' | 'de'`）；向页内点选器仅传递该 `locale` 代码，绝不向内容脚本暴露存储访问权、授权状态或许可密钥。
- **主动剥离买家个人身份信息（Zero PII Retention）**：官方验证接口响应中可能附带的买家邮箱（`email`）、姓名（`full_name`）、买家 ID（`purchaser_id`）、订单号（`sale_id` / `order_number`）、支付卡信息（`card`）、IP 所在地区（`ip_country`）及自定义字段均在解析瞬间被丢弃，绝不写入 `chrome.storage.local` 或任何日志。

### 3. 外部网络通信与 30 天周期自动复核披露
扩展客户端的 `connect-src` 内容安全策略仅放行 `https://api.gumroad.com`，语言识别、六语切换与表格导出均零网络请求；唯一网络请求为向 `https://api.gumroad.com/v2/licenses/verify` 发送 `product_id`、`license_key` 与 `increment_uses_count` 三个表单参数（携带 `credentials: "omit"` 与 `referrerPolicy: "no-referrer"`），触发时机严格限定为：
1. **首次激活**：用户在门控界面输入密钥点击 `Activate License` /「激活许可」（`increment_uses_count=true`）；
2. **手动复核**：用户在高级选项许可管理区点击 `Re-verify` /「重新核验」（`increment_uses_count=false`）；
3. **满 30 天周期自动复核**：已激活本机距离上次成功在线核验达到或超过 **30 天**（`2,592,000,000 ms`）后，用户打开扩展弹窗时自动发起后台有效性复核（`increment_uses_count=false`）。
   - 若遭遇离线断网、网关异常、HTTP `429` 或 `5xx` 瞬态故障，扩展保留本机已激活状态，并在 **24 小时**（`86,400,000 ms`）冷却期内不再重复请求（绝不伪造刷新 `lastVerifiedAt` 时间戳）。
   - 若官方接口明确返回无效、退款（`refunded`）、拒付（`chargebacked`）、争议未胜诉（`disputed`）或密钥停用（`license_disabled` / `access_revoked`），扩展立即清空本地许可与导出偏好记录、跨窗口销毁已打开标签页中的点选面板并锁定工作区（保留非敏感显式语言偏好 `ctc_ui_language_v1`）。

### 4. 用户控制与本地数据清除
- 用户可随时在高级选项许可管理区点击 `Deactivate` /「停用本机」，立即清空本机 `chrome.storage.local` 中的许可与导出偏好记录并清理已打开页面中的点选面板。
- 在浏览器中卸载 Clean Table Clip 扩展将由浏览器自动清空其全部本地存储数据（含 `ctc_ui_language_v1`）。
- 隐私相关咨询请联系：`ayingdawang@outlook.com`。

## 二、English Version

### 1. Separation of Data Processing Roles
1. **Clean Table Clip Extension Client (Local Device):** Parses user-selected HTML tables in local memory, exports CSV/TSV/Markdown files locally, matches strictly against your browser's primary display language offline across 6 bundled languages (`en`, `zh-CN`, `ja`, `ko`, `fr`, `de`, falling back immediately to `'en'` when unsupported without scanning secondary browser language-list entries), and stores minimal activation metadata, UI export format toggles, and any explicit UI language choice in isolated extension storage.
2. **Gumroad (Independent External Merchant of Record / Checkout Provider):** Independently processes payment credentials, billing details, receipt emails, taxes, and license key issuance when you purchase at `https://xiyingdawang.gumroad.com/l/clean-table-clip`.

### 2. Local Data Handling & Trusted Storage Isolation
- **Zero Webpage or Form Data Collection:** The extension never collects, persists, or transmits webpage text, extracted table data, page URLs, form control values, cookies, credentials, or browsing history.
- **Cold-Boot `TRUSTED_CONTEXTS` Storage Isolation:** Both the minimal non-persistent lifecycle worker and the license client enforce `chrome.storage.local.setAccessLevel({ accessLevel: "TRUSTED_CONTEXTS" })` so webpage and content-script contexts cannot read extension storage. Storage holds only:
  1. The 9 minimal license verification fields (`ctc_commercial_license_v1`: `schemaVersion`, `status`, `productId` `5h4VvZsgBT1a2YC9iUHaDg==`, `licenseKey`, `usesCount`, `activatedAt`, `lastVerifiedAt`, `lastCheckAttemptAt`, `lastCheckOutcome`); the UI displays only a dynamically computed masked key.
  2. The 9 boolean/enum export format preferences (`ctc_export_prefs_v1`).
  3. The explicit UI language preference (`ctc_ui_language_v1`: `'en' | 'zh-CN' | 'ja' | 'ko' | 'fr' | 'de'`), marked saved only after write and immediate read-back verification. Only the whitelisted `locale` tag is passed to the in-page picker—never storage access or license metadata.
- **Zero Buyer PII Retention:** All buyer PII returned by Gumroad's verification API (`email`, `full_name`, `purchaser_id`, `sale_id`, `order_number`, `card`, `ip_country`, `custom_fields`) is stripped in memory and never persisted.

### 3. Network Disclosures & 30-Day Periodic Re-Verification
Enforced by CSP (`connect-src https://api.gumroad.com`), UI language detection/switching and table exports make zero network requests. The extension's sole network call is an HTTPS POST to `https://api.gumroad.com/v2/licenses/verify` (`credentials: "omit"`, `referrerPolicy: "no-referrer"`) sending only `product_id`, `license_key`, and `increment_uses_count` under 3 triggers:
1. Clicking **`Activate License`** (`increment_uses_count=true`).
2. Clicking **`Re-verify`** (`increment_uses_count=false`).
3. Opening the extension popup **30 days** or more after `lastVerifiedAt` (`increment_uses_count=false`). Transient network, `429`, or `5xx` errors preserve local activation with a **24-hour** retry cooldown without advancing `lastVerifiedAt`. Confirmed refunds, chargebacks, unpaid disputes, or disabled keys immediately clear local license & export-preference records, tear down any active in-page picker overlay across tabs, and lock the UI.

### 4. Data Deletion & Contact
Click **`Deactivate`** under **`Options`** at any time to wipe local license & export-preference storage, or uninstall the extension from Microsoft Edge to delete all local extension data (including `ctc_ui_language_v1`). Contact: `ayingdawang@outlook.com`.
