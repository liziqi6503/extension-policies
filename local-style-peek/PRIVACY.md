# Local Style Peek — Privacy Policy / 隐私政策 (v1.1.5)

- **Effective Date**: `2026-12-30`
- **Seller**: `ayingdawang`
- **Support Email**: `ayingdawang@outlook.com`
- **Public URL**: `https://github.com/liziqi6503/extension-policies/blob/main/local-style-peek/PRIVACY.md`

## Summary (English)
1. **100% Offline Webpage Inspection**: All DOM/CSS inspection, box-model overlay, WCAG contrast calculation, palette counting, and `:root` variable extraction execute locally in browser memory. Zero webpage content, URLs, form inputs, passwords, cookies, or browsing history are collected or transmitted.
2. **Popup-Only License Verification**: HTTPS `POST` requests to `https://api.gumroad.com/v2/licenses/verify` (sending only `product_id`, `license_key`, and `increment_uses_count`) occur solely when you click `Activate`, click `Re-verify`, or open the toolbar popup 30 days after the last successful verification (24-hour retry cooldown on network errors while preserving local offline access). Language detection and switching (`en`, `zh-CN`, `ja`, `ko`, `fr`, `de`) run 100% offline.
3. **Zero Buyer PII Stored**: Buyer personal fields returned by Gumroad (email, name, card summary, IP country, order ID) are discarded immediately in memory and never logged or stored.
4. **Trusted Storage Isolation (`TRUSTED_CONTEXTS`)**: Minimal activation metadata (`lsp_commercial_activation_v1`) and explicit user language preference (`lsp_ui_lang_v1` in `["en", "zh-CN", "ja", "ko", "fr", "de"]`, stored independently of the license record and verified on read-back) are saved solely in `chrome.storage.local` locked to `TRUSTED_CONTEXTS` (inaccessible to content scripts). Click `Deactivate` anytime to wipe local activation data, or uninstall the extension to remove all extension storage.
5. **External Checkout & Support**: Payments and refunds are handled externally on Gumroad (`https://xiyingdawang.gumroad.com/l/local-style-peek`) or via `ayingdawang@outlook.com`.

## 隐私政策摘要（简体中文）
1. **100% 本机离线网页分析**：所有 CSS 读取、盒模型绘制、对比度计算、色板汇总与根变量提取均在本机内存中完成，绝不采集或上传网页内容、URL、输入值、密码、Cookie 或浏览历史。
2. **仅弹窗许可证校验**：仅在点击激活、手动复核或距上次成功校验满 30 天打开弹窗时（网络异常进入 24 小时冷却并保持离线可用），向 `https://api.gumroad.com/v2/licenses/verify` 发送 `product_id`、`license_key` 与 `increment_uses_count`。6 种界面语言识别与切换全程离线。
3. **买家个人信息零留存**：Gumroad 响应中的邮箱、姓名、卡摘要、IP 国家与订单号在内存中立即丢弃，绝不存储。
4. **可信存储隔离（`TRUSTED_CONTEXTS`）**：最小激活记录（`lsp_commercial_activation_v1`）与用户显式选择的语言偏好（`lsp_ui_lang_v1`，独立于许可证且经读回校验确认）仅保存在 `TRUSTED_CONTEXTS` 级别的 `chrome.storage.local` 中，网页内容脚本无法接触。可随时点击“停用本机”清除激活记录，或卸载扩展移除全部本地数据。
