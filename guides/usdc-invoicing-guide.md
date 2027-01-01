# USDC and USDT Invoicing Guide for Web3 Freelancers

This guide is for freelancers, studios, and bookkeepers who bill clients in **USDC** or **USDT** and receive payment on more than one chain.

Otter Ledger (水獭账本) supports **Base, Ethereum, Arbitrum, Optimism, Polygon, and Solana**.

Open the app: [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot)

## Why stablecoin invoices still need a ledger

A stablecoin payment is easy to send and easy to lose track of later.

Common problems:

- The client pays on a different chain from the one named on the invoice.
- The client pays in two transfers, or pays slightly less than the invoice total.
- The client pays more than the invoice, and the extra amount is later refunded.
- A network fee is paid in the chain's native token, and someone subtracts that fee from invoice income.
- The transaction hash is saved in a chat thread, but the invoice PDF and the accounting export do not point to the same payment.
- Year-end totals depend on which timezone is used to decide the calendar year.

A usable record ties together the invoice, the receiving address, the chain, the token, the transaction hash, and the amount actually received.

## What to put on a USDC or USDT invoice

Before you send an invoice, write down:

1. Your invoice number.
2. The client name.
3. The issue date and due date.
4. The amount and the token (USDC or USDT).
5. The chain the client should use.
6. The public receiving address for that chain.
7. A short payment note asking the client to send the transaction hash after paying.

Do not put a private key, seed phrase, or wallet password on an invoice. A receiving address is public. A private key is not.

If you use a different address per invoice, matching later is easier because two clients are less likely to share one payment trail.

## Multi-chain checklist

| Chain | What to confirm before you invoice |
| --- | --- |
| Base | The address is the Base receiving address you intend to monitor, and the token is USDC or USDT. |
| Ethereum | The client understands Ethereum network fees can be higher than on L2 networks. |
| Arbitrum | The payment is on Arbitrum, not on Ethereum mainnet, even if the address looks the same. |
| Optimism | Same address format as other EVM chains does not mean the same chain. |
| Polygon | Confirm Polygon, not another EVM network. |
| Solana | Solana addresses are not EVM addresses. Do not paste an EVM address into a Solana payment request. |

An EVM address can exist on several EVM chains. The chain is part of the payment identity. Record the chain with the transaction hash.

## Matching payments

A practical matching order:

1. Find transfers to the invoice receiving address.
2. Confirm the chain and the token.
3. Compare the received amount with the invoice amount.
4. If the amounts match, mark the invoice paid and keep the transaction hash.
5. If the received amount is smaller, record a partial payment and leave the unpaid balance open.
6. If the received amount is larger, record the invoice as paid and treat the extra amount as an overpayment to review. Do not quietly increase invoice income.
7. If money is returned on-chain, record an on-chain refund.
8. If you agree a reduction without an on-chain return, record an off-chain credit note.

Keep refunds and credit notes separate from the original invoice export. Mixing negative refund rows into an invoice import file is a common reason accounting imports fail.

## Network fees

Gas is usually paid in the chain's native token, not in USDC or USDT.

Keep gas in its own column or summary. Invoice income is the amount billed and received for the invoice. Network fees are a separate cost. If a fee has no reliable fiat price at export time, leave it marked as unavailable rather than inventing a value.

## Tax-year timezone

Otter Ledger lets you choose an IANA timezone for the tax year. The default is **UTC**.

Examples you can select include America/New_York, Asia/Shanghai, and Europe/Berlin. Settings also include America/Los_Angeles, America/Chicago, Europe/London, Asia/Tokyo, Asia/Singapore, and Australia/Sydney, and you can use the device timezone.

A payment near midnight on 31 December can fall in different calendar years depending on the timezone. Choose the timezone your accountant expects, and use the same timezone for the dashboard, CSV, Excel, and annual tax ZIP.

This is a record-keeping setting. It is not tax advice.

## Exports

From Otter Ledger you can export:

- PDF invoices, including built-in CJK fonts for Chinese, Japanese, and Korean text.
- QuickBooks Online invoice CSV, and a separate QuickBooks Online credit memo CSV.
- Xero sales invoice CSV, with credit notes kept separate.
- Excel.
- An annual tax ZIP.

See [QuickBooks Online and Xero reconciliation](qbo-xero-reconciliation.md).

## Free tier and Pro

- Free: Demo Sandbox, plus 3 formal invoices.
- Pro Lifetime: one-time 5.99 USDC on Base. All sales are final and non-refundable.
- Activation uses the Base transaction hash and an off-chain `personal_sign` from the paying EOA wallet.

Try the demo before entering real books: [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot)

## Privacy in one paragraph

Ledger data is stored locally in browser IndexedDB and is not uploaded to our servers; on-chain transaction sync and fiat rate lookups connect to third-party RPC and price APIs.

Back up the ledger. Clearing browser data can remove local records.

More detail: [Security and privacy](security-and-privacy.md).

## Support

Email: [qiao79733767@163.com](mailto:qiao79733767@163.com)

Security: [https://otter-books-app.apps.grok.bot/security](https://otter-books-app.apps.grok.bot/security)
