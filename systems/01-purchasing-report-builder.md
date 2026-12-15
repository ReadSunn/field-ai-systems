# Purchasing report builder

- **For:** the admin group at the industrial contractor I work for
- **Stack:** Power Automate, Office Scripts (TypeScript), Excel, SQL Server stored procedures, Teams
- **Status:** live. Changes come in as requests from the people who use it.

## The problem

Purchasing runs through an internal Power Apps app that a coworker built and owns. All the data was in there, but the admin group was still putting their purchase, invoice, line item and job cost reports together by hand. What they wanted was to pick some filters in the app and get a finished Excel report back.

## What I built

There are two pieces. The first is a report builder workbook. One Office Script (about 4,800 lines as of November 2026) renders any of the report types from the data tables in the workbook, and a second smaller script loads those tables. The second piece is a flow that a button in the app kicks off with the user's filters.

```mermaid
flowchart LR
  A[App button with filters] --> B[Power Automate flow]
  B --> C[Four SQL stored procedures]
  C --> D[Copy the report template]
  D --> E[Loader script fills the data tables]
  E --> F[Share link sent to the user in Teams]
  F --> G[User opens the file and clicks BUILD]
```

The flow only loads the data. The report itself gets drawn when the user clicks BUILD, so they can rebuild with different filters without going back to the database. Later on I changed it so every build lands on its own worksheet tab, and building the same report with the same filter just refreshes that tab.

## What broke

### A voided PO blew up a report

One report was showing 4 purchase orders when there were only 3, and the grand total was many times what it should've been. Turned out the loader was writing every row it got from SQL into the data tables, voided ones included, and everything downstream counted them.

I fixed it in the loader and left the render script alone. Every report's data goes through the loader, so dropping the dead rows there fixed all of them at once.

The first fix didn't do anything though. The loader ran, the log showed it ran, and it dropped zero rows. I'd matched on a short list of exact column names like "Status" and "PO Status", and the real columns coming out of the stored procedures had other names that just ended in "Status". The second version treats any column named "status" or ending in " status" as a status column, and drops the row if any of them has a dead value. It skips names like "Status Date" on purpose. That one went out with 12 unit tests that run outside of Excel, including the real column names and a table with two status columns.

Now I check the real column names in the data before I write a filter.

### "Script not found" for everybody but one account

The flow worked for the service account and failed for every real user. The connections were set to come from whoever ran the flow, and their own connections couldn't see the script. Pinning all four connectors to the service account's connections fixed it.

### The report opened blank and BUILD did nothing

The share link was getting created as view-only, and Excel turns off script buttons for anybody who's read-only. I switched the link to edit access and that was it.

## How changes go out

Every change gets tested on a copy of the workbook first. After the script is pasted into the live template I compare a hash of what's deployed against the file I tested, run through an acceptance table of cases, and keep the old script so the change can be put back.

## Limits

I'm a maker in this tenant, not an admin. I can't see flows that haven't been shared with me, so figuring out somebody else's flow starts with asking them for co-owner access. The app itself isn't mine to edit.
