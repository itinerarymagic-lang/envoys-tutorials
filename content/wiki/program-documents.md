# Program Documents

**Primary field:** Documents ID

Connecting table of internal operating documents linked to a program -- Hotel Information Documents, Rooming Lists, RAMPs, flight estimates and proposals, TLTs, and ticket issue documents. One record per document per program. Enables us to have a non-restrictive number of associated documents to a program.

## Fields

| Field | Type | Description |
|---|---|---|
| **Documents ID** | formula | Concatenates the Programs field, a space, and the Document field. |
| **Programs** | link → Programs | The Program this document belongs to. |
| **Docuemnt Name** | singleSelect | Type of internal document.<br>Options: Other · Hotel Document Information · Rooming List · Field RAMP · Destination RAMP · Medical RAMP · Flight Estimate · Flight Proposal · TLT · Flight Ticket Issued Document |
| **Document Link** | url | URL of the document in Google Drive, FPF, or external storage. |
| **Last Update Timestamp** | lastModifiedTime |  |
| **Document Ready** | checkbox | Check once this internal document has been shared externally (e.g. Hotel Document sent to school, RAMP shared with risk team). |
| **Document Optional Name** | singleLineText | Optional name for Other document type. |
| **Document Notes** | richText |  |

## Related tables

- **Programs** -- each document belongs to one program

## Notes

- This table is for **internal operational documents** (RAMPs, Hotel Information Documents, TLTs, flight docs). School-facing resources go in **Program Dashboard**.
