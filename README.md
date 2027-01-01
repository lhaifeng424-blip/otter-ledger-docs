# Otter Ledger (水獭账本) — Public Documentation

Official public documentation and usage guides for **Otter Ledger**, published by the Otter Ledger team.

Otter Ledger itself is a proprietary web app. **This repository contains documentation and sample templates only. It does not contain application source code.**

- Live app: [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot)
- Documentation site: [https://lhaifeng424-blip.github.io/otter-ledger-docs/](https://lhaifeng424-blip.github.io/otter-ledger-docs/)
- Support: [qiao79733767@163.com](mailto:qiao79733767@163.com)

## What Otter Ledger does

Otter Ledger is a local-first ledger for freelancers and small teams who invoice in **USDC** or **USDT** and need to match incoming payments with invoices.

It supports payments on **Base, Ethereum, Arbitrum, Optimism, Polygon, and Solana**.

You can use it as a web app, install it as a PWA, or use the browser extension.

### Features

- Match multi-chain USDC and USDT receipts to invoices, including partial payments.
- Record on-chain refunds and off-chain credit notes separately from ordinary invoices.
- Keep network fees (gas) visible on their own, instead of silently subtracting them from invoice income.
- Export PDF invoices with built-in CJK fonts.
- Export QuickBooks Online invoice CSV and a separate QuickBooks Online credit memo CSV.
- Export Xero sales invoice CSV. Credit notes are kept out of the invoice file.
- Export Excel workbooks and an annual tax ZIP for a chosen tax year.
- Choose an IANA tax-year timezone in Settings. The default is **UTC**. Presets include America/New_York, America/Los_Angeles, America/Chicago, Europe/London, Europe/Berlin, Asia/Shanghai, Asia/Tokyo, Asia/Singapore, and Australia/Sydney. You can also use the device timezone.
- Coordinate writes when the ledger is open in more than one browser tab, so concurrent edits are less likely to overwrite each other.
- Store a password-encrypted backup (AES-256-GCM) or a plain JSON snapshot that you control.

### Pricing

- **Free:** Demo Sandbox, plus 3 formal invoices.
- **Pro Lifetime:** one-time **5.99 USDC on Base**. This is not a subscription.
- **No refunds:** all Pro sales are final and non-refundable. Try the free Demo Sandbox and the 3 formal invoices before you buy.
- Pro activation uses the Base transaction hash and an off-chain `personal_sign` message from the paying EOA wallet. The signature is not a token approval and does not move funds.

Buy and activate Pro only inside the app: [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot). This documentation does not publish a payment address.

## Quick start

1. Open [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot).
2. Try the Demo Sandbox before you enter real client records.
3. Add a public receiving address. Bookkeeping does not need a private key or seed phrase.
4. Create an invoice, then sync public on-chain transfers and match them to the invoice.
5. Export PDF, CSV, Excel, or the annual tax ZIP when you need records for yourself or your accountant.
6. Download an encrypted backup and keep it somewhere safe.

## Guides

| Guide | Markdown | Web page |
| --- | --- | --- |
| USDC / USDT invoicing across chains | [guides/usdc-invoicing-guide.md](guides/usdc-invoicing-guide.md) | [guides/usdc-invoicing.html](https://lhaifeng424-blip.github.io/otter-ledger-docs/guides/usdc-invoicing.html) |
| QuickBooks Online and Xero reconciliation | [guides/qbo-xero-reconciliation.md](guides/qbo-xero-reconciliation.md) | [guides/qbo-xero-reconciliation.html](https://lhaifeng424-blip.github.io/otter-ledger-docs/guides/qbo-xero-reconciliation.html) |
| Security and privacy | [guides/security-and-privacy.md](guides/security-and-privacy.md) | [guides/security-privacy.html](https://lhaifeng424-blip.github.io/otter-ledger-docs/guides/security-privacy.html) |
| Chinese overview | — | [zh/](https://lhaifeng424-blip.github.io/otter-ledger-docs/zh/) |

## Sample CSV templates

These files are **Example / Fictional Sample Data**. They are not real clients, invoices, wallets, or payments.

- [templates/sample-qbo-invoices-fictional.csv](templates/sample-qbo-invoices-fictional.csv) — QuickBooks Online invoice import columns. Dates use MM/DD/YYYY.
- [templates/sample-qbo-credit-memos-fictional.csv](templates/sample-qbo-credit-memos-fictional.csv) — QuickBooks Online credit memo columns, kept separate from invoices.
- [templates/sample-xero-invoices-fictional.csv](templates/sample-xero-invoices-fictional.csv) — Xero sales invoice import columns. Dates use ISO YYYY-MM-DD, matching the Otter Ledger Xero export.

Replace account codes, tax types, and customer names with the values used in your own QuickBooks or Xero organisation before importing. Review the import preview. These templates are illustrations, not accounting advice.

## Security and privacy

Ledger data is stored locally in browser IndexedDB and is not uploaded to our servers; on-chain transaction sync and fiat rate lookups connect to third-party RPC and price APIs.

That means invoice, client, and payment records stay in the browser profile that created them, but chain sync and exchange-rate lookups are network requests to third-party services. Those services can see the public addresses or rate queries involved in the request.

Bookkeeping uses public receiving addresses. Otter Ledger does not ask for a private key or seed phrase.

Because the ledger is local, clearing browser data, removing the extension, losing a device, or switching browsers can remove it. Export backups regularly.

Read the full explanation: [guides/security-and-privacy.md](guides/security-and-privacy.md).

Product pages:

- Security: [https://otter-books-app.apps.grok.bot/security](https://otter-books-app.apps.grok.bot/security)
- Privacy: [https://otter-books-app.apps.grok.bot/privacy](https://otter-books-app.apps.grok.bot/privacy)
- Terms: [https://otter-books-app.apps.grok.bot/terms](https://otter-books-app.apps.grok.bot/terms)

## 中文概览

水獭账本（Otter Ledger）是面向自由职业者的本地优先记账工具，用来把 **Base、Ethereum、Arbitrum、Optimism、Polygon、Solana** 上的 **USDC / USDT** 收款与发票核对。

- 可在网页使用，也可安装为 PWA，或使用浏览器扩展。
- 免费额度：演示沙盒，以及 3 张正式发票。
- Pro 终身版：一次性 **5.99 USDC，仅在 Base 链支付**。售出不退。购买前请先用免费演示和 3 张正式发票评估。
- 可导出带内置中日韩字体的 PDF 发票、QuickBooks Online 发票 CSV 与单独的贷项通知单 CSV、Xero 销售发票 CSV、Excel，以及年度税务 ZIP。
- 税务年度时区可在设置中选择 IANA 时区，默认 **UTC**，也可选用 America/New_York、Asia/Shanghai、Europe/Berlin 等。
- 多个标签页同时打开时，写入会通过浏览器锁协调，降低互相覆盖的风险。

隐私说明：账本数据保存在浏览器本地 IndexedDB，不上传至我们的服务器；链上交易同步与法币汇率查询会连接第三方 RPC 与价格接口。

请定期导出加密备份。清除浏览器数据可能导致本地账本丢失。

本仓库只有公开文档和虚构示例模板，不包含水獭账本的应用源码。

中文入口：[https://lhaifeng424-blip.github.io/otter-ledger-docs/zh/](https://lhaifeng424-blip.github.io/otter-ledger-docs/zh/)

应用：[https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot)

支持邮箱：qiao79733767@163.com

## Not tax or legal advice

These guides explain bookkeeping workflows. They are not legal, accounting, or tax advice. Confirm filings with a qualified professional in your jurisdiction.

## License

The documentation and CSV templates in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).

Otter Ledger, the web app, is proprietary software. The CC BY 4.0 license applies only to the documentation and templates published in this repository. It does not grant a license to the Otter Ledger application.
