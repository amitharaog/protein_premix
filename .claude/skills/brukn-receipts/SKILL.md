---
name: brukn-receipts
description: Log BRUKN money into the BRUKN Money ledger Google Sheet. Use whenever the user shares, pastes or forwards a receipt, invoice, bill, UPI or bank payment screenshot, payment confirmation email, quotation they have paid, or says they paid or received money for BRUKN (ingredients, packaging, lab tests, FSSAI, marketing, pre-orders, sales, B2B orders, grants). Also use for "log this", "add this receipt", "update the money sheet", "how much have we spent", or "BRUKN expenses".
---

# BRUKN receipts → money ledger

Every BRUKN receipt or payment the user shares becomes one row in the ledger, with the receipt file kept in Drive.

## Where things live

| What | ID / link |
|---|---|
| Ledger spreadsheet "BRUKN · Money ledger" | `1WFW7NUgJX9IW6wkRHKn_CUGm_EbjbWu5cuscjUhGut4` · https://docs.google.com/spreadsheets/d/1WFW7NUgJX9IW6wkRHKn_CUGm_EbjbWu5cuscjUhGut4/edit |
| Tab to append to | `Ledger` (columns A–M; column N "Month" fills itself, never write it) |
| Summary tab | `Summary` (formulas only, never write it) |
| Allowed values | `Lists` tab: Type in A2:A3, Category in B2:B15 |
| Drive folder for receipt files | "BRUKN · Receipts" `1ow6dFCnPiolTFY_O_CNqFq9NnXoi4HPn` |

Tools: the Google Sheets connector (`get_values`, `append_values`) and the Google Drive connector (`create_file`). Load them with tool search if they are deferred. If either connector is off or missing, say which one to turn on, and give the user the parsed row as text so nothing is lost.

## Ledger columns (A–M, in this order)

| Col | Header | What to write |
|---|---|---|
| A | Date | Payment date from the receipt, as `YYYY-MM-DD` text (the sheet formats it). Not today's date unless the receipt has none |
| B | Type | Exactly `Income` (money to BRUKN) or `Expense` (money from BRUKN) |
| C | Category | Exactly one of: Sales: pre-order · Sales: D2C · Sales: B2B · Funding / grant · Ingredients · Packaging · Lab testing · Compliance (FSSAI, legal, trademark) · Marketing · Equipment · Delivery and logistics · Software and tools · Travel · Other |
| D | Paid to / received from | Business or person name as printed. For a private person, first name only |
| E | Description | Short and specific: "Whey protein 500 g", "Equinox nutrition + shelf-life test", "Pre-order, 3-pack" |
| F | Amount (₹) | Total actually paid, as a number, no ₹ sign or commas. Convert other currencies only if the receipt shows the INR amount; otherwise ask |
| G | GST included (₹) | GST amount if the receipt shows it, else 0 |
| H | Payment method | UPI · Card · Bank transfer · Cash · Wallet · Other |
| I | Reference / UTR | UPI ref, UTR, invoice or order number |
| J | Receipt | Drive link to the uploaded receipt file, or "In chat, not uploaded" |
| K | Logged on | Today's date, `YYYY-MM-DD` |
| L | Logged by | `Claude` |
| M | Notes | Anything odd: partial payment, refund, split bill, friends-and-family sale |

## Steps

1. **Read the receipt.** Extract date, amount, GST, payee/payer, items, payment method and reference. Decide Income vs Expense from the user's side: money leaving BRUKN is Expense.
2. **Check it is BRUKN money.** Personal spending does not go in. If unclear, ask one short question.
3. **Check it is a payment, not a quote.** A quotation or proforma is not logged until the user says it is paid.
4. **Look for duplicates.** `get_values` on `Ledger!A2:I`. If the same reference, or the same date + amount + party, is already there, tell the user and don't add it again.
5. **Upload the receipt file** (image or PDF from the chat) to the Receipts folder with Drive `create_file`, `parentId` = the folder above, `disableConversionToGoogleType: true`, title `YYYY-MM-DD · Party · ₹Amount`. If the file can't be uploaded (pasted text, email body), write "In chat, not uploaded" in column J.
6. **Append one row** with `append_values`, range `Ledger!A:M`, values in the column order above. Several receipts → several rows in one call.
7. **Verify.** Read back the appended rows and `Summary!A3:B7`.
8. **Reply in two lines:** what was logged (date, party, ₹amount, category) and the new totals (money in, money out, net), with the sheet link.

## Rules

- **Never invent a value.** If the amount or date can't be read, ask; leave other unknown fields blank.
- **Never write card numbers, bank account numbers, full UPI IDs, phone numbers or addresses** into the sheet. A last-4 or "UPI" is enough.
- **Don't edit or delete existing rows** unless the user asks. A refund is a new row (Type Income for money back, Note "refund of …").
- **Don't touch the Summary, Lists or Month column.**
- Ask at most one question at a time, and only when a required field (date, amount, type) is unclear.
