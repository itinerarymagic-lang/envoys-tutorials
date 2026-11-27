# Stripe Payments

**Primary field:** Stripe Charge ID

## Fields

| Field | Type | Description |
|---|---|---|
| **Stripe Charge ID** | singleLineText | Stripe charge.id (ch_...). Unique — n8n uses it to skip duplicates. Do not edit. |
| **Paid At** | dateTime | Date and time Stripe recorded the successful charge. |
| **Envoys Charge** | formula | Shows Amount for ACH, or Amount divided by 1.04 for Card payments. |
| **Amount** | currency | Gross amount the payer paid (charge.amount / 100). Rolls up into Total Paid on School Participant Profiles. |
| **Stripe Fee** | currency | Stripe processing fee from the balance transaction. |
| **Net** | currency | Amount minus Stripe Fee — what lands in the Envoys Stripe balance. |
| **Payment Method** | singleSelect | From payment_method_details.type.<br>Options: Card · ACH · Other |
| **Payer Name** | singleLineText | Name on the card / bank account (billing_details.name). |
| **Payer Email** | email | Email entered at checkout (billing_details.email). |
| **Student Name (from form)** | singleLineText | Student name typed by the parent in the payment link custom field, exactly as entered. |
| **Description** | singleLineText | Stripe charge description or checkout line item name. |
| **Payment Link ID** | singleLineText | Stripe payment link id (plink_...) the payment came through, if any. |
| **Raw Payload** | multilineText | Full Stripe charge + checkout session JSON, kept so nothing is lost for later parsing. |
| **Program** | link → Programs | Program this payment belongs to. Set by n8n; fix manually if wrong. |
| **Participant** | link → School Participant Profiles | School Participant Profile this payment belongs to. Set by n8n when it can match; otherwise set manually in the matching interface. |
| **Match Status** | singleSelect | Matched = n8n linked Program and Participant. Program Only = Program found, Participant not. Unmatched = nothing found. Manual = resolved by a person.<br>Options: Matched · Program Only · Unmatched · Manual |
| **Match Notes** | multilineText | How n8n matched (or why it could not) — written by the workflow. |