Upload Bank Statements is where Finance adds the statements of our cards and bank accounts. You upload one CSV file, and Airtable creates one transaction for each line in it, ready to be reconciled.

**Where to find it:** open Airtable, go to Finance and click Upload Bank Statements.

---

## 1. Download the CSV from the Bank

Download the statement from the bank in CSV format. A PDF or an Excel file will not work.

**Do not change the name of the file.** For Chase cards, the name includes the card number, and it is used to check that you uploaded the right card.

---

## 2. Fill Out the Form

The fields with a red star are required.

- **Associated Staff:** the person who has to reconcile the expenses. It is usually the person who holds the card. Click the plus and search for the name.
- **Period:** the month of the statement, with the year first. For example, 2026-12. If the month is not there, write it to create it.
- **Type:** the card or bank account the file comes from. Each bank has a different file, so the type has to match.
- **CC Last 4 Digits:** it only appears when the type is Chase (Credit Card). Write the last four digits of the card.
- **CSV:** drop the file here, or click to find it on your computer.

**Upload one card at a time.** If you have two cards, fill out the form twice.

---

## 3. Which Types Work

| Type | Imports automatically |
|---|---|
| Chase (Credit Card) | Yes |
| Bank of America (Visa) and (Mastercard) | Yes |
| The Chase and Bank of America checking accounts with a number in their name | Yes |
| Airwallex | Yes. Only the payments with status Paid. |
| Revolut | Yes. Only the completed ones. Use the Revolut Business account transactions export. |
| Any other type | No. The statement is saved, but no transactions are created. |

---

## 4. Upload It

Check everything and click Upload Statement.

To start again, click Clear form.

---

## 5. What Happens Next

- The transactions are created automatically. It can take a few minutes.
- The associated staff gets an email with the number of expenses they have to reconcile, and their link to the <a href="tutorial.html?id=reconciliation-app" target="_blank" rel="noopener">Reconciliation App</a>.
- Lines that were already imported before are skipped, so an expense is not created twice.

To check that it worked, go to <a href="tutorial.html?id=bank-statements" target="_blank" rel="noopener">Bank Statements</a> and open the statement.

**Two words to know in the descriptions:**

- **SUSPECTED DUPLICATE:** the line looks the same as another one, but it is not certain. Check it, and delete it if it is repeated.
- **REFUND:** money that came back to the card. The amount is negative.

---

## 6. If Nothing Was Imported

If the statement has no transactions after a few minutes, check these:

1. The type matches the bank of the file.
2. For Chase, the last four digits are the same as in the name of the file.
3. The file is the original CSV from the bank, and it is only for one card.

Then go to <a href="tutorial.html?id=bank-statements" target="_blank" rel="noopener">Bank Statements</a>, delete that statement, and upload it again. If it still does not work, send a <a href="tutorial.html?id=tech-ticket-system" target="_blank" rel="noopener">tech ticket</a>.
