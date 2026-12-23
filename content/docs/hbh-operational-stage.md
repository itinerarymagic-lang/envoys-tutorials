HBH Operational Stage is the main page for OPS. Here you work on each program's hour by hour (HBH), its bookings and its costs.

**Where to find it:** open Airtable, go to OPS and click HBH | Operational Stage.

---

## Select a Program

Search for the program and select it. The buttons take you to other pages:

- **Booking & Payment Tracker**
- **Vendor Payments**
- **Program Details Dashboard:** opens the details of this program.

---

## Program Details | SOT

These are the program's status, dates and number of participants. They come from the source of truth (SOT), so you cannot edit them here. To change them, go to <a href="tutorial.html?id=programs" target="_blank" rel="noopener">Programs</a>.

**Participants | Gender Distribution** shows how many people are going on the trip. The information comes from Jotform and can have errors, so check it before you use it.

---

## Program Financials

This table shows the costs by category. At the beginning, the budget, the forecast and the quote are the same. They change as you work on the program.

- **Budget:** the original plan from the Itinerary & Budget sheet. We used it to give the school a price, so its prices do not change.
- **Forecast:** an estimate of what we expect to pay. It uses the unit cost and the cost basis of each block.
- **Quote:** the real price. It adds up the Quoted Total Cost of every block, with no formulas. Update it only when you have the final price from a vendor.
- **Reconciled:** what has already been reconciled. You use it when you close the program.

**Cost basis**

The cost basis tells Airtable who to count. This example has 10 students, 2 faculty and 1 staff, and a unit cost of $5:

- **Per Group:** one price for the whole group. $5
- **Per Person:** everyone. $5 x 13 = $65
- **Per Student:** only the students. $5 x 10 = $50
- **Per Adult:** faculty and staff. $5 x 3 = $15

---

## Program Version Numbers

You can edit these numbers. They change the forecast and the budget, but they do not change the source of truth.

They are useful when the number of participants is not confirmed. For example, if you expect a maximum of 20 students, write 20 to see the hotel costs for 20.

**Important:** once the program is in Registration Complete, these numbers must always match the SOT numbers at the top. If they do not, your costs will be wrong.

---

## Operations HBH

Each line is a block. You can see its times, location, category, booking status, payment status, quoted total cost, notes and visibility.

- **Move a block:** click the six dots and drag it. You can move it to another day.
- **Move several blocks:** select them with the checkboxes and drag any of them.
- **Open a block:** click the icon next to its name.

Inside a block:

- **Previous and Next:** go through the blocks in order.
- **Add new record:** creates a blank block in this position.
- **Delete block:** deletes the block forever.
- **X:** closes the block.

---

## HBH Block Info

- **Day and Destination:** you cannot edit them here.
- **Location:** choose it from the list. If it is missing, add it to the destination in <a href="tutorial.html?id=destinations-locations" target="_blank" rel="noopener">Destinations and Locations</a>.
- **Categories:** choose the type of block.
- **Start Time and End Time:** always write them like this: 9:00 AM. Use a colon, a space, and AM or PM in capital letters. These are text fields, so Airtable will not correct them.

---

## Booking Info

**Vendor**

Choose the vendor from the list. The list shows only the vendors linked to that destination. If yours is not there, it is not linked to the destination or it does not exist. To create it, click New vendor and fill in the form.

**Booking Status**

- **Booking Needed:** we need to book it.
- **Reach Out Made:** you contacted the vendor about this block.
- **Dates Blocked:** the vendor is holding the dates for us.
- **Field Booking Needed:** the staff books it in the field.
- **Booking Made:** it is booked.
- **No Booking Needed:** there is nothing to book.

**Payment Status**

- **N/A:** there is nothing to pay.
- **Payment Needed:** we need to pay it.
- **Deposit Made:** we paid a part of it.
- **Full Payment Made:** it is paid.
- **Field-CC:** the staff pays with a card in the field.
- **Field-Cash:** the staff pays with cash in the field.

**Booking Priority** helps you see what you need to book first.

**Costs**

- **Cost Basis and Unit Cost USD:** they create the forecast.
- **Total Forecast Cost USD:** a formula. You cannot edit it.
- **Quoted Total Cost USD:** write the final price from the vendor.
- **Forecast / Quote Difference:** calculated automatically.

For example, the unit cost is $5 per person and there are 10 people. The forecast is $50. If the final price with tax is $57, write 57 in Quoted Total Cost USD.

**Prices in another currency**

1. Write the price in **Local Amount**. The currency is already set by the destination.
2. **Local Amount to USD** converts it automatically.
3. Write that amount in **Quoted Total Cost USD**.

The exchange rate changes, so do this again when you make the payment.

**Payment date and notes**

- **Confirmed Payment Date:** add it when the payment is confirmed.
- **HQ & Staff Notes:** write what the staff needs to know about this block. These notes are internal, and they appear in the staff HBH.

---

## Visibility

- **Notes for School:** the school can see these notes, so write only what they need to know.
- **Visible to School:** the block appears in the faculty HBH.
- **Visible for Staff:** the block appears in the staff HBH. Keep it on for everything, except payments to staff or guides.

---

## Additional Information

- **Program Notes and Itineraries & Budgets Document:** click Open to go to each one.
- **Preparation Days Scouting Notes for Field Staff:** explain what the staff needs to prepare. S&R uses it to decide how many prep days the program needs. Click "When are prep days needed?" to see the reasons.
- **Flights:** the flight notes from the pod, and the arrival and departure flights.
- **Internal Flights:** OPS requests them. Click Internal Flight Request and fill in the form for the Flights team.
- **Associated Costs:** the costs that are not in the HBH, such as essentials, preparation days and staffing.

---

## OPS Support Google Sheet

Use it when someone external, such as a country coordinator or a DMC, helps you with the HBH.

1. Click **Create External HBH Document**. It creates a Google Sheet with the current HBH.
2. Wait until the link appears in OPS Support Google Sheet.
3. Teach the person how to use the sheet before you share it. If they do not follow the rules, it may not sync correctly.
4. When they finish, check the sheet and click **Sync External**. The changes go back to Airtable.
5. Check **Last Sync** to see when it was last updated.

---

## OPS Actions

Each action has a description, its requirements and a button. We will keep adding more.

**Generate Hotel Documents** creates the Hotel Information Document and the Rooming List in the Field Program Folder, and sends them to the OPS Lead by email. It needs:

- The Field Program Folder link in the program
- A vendor, with its name and own website, in each accommodation block
- The room distribution in the notes of each accommodation block, such as "4 double girls, 3 double boys, 2 single faculty, 1 single staff"
- The POD | OPS Lead, with an email in <a href="tutorial.html?id=hq-profiles" target="_blank" rel="noopener">ENVOYS HQ Profiles</a>

Before you click any action, read what it does and check that you have everything it needs.
