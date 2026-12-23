# EDI-Invoice-Tracker
This is an Excel workbook and SQL for keeping track of invoices sent through EDI (Electronic Data Interchange). It brings payment status, EDI acceptance, rejection follow-up and vendor onboarding into one place, so that anyone on the team can see which invoices need attention and who is looking after them. It needs no macros, add-ins or external connections.

What is in the workbook

The Tracker sheet is where most of the daily work happens. Each row holds one invoice, with its vendor, dates, amounts, PO number, first EDI status, ticket and owner. The workbook calculates the outstanding balance, payment status, days late, SLA result, duplicate check and vendor details from what has been entered. Totals for amounts invoiced, paid, outstanding and overdue are shown at the top of the sheet.

The Summary sheet gives a wider view of how things are going. It counts accepted, rejected and pending documents, works out the rejection rate and SLA performance, and reports duplicate invoices, ERP postings and vendors who are not yet on EDI. It also breaks rejections down by reason and counts documents received each month.

The Vendors sheet is the master list of suppliers, showing whether each one is EDI enabled, which service provider they use and what stage of onboarding they have reached. The Testing sheet records test scenarios with their expected and actual results, and marks each as a pass or fail. The SOP sheet sets out the steps to follow when an invoice is rejected.

How to use it

Start by adding your suppliers to the Vendors sheet. Then enter each invoice on the Tracker sheet, taking care to type the vendor name exactly as it appears in the vendor list. If the names do not match, the vendor will show as "Not in master". Enter values only in the input columns and leave the calculated columns as they are. When adding a new row, copy the formulas down from the row above.

The first EDI status can be Accepted, Rejected or Pending, and is chosen from a drop-down list. The rejection reason and ERP posting fields also have drop-downs. The current date updates automatically, so overdue invoices and open SLAs are reassessed whenever the workbook recalculates.

Handling rejected invoices

A rejected invoice is due to be resolved within two days of the date it was received. The result shows as Open while there is still time, Met if it was resolved by the due date, and Breached if it was resolved late or remains unresolved after that date.

When a rejection comes in, record the reason, raise a ticket and tell the vendor what needs to be corrected. Once the invoice has been resent and accepted, confirm that it has been posted in the ERP system, enter the resolution date and close the ticket. Anything past its SLA date should be escalated.

Things to keep in mind

The invoiced, paid and outstanding totals at the top of the Tracker sheet currently cover rows 10 to 21 only. If you add invoices below row 21, extend those formulas so the new entries are included. The other summary calculations read up to row 59.

The duplicate check compares invoice IDs, so the same invoice entered under a different ID will not be flagged.

The workbook comes with sample records to show how it works. Replace them with your own data before using it, and avoid committing real vendor or payment information to a public repository.

Things to keep in mind

One test scenario, TC-03, currently fails because an invoice sent twice was accepted. Until this is resolved, check for duplicates before posting or paying an invoice.
