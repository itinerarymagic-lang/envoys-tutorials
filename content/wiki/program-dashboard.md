# Program Dashboard

**Primary field:** Dashboard Link

School-facing documents and resources linked to a program — proposals, websites, rooming lists, contracts, travel policies, hotel information, flight documents, and more. One record per document per program. The Document Type field selects from a fixed list of recognized document types; if a type isn't listed, use “Other” and set a name in Optional Document Name.

## Fields

| Field | Type | Description |
|---|---|---|
| **Dashboard Link** | formula | Concatenates the Programs field, a space, and the Document field. |
| **Programs** | link → Programs | The Program this document belongs to. |
| **Resource Name** | singleSelect | Type of document.<br>Options: Program Proposal · Program Website · Program Deadlines · Registration Status Dashboard · Registration Form Preview · RAMPs · Pre-Departure Resources · Want to be prepared for your program? Click here · Program Photo Album · Faculty Hour-by-Hour Schedule · Program Contract · Travel Policies · Code of Conduct · Participant Agreement Students · Participant Agreement Adults · Rooming List · Hotel Information · Final Flight Information and Tickets · Emergency Flight Disruption Protocol · Other \| Website · Website Photo 1 · Website Photo 2 · Website Photo 3 · Pricing Line · Packing List · Other \| Dashboard |
| **Resource Description** | formula |  |
| **Other \| Resource Name** | singleLineText | Free-text name used when Document Type = "Other". Do not include the program name — it's added automatically in the primary field. |
| **Other \| Resource Description** | singleLineText | Custom description for "Other" document types. Overrides the auto-description formula. |
| **Resource Link** | multilineText | Document required info (Google Drive, Canva, external link, etc.). |
| **Active in Dashboard** | checkbox | Check once this document has been shared with the school or is live in the dashboard. |
| **Created** | createdTime |  |
| **Manual sort** | manualSort |  |
| **Utilities \| Sort Key** | singleLineText | System field — do not edit or delete. Text copy of the Manual sort field (drag-and-drop order set in the Program Dashboard & Documents interface) so the Softr School Portal can order resources the same way. Softr can't read manualSort fields directly. |

## Related tables

- **Programs** — each document belongs to one program

## Notes

- This table is for **school-facing** resources for the creation of program dashboards.
- The Description formula auto-fills a standard explanation for each recognized Document Type. Only fill in Optional Description if you selected “Other” and want a custom description. If a new recurring type is needed, contact system Administrator to add.
- The Program Document primary field automatically prepends the program name — do not include it in Optional Document Name.
