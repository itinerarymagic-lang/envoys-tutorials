# Program Meetings

**Primary field:** Meeting Name

Scheduled meetings tied to a program. One record per meeting. The Meeting Type field drives the suggested date formula — each type has a fixed timing window relative to Program Start or End Date, calculated automatically and displayed as a suggestion in PROPOSED | Meeting Date. The actual scheduled time is always entered manually in SET | Meeting Date.

## Fields

| Field | Type | Description |
|---|---|---|
| **Meeting Name** | formula | Auto-generated: Meeting Type (or Optional Name if "Other") \| Program Name. Primary display identifier. |
| **Programs** | link → Programs | The Program this meeting belongs to. |
| **Program Start Date (from Programs)** | lookup |  |
| **Program End Date (from Programs)** | lookup |  |
| **Program Name** | lookup | Program Name from the linked Program. |
| **Meeting Type** | singleSelect | Type of meeting. Determines the suggested date offset and intended attendees. If other, use next field to name it.<br>Options: PT/EM Program Handover Meeting · Program Kickoff Meeting · Introduction Meeting · Orientation Meeting · Staff Remote Preparation Meeting · Team Traveling Meeting · Program Handover Meeting · Faculty Logistics Meeting · Staff Debrief Meeting · Other |
| **Optional Meeting Name** | singleLineText | Free-text name used when Meeting Type = "Other". Appears in the Meeting Name formula instead of the type. |
| **DELETE - PROPOSED \| Meeting Date** | formula | This is the suggested date for the meeting based on the appropriate times established beforehand. This is a suggestion only and a SET DATE must be inputed. |
| **SET \| Meeting Date** | dateTime | The actual scheduled date and time. Source of truth. All times in Bogota time (Colombia / EDT). |
| **Link to Program Meeting Notes** | url | Link to the meeting notes document (Google Doc or equivalent). |
| **Meeting Participants** | singleLineText | Comma-separated email list of invitees. Paste here before creating calendar invites. |
| **Program Field Staff Assignments** | link → Program Field Staff Assignments | Staff assignments included in this meeting. |
| **Calendar Event ID** | singleLineText | Google Calendar event ID on the Confirmed Program Calendar. Written by the n8n Program Meetings automation. Do not edit. |
| **Calendar Event Link** | url | Link to the meeting in Google Calendar. Written by the n8n Program Meetings automation. |
| **Automation Status** | singleSelect | State set by the n8n Program Meetings automation. Invite sent = booked and invites delivered. Dates changed = the program dates moved after booking; the invite was not moved, check it by hand. Cancelled = the calendar event was cancelled.<br>Options: Invite sent · Dates changed – check invite · Cancelled · Proposed – pending invite · Assign manually |
| **Reminder Sent** | checkbox | Checked by the n8n reminders workflow once the reminder email has gone out (24h before, or 30 min before if booked less than 24h ahead). |
| **Automation Target Date** | date | Date the automation aimed for (Start − 45, Start − 15 or End + 1, shifted off weekends, holidays and blackouts) before looking for free time. Used to detect when program dates move after booking. Written by the n8n Program Meetings automation. |
| **Automation Note** | multilineText | Notes from the n8n Program Meetings automation: why a meeting moved off its target day, calendars it could not read, or that it was adopted from an existing calendar event. |

## Meeting type timing reference

| Meeting Type | Suggested timing |
|---|---|
| PT/EM Program Handover | As soon as possible after handover |
| Program Kickoff | Immediately after PT handover |
| Introduction Meeting | ~45 days before Program Start |
| Staff Remote Preparation | ~20 days before Program Start |
| Team Traveling Meeting | ~30 days before Program Start |
| Program Handover Meeting | ~21 days before Program Start |
| Faculty Logistics Meeting | ~14 days before Program Start |
| Staff Debrief Meeting | 1 day after Program End |

## Related tables

- **Programs** — meetings belong to a program
- **Program Field Staff Assignments** — staff assignments can be associated with a meeting

## Notes

- PROPOSED | Meeting Date skips weekends and a hardcoded list of Colombian and US holidays through 2027. If the suggested date lands on a holiday it shifts forward to the next weekday.
- SET | Meeting Date is the only authoritative date — use it for calendar invites. Ignore PROPOSED after the real date is set.
- All times in SET | Meeting Date should be entered in Bogota time (America/Bogota / Colombia Standard Time).
