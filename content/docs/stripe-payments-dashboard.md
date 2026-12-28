The Stripe Payments Dashboard connects every Stripe payment to a program and a student. Use it to find payments that were not linked, and to keep the payment status of each student up to date.

**Where to find it:** open Airtable, go to EM and click Stripe Payments Dashboard.

**Before you start:** review <a href="tutorial.html?id=program-participants" target="_blank" rel="noopener">Program Participants</a> first. This page uses the same list of students, so any mistake there will also appear here.

---

## 1. Select What to Review

Use the program selector at the top. You have two options:

- **Payments with no program:** the first option in the list. These payments are not linked to any program.
- **A program:** search for it by name to see its students and its payments.

---

## 2. Payments with No Program

Each row is one payment. You will see the student's name as the parent typed it, the match status, the amount, the method, the date, the description, the payer and the match notes.

The match notes are written by AI. They tell you what the issue is. For example, "Program: no match. Participant: skipped (no program)" means that no program with that name was found in Airtable, so the student was not searched either.

This usually happens because:

- The program has not been created in Airtable yet.
- It is not an Envoys program, but it was paid through Envoys.

---

## 3. Send a Payment to Its Program

1. In Send to program, search for the program and select it.
2. Click Send.

The payment moves to that program and its match status changes to Program Only. Now select that program at the top and link the student there (see section 7).

**To send several payments to the same program:** select their checkboxes, search for the program and click Connect.

**Be careful with Delete:** when you select payments, you will also see a Delete button. It deletes the payments from Airtable. Do not use it to clear payments that you could not match.

---

## 4. Slack Alerts

The Slack channel stripe-payment-alerts sends a message when a payment needs to be reviewed. For example, when it is not connected to a program or a student, or when the name that the parent typed is different from the registered name. When you see an alert, come to this page and fix it.

---

## 5. Registered Students

When you select a program, the first table shows all of its registered students, with their date of birth, payment status and total paid. It is a live version of Program Participants.

Students in yellow do not have any payments linked yet.

**When the school was invoiced for the whole group,** use the two buttons above the table:

- **School Invoiced | Deposit Paid:** changes every student to Partial Payment Made.
- **School Invoiced | Full Payment Made:** changes every student to Full Payment Made.

These buttons change all the students in the program at once, and they do not ask you to confirm.

---

## 6. Stripe Payments

The second table shows the payments of the program, and the student that each one is linked to. Check the match status:

- **Matched:** the payment was linked automatically.
- **Manual:** someone linked the payment.
- **Program Only:** the program is linked, but the student is missing.
- **Unmatched:** the payment could not be linked.

At the top of the page, To link shows how many payments still need to be linked.

---

## 7. Link a Student

If the linked participant is empty, link it manually:

1. In the Linked participant column, select the student.
2. Click Link.

The match status changes to Manual. If the student is not in the list, check that they are registered in Program Participants.

---

## 8. Review a Payment

Click the small square with the arrow, next to the name. The payment details open on the right.

- **Program and Participant:** check that they are correct. You can change them here.
- **Match status:** if you change the participant here, change the match status to Manual too. It does not change by itself.
- **Match notes:** write anything you need to remember about this student and this payment. If you do not need the notes, you can delete them.
- **Payment link ID and Stripe charge ID:** Finance uses them to identify the payment.

The amount, the fee, the date and the payer come from Stripe, so you cannot edit them.

---

## 9. Update the Payment Status

1. Open the payment, and click Open student, next to the participant. You can also click the student's name in the first table.
2. Check the payments linked to that student, at the bottom.
3. Change the Payment status: Payment Pending, Partial Payment Made, Full Payment Made or Other.

Linking a payment does not change the payment status, so remember to update it.

**If the total paid looks different:** for card payments, the Registered students table shows the total without the 4% card fee. The student's details show the full amount that was paid.

---

## 10. Final Check

- To link is 0.
- Every payment has the correct student.
- Every student has the correct payment status.

If something does not look right, send a <a href="tutorial.html?id=tech-ticket-system" target="_blank" rel="noopener">tech ticket</a>.
