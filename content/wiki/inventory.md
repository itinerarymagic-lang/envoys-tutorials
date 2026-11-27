# Inventory

**Primary field:** Object ID

Tracks Envoys inventory: company payment cards held by field staff and HQ staff, and later other items (devices, IDs, equipment). Object ID is entered as "Type - Identifier".

## Fields

| Field | Type | Description |
|---|---|---|
| **Object ID** | singleLineText | Type + Identifier, e.g. 'Chase Card - 0971'. Entered as plain text (primary field cannot be a formula via API). |
| **Category** | singleSelect | Options: Payment Card · Device · ID · Other |
| **Type** | singleSelect | Options: Chase Card · Revolut Card · BOA Card · ink · INK Business Premier · Visa · Visa Signature Business |
| **Identifier Digits** | singleLineText | Last 4 digits of a card, SSN, or other serial number. |
| **Cardholder Name on Card** | singleLineText | Name printed on the card, as written. |
| **Card Expiration** | date |  |
| **Person Currently with the Card** | link → Field Staff Profiles | Field Staff Profiles record of the person who currently holds the item. |
| **Status** | singleSelect | Options: Active · Lost · Cancelled · Functional · Broken/Retired |
| **Notes on Item** | multilineText |  |