# QuickBooks Online and Xero Reconciliation for Multi-Chain Stablecoin Invoices

This guide explains how to prepare USDC and USDT invoice records for **QuickBooks Online** and **Xero**, and how to keep partial payments, network fees, and credit memos from being mixed into the wrong import file.

Otter Ledger (水獭账本) can export QuickBooks Online and Xero CSV files for invoices recorded against payments on Base, Ethereum, Arbitrum, Optimism, Polygon, and Solana.

App: [https://otter-books-app.apps.grok.bot](https://otter-books-app.apps.grok.bot)

Sample files in this repository are **Example / Fictional Sample Data**.

## Before you export

1. Match each invoice to the chain, token, and transaction hash of the payment.
2. Decide the tax-year timezone. Otter Ledger defaults to UTC. You can choose another IANA timezone, such as America/New_York, Asia/Shanghai, or Europe/Berlin.
3. Separate these four things:
   - Invoices and the amounts billed.
   - Partial payments that have not fully settled an invoice.
   - Network fees, which are usually not part of the stablecoin invoice amount.
   - Refunds and credit memos or credit notes.
4. Confirm the customer names you will import already exist, or allow the accounting product to create new customers.
5. Confirm product or service names, account codes, and tax rates exist in the destination organisation.

QuickBooks Online invoice import cannot include negative charges such as discounts or credit memos. That is why credit memos belong in a separate file.

## Partial payments

If a client pays part of an invoice:

- Keep the invoice total as the amount billed.
- Record the amount received and the remaining balance.
- Do not rewrite the invoice down to the partial amount unless you actually issued a revised invoice or a credit note.
- Keep the transaction hash of each partial payment.

When you later import invoices, the invoice file should still describe the invoice. Settlement status is a reconciliation question, not a reason to hide the original invoice amount.

## Network fees

Do not subtract gas from the invoice amount inside the invoice CSV.

Gas is typically paid in ETH, POL, or SOL. It is a cost of moving funds, not a reduction of the invoiced stablecoin amount. Export or list fees separately, and review them with your accountant.

## Credit memos and credit notes

Use a credit memo or credit note when you reduce what the client owes, or when you document a refund.

- On-chain refund: money was sent back. Keep the refund transaction hash.
- Off-chain credit note: you agreed a reduction without a matching on-chain return.

Otter Ledger exports QuickBooks credit memos separately from QuickBooks invoices. Xero credit notes are also kept out of the sales invoice file. In the Otter Ledger Xero export, credit notes use a negative unit amount in their own file.

Do not paste credit memo rows into the invoice CSV.

## QuickBooks Online invoice file

Otter Ledger's QuickBooks Online invoice export uses these columns:

`*InvoiceNo,*Customer,*InvoiceDate,*DueDate,Terms,Location,Memo,Item(Product/Service),ItemDescription,ItemQuantity,ItemRate,*ItemAmount,ItemTaxCode,ItemTaxAmount,Currency`

Dates in that export use **MM/DD/YYYY**.

QuickBooks Online requires invoice number, customer, invoice date, due date, and item amount. During import, map each column to the matching QuickBooks field. Turn on custom transaction numbers if you want your own invoice numbers to be kept.

Fictional sample: [sample-qbo-invoices-fictional.csv](../templates/sample-qbo-invoices-fictional.csv)

## QuickBooks Online credit memo file

Credit memo columns used by the Otter Ledger export:

`*CreditMemoNo,*Customer,*CreditMemoDate,Memo,Item(Product/Service),ItemDescription,ItemQuantity,ItemRate,*ItemAmount,Currency`

Dates use **MM/DD/YYYY**. Amounts in this sample are positive credit amounts, stored apart from invoices.

Fictional sample: [sample-qbo-credit-memos-fictional.csv](../templates/sample-qbo-credit-memos-fictional.csv)

Import steps, in outline:

1. In QuickBooks Online, open Settings, then Import data.
2. Choose Invoices for the invoice file. Import credit memos through the credit memo path available in your account, or enter them manually if your plan does not offer that import.
3. Map columns. Required fields are marked with an asterisk.
4. Choose the date format MM/DD/YYYY.
5. Review the preview before you finish.

If sales tax is set up in a way that blocks invoice CSV import, follow the current QuickBooks Online help for your account rather than forcing the file through.

## Xero sales invoice file

Otter Ledger's Xero sales invoice export uses these columns:

`*ContactName,EmailAddress,POAddressLine1,POAddressLine2,POAddressLine3,POAddressLine4,POCity,PORegion,POPostalCode,POCountry,*InvoiceNumber,Reference,*InvoiceDate,*DueDate,Total,InventoryItemCode,*Description,*Quantity,*UnitAmount,Discount,*AccountCode,*TaxType,TaxAmount,TrackingName1,TrackingOption1,TrackingName2,TrackingOption2,Currency,BrandingTheme`

The Otter Ledger Xero export writes dates as **ISO YYYY-MM-DD**. Xero's own help often shows MM/DD/YYYY for US organisations, and other regions may expect day-first dates. When you import, choose the date format that matches the file, and check the draft invoices before you approve them.

Account codes and tax type names must match your Xero organisation exactly. Replace the placeholder values in the sample before importing.

Each row is one invoice line. Rows that share an invoice number become one invoice.

Fictional sample: [sample-xero-invoices-fictional.csv](../templates/sample-xero-invoices-fictional.csv)

Xero imports sales invoices as drafts. Review them, then approve them.

## Suggested reconciliation routine

1. Export invoices for the period.
2. Export credit memos or credit notes as their own file.
3. Compare invoice totals with matched on-chain receipts.
4. List partial payments and overpayments.
5. List network fees separately.
6. Import invoices.
7. Import or enter credit memos and credit notes separately.
8. Keep the annual tax ZIP and an encrypted ledger backup with the accountant pack.

## Privacy

Ledger data is stored locally in browser IndexedDB and is not uploaded to our servers; on-chain transaction sync and fiat rate lookups connect to third-party RPC and price APIs.

Exported CSV, Excel, PDF, and ZIP files are files on your device. Anyone you send them to can read the client and invoice details inside them.

## Disclaimer

This guide is a bookkeeping workflow note. It is not accounting, tax, or legal advice.

Support: [qiao79733767@163.com](mailto:qiao79733767@163.com)
