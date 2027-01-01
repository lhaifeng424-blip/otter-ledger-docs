# Security and Privacy

Otter Ledger (水獭账本) is a local-first web app for USDC and USDT invoice reconciliation. It can also be installed as a PWA, and it is available as a browser extension.

App: [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot)

Official pages:

- Security: [https://otter-books-app.apps.grok.bot/security](https://otter-books-app.apps.grok.bot/security)
- Privacy: [https://otter-books-app.apps.grok.bot/privacy](https://otter-books-app.apps.grok.bot/privacy)
- Terms: [https://otter-books-app.apps.grok.bot/terms](https://otter-books-app.apps.grok.bot/terms)

## Where ledger data is stored

Ledger data is stored locally in browser IndexedDB and is not uploaded to our servers; on-chain transaction sync and fiat rate lookups connect to third-party RPC and price APIs.

In practice:

- Invoices, clients, wallets, transactions, expenses, and audit history are kept in the browser's IndexedDB for that app or extension.
- The web app and the browser extension keep separate local storage. A backup file is how you move data between them.
- Otter Ledger does not require an account, email address, or personal profile to keep books.
- Chain sync asks third-party RPC services for public transaction data.
- Fiat conversion asks third-party price APIs for rates.

Those third-party requests are not the same thing as uploading your ledger to Otter Ledger's servers. They are still network requests. A public address or a rate query can be visible to the service that answers it.

Do not describe this design as "everything stays in the browser" or as a fully offline ledger. After the app is loaded, viewing existing records and exporting files can work offline. New chain sync, new rate lookups, and first-time Pro activation need a network connection.

## What the app does not ask for

Bookkeeping uses public receiving addresses.

Otter Ledger does not ask for:

- A private key
- A seed phrase
- A token approval
- An on-chain transfer signature for bookkeeping

The optional Pro unlock is different. Pro is a one-time purchase of **5.99 USDC on Base**. To prove that the Base transaction belongs to the paying wallet, the app asks that EOA wallet for a human-readable off-chain `personal_sign` message. That signature has no gas cost and does not grant spending authority.

If the browser extension page has no injected wallet, complete verification on [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot) and move Pro with a backup.

All Pro sales are final and non-refundable. Use the Demo Sandbox and the 3 formal invoices before buying.

## Backups

You can export:

- A password-encrypted backup using AES-256-GCM
- A plain JSON snapshot

You choose where the backup is stored and who can open it.

Recommended practice:

1. Export an encrypted backup after you add invoices or match payments.
2. Keep the backup outside the browser profile, for example on a drive you control.
3. Store the backup password separately from the backup file.
4. Before clearing browser data, removing the extension, or changing browsers, confirm you can restore from a backup.
5. Do not email an unencrypted backup if it contains client names and payment details, unless you accept that exposure.

Clearing site data, removing the extension, losing a device, or switching browsers or domains can remove the local ledger. A backup is the recovery path.

## Multiple tabs

If the ledger is open in more than one tab, writes are coordinated with a browser lock, and tabs can refresh local state when another tab changes the database. Still avoid editing the same invoice in two tabs at once. If a tab says the database is blocked by another tab, close extra tabs and reload.

## Exports and sharing

PDF invoices, CSV files, Excel workbooks, and the annual tax ZIP are created for you to download. Once downloaded, they are ordinary files. Share them only with people who should see the records.

PDF invoices include built-in CJK fonts so Chinese, Japanese, and Korean text can be rendered in the invoice PDF.

## Tax-year timezone

Settings include a configurable IANA tax-year timezone. The default is UTC. You can choose zones such as America/New_York, Asia/Shanghai, or Europe/Berlin.

Changing the timezone changes which tax year a payment near a year boundary belongs to. It does not change where the ledger is stored.

## This documentation repository

This repository contains public documentation and fictional sample CSV files only. It does not contain Otter Ledger application source code.

Sample files are labeled **Example / Fictional Sample Data**.

## Support

[qiao79733767@163.com](mailto:qiao79733767@163.com)

This page is not a security audit, certification, or legal opinion.
