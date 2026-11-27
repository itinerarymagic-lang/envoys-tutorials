# Field Staff Profiles

**Primary field:** Staff ID

Directory and compliance record for all Envoys field staff — certifications, availability, payment preferences, personal emergency contacts, and expertise. One record per staff member. Program Field Staff Assignments link here when staff are assigned to a program.

## Fields

| Field | Type | Description |
|---|---|---|
| **Staff ID** | formula | Concatenates First + Middle + Last Name. Primary display identifier. |
| **Full Name** | formula | Same as Staff ID — mirrors the name for display in linked fields. |
| **Email** | singleLineText | Email address. Used for contract delivery and pre-program communications. |
| **Staff Type** | singleSelect | Role category for this staff member.<br>Options: Field Staff - Localist · Field Staff - Globalist · HQ · Program Adult Assistance |
| **Magiclink** | url |  |
| **Softr User Created Time** | date | Next availability start date (approximate). |
| **Softr User Last Seen Time** | dateTime |  |
| **First Name** | singleLineText | First name. |
| **Middle Name** | singleLineText | Middle name (optional). |
| **Last Name** | singleLineText | Last name. |
| **Phone Country Code** | link → Countries | Country code for this staff member's WhatsApp number. |
| **Phone Number** | phoneNumber | WhatsApp contact number (excluding country code) with no dashes or spaces. Single number string. Primary communication channel on program. |
| **CV** | multipleAttachments | Staff member's curriculum vitae. |
| **Sex (match travel document)** | singleSelect | Sex as it appears on the travel document. Required for flight bookings.<br>Options: Female · Male · Other/Unspecified/Undetermined |
| **Staff Tier** | singleSelect | Internal seniority/experience tier used in compensation and assignment decisions.<br>Options: Category 6 · Category 5 · Category 4 · Category 3 · Category 2 · Category 1 · Not Available · Blocked · Other · DMC Staff |
| **Country Coordinator Status** | singleSelect | Whether this staff member is designated as a Country Coordinator.<br>Options: Prospect · CC Designated · No |
| **CC Destinations** | link → Destinations | Destinations where this staff member serves as Country Coordinator. |
| **Date of Birth** | date | Date of birth. Used for background check and compliance purposes. |
| **Highest Medical Training** | singleSelect | Highest level of medical certification held.<br>Options: None · WFR · WFA · CPR & First Aid · Other |
| **Medical Training Certification Expiration Date** | date | When the medical certification expires. |
| **Medical Certification Expiry Status** | formula | Shows if First Aid certificate is valid, expired, or missing based on today's date. |
| **Background Check** | multipleAttachments | Background check document. |
| **Background Expiration Date** | date | When the background check expires. |
| **Background Check Expiry Status** | formula | Indicates if the background check is missing, expired, valid, or expiring within 183 days. |
| **Life Guard Certification?** | singleSelect | Whether this staff member holds a lifeguard certification.<br>Options: No ·  · Yes |
| **Lifeguard Certificate** | multipleAttachments | Lifeguard certificate document. |
| **Lifeguard Certificate Expiration Date** | date | Certificate expiry date. |
| **Lifeguard Certificate Status** | formula | Indicates if the lifeguard certificate is missing, expired, valid, or expiring within 183 days. |
| **Passport** | multipleAttachments | Passport scan. |
| **Passport Number** | singleLineText | Passport document number. |
| **Passport Expiration Date** | date | Passport expiry date. |
| **Passport Expiration Status** | formula | Shows if the passport is missing, expired, valid, or expiring within 183 days based on today's date. |
| **Driver License** | multipleAttachments | Driver's license scan. |
| **Driver License Expiration Date** | date | License expiry date. |
| **Driver License Status** | formula | Returns "Valid", "Expired", "Missing Document", or expiry warning. |
| **T-Shirt Size** | singleSelect | Shirt size for SWAG orders.<br>Options: XS · S · M · L · XL |
| **Payment Currency** | link → Currencies | The currency this staff member prefers to be paid in. |
| **Current Daily Rate** | currency | Default daily rate in the staff member's preferred payment currency. Used as a starting point for salary negotiation. |
| **Rate USD** | formula | Current daily rate expressed in USD. Maintained in parallel for cross-currency comparison. |
| **Experience in Destinations** | link → Destinations | List the countries where you have experience leading Educational Groups. |
| **Languages** | multipleSelects | Languages this staff member speaks. Used for assignment matching in multilingual destinations.<br>Options: Afrikaans · Amazigh · Amharic · Arabic · Bahasa · Cantonese · Darija · Darl · Dutch · English · Ewe · Ewe & Twi · French · German · Greek · Hindi · Indonesian · Italian · Japanese · Kinyarwanda · Korean · Latin · Mandarin · Nepali · Other · Polish · Portuguese · Romanian · Russian · Spanish · Vietnamese |
| **Theme Preference** | richText | Educational themes or program types this staff member is most interested in. |
| **Location** | singleLineText | City of residence. |
| **Residence Address** | richText | Full mailing address. Used for SWAG, CC shipping and any other mailing. |
| **Country of Residence** | link → Countries | Country where the staff member currently lives. |
| **Profile Description** | multilineText | Bio or profile summary used in school-facing materials. |
| **Field Staff Photo** | multipleAttachments | Profile photo. Used in school-facing staff profiles and SWAG. |
| **Able to drive?** | singleSelect | Whether the staff member can drive a vehicle on program.<br>Options: Yes · No |
| **Swimming Ability** | singleSelect | Swimming competency level.<br>Options: Advanced · Intermediate · Basic · None · Other |
| **Allergies & Dietary Restrictions** | richText | Staff member's own dietary needs or medical requirements relevant for field deployment. |
| **PEC Name** | singleLineText | Personal Emergency Contact full name. |
| **PEC Country Code** | link → Countries | Country dialing code for the emergency contact's phone. |
| **PEC Phone** | phoneNumber | Emergency contact phone number. |
| **Assigned Programs** | link → Program Field Staff Assignments | All program assignments for this staff member. |
| **I&B Built** | link → I&B Requests | I&B Requests where this staff member is the I&B Builder. |
| **Statements** | link → Statements | Expense statement records for this staff member. |
| **Associated Expenses** | link → Transactions | Transaction records linked to this staff member's expense reports. |
| **Pending Associated Expenses** | count | Count of linked transaction records. |
| **Total Associated Expenses** | count | Total count of all linked transaction records (pending and completed). |
| **Is Admin** | checkbox |  |
| **Career Ladder Folder** | url | Link to this staff member's folder in Google Drive (FPF or equivalent). |
| **Has Medical Kit?** | singleSelect | Whether this staff member is qualified to serve as a Resource Coordinator on program.<br>Options: Yes · No |
| **Has Radios?** | singleSelect | Whether this staff member is qualified to serve as an Experience Manager.<br>Options: Yes · No |
| **Has SPOT?** | singleSelect | Whether this staff member currently has an Envoys SPOT Device.<br>Options: Yes · No |
| **SPOT ESN Number** | singleLineText | If you have a device, retrieve the ESN number by looking at the sticker located on the rear or underneath the battery compartment cover of the device |
| **Other Equipment** | singleLineText | Please list other equipment such as smoke detectors. |
| **Has Credit Card?** | singleSelect | Whether this staff member can serve as a Localist (local country expert) on program.<br>Options: Yes · No |
| **CC Last 4 Digits** | number |  |
| **Revolut Card** | singleSelect | Wether the staff currently holds a Revolut Card to their name.<br>Options: No · Invitation Sent · Yes |
| **Training Invite Sent** | checkbox | Checked once the staff member has completed onboarding/training. This is the Global SOT field different from individual staff assignments, as that field is connected to formulas that determine salary. |
| **Training Completion Date** | date | Date training was completed. |
| **Gusto Set Up** | checkbox | Whether this staff member currently has active Softr access. |
| **Has SWAG?** | singleSelect | Options: Yes · No |
| **Staff Availability Observation** | richText | Notes on general availability patterns — semester schedules, known blackouts, commitments. |
| **Payment Detail Notes** | richText | Notes on payment preferences, bank details, or any special instructions for paying this staff member. |
| **Preferred Name** | singleLineText |  |
| **ENVOYS HQ** | link → ENVOYS HQ | If this field staff member also has an HQ record, link it here. |
| **Medical Training Certificate** | multipleAttachments | Upload medical training certificate. |
| **Revolut Card Last 4 Digits** | number |  |
| **Mental Health Training** | singleSelect | If staff has completed a mental health training course.<br>Options: Yes · No |
| **Additional Travel information Details** | richText | List any additional travel information details relevant such as more than one nationality, current visas, travel restrictions, etc. |
| **Training Certificate Link** | url | Link to Training Completion Document |
| **Inventory** | link → Inventory |  |
| **Exchange Rate** | lookup |  |
| **Envoys Risk App Acces** | checkbox |  |

## Related tables

- **Program Field Staff Assignments** — the junction table where staff are assigned to programs with role and salary details
- **Currencies** — payment currency preference
- **Countries** — expertise, residence, emergency contact, phone code
- **Destinations** — destination expertise
- **I&B Requests** — I&B builder assignments
- **Statements**, **Transactions** — expense reconciliation
- **ENVOYS HQ** — cross-reference for dual HQ/field staff members

## Notes

- All four certification status formulas follow the same logic: Missing → Expired → Warning (within 183 days) → Valid. Run a compliance check before assigning staff to a program.
- `SOFTR Permanent Login Link` is system-managed. Do not edit it manually — it is generated by an automation when the record is created.
- The following fields from an earlier version of the schema no longer exist in the live table: Age Preference, Residency Observations, PEC Relationship, PEC Email, Negotiation Notes, Programs (consolidated link).
