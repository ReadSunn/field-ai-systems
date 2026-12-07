# Training and certification expiry notices

- **For:** the safety group and industrial supervisors at the contractor I work for
- **Stack:** Power Automate, Office Scripts (TypeScript), Excel, a shared mailbox
- **Status:** the training records workbook is in the safety group's hands. The notice flow is built and verified on test data, and it stays off until two changes are in.

## The problem

Field crews carry a stack of required trainings and certifications, like client site trainings, fall protection, lift certifications and fit tests, and they all expire on different dates. The record was a weekly report out of the training system, and chasing down what was about to expire was done by hand.

## What I built

Three things. The first is a training records workbook with a roster, a sign-in log and a tab for each employee showing their courses, client trainings, certifications and a status for each expiry. It covers about 40 people. The second is a set of scripts that read the weekly training report and work out what's coming due. The third is a flow that emails notices on a ladder.

```mermaid
flowchart TD
  A[Weekly report from the training system] --> B[Scripts update the records workbook]
  B --> C{Days until expiry}
  C -->|45 and 30| D[Email the employee, copy safety]
  C -->|15| E[Same, plus the supervisor]
  B --> F[Monday digest of expired and not met]
```

The notices go out from a shared mailbox instead of my own account.

## Decisions

### The flow reads the whole report batch itself

The first design counted on a person keeping a combined export up to date, and a column that was supposed to get filled in sat empty for weeks. Stuff failing without anybody noticing is exactly what I was trying to get rid of, so the flow is being changed to read every report in the batch and build its own picture. That's the first of the two changes left.

### No notices off stale data

A notice system running off last month's report tells people their training is expiring after they've already renewed it. So the flow will check how fresh its source is and hold off if it's too old. That's the second change.

### The layout is the safety lead's call

I built version one and then walked through it with the safety lead over the phone. The layout stood with one addition. He decides how it's organized from here.

## What broke

The original scripts got lost when the session they were built in was purged. I rebuilt them and validated the logic again. Since then I save everything I build somewhere outside the session it was made in.
