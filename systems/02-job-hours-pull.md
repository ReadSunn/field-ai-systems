# Job hours pull

- **For:** job cost tracking in the industrial group at the contractor I work for
- **Stack:** JavaScript (in-page runner), Python (openpyxl), QuickBooks Time, Excel
- **Status:** in use for periodic refreshes, and somebody has to be there when it runs. The fully hands-off version is waiting on an API token that only an account admin can create.

## The problem

Every job has bid hours on the job tracker. The actual labor hours live in our time tracking system (QuickBooks Time), with a job code for each job. Getting the actuals next to the bid meant running the project report by hand, one job at a time, for a few hundred jobs.

## What I built

It's a small toolkit with two halves. The first half is a runner that drives the time system's own project report. It's a script that gets injected into the report page, and for each job it picks the matching job codes, runs the report and reads the total.

The second half is a few Python scripts around it. One reads the job list off the tracker, one checks the tracker's layout before anything gets written, and one writes the hours back. The writer does a dry run unless you tell it otherwise, and it has guards for a shared file that other people have open.

```mermaid
flowchart LR
  A[Job list from the tracker] --> B[In-page runner]
  B --> C[Project report, one job at a time]
  C --> D[Checkpoint after every job]
  D --> E[CSV export]
  E --> F[Compare to bid hours]
  E --> G[Write back, dry run first]
```

There's also an API version of the pull that's written and just sitting there. The token it needs is behind an admin-only setting, and I'm not an admin on that account.

## What broke

### Which job codes count

Some jobs have phase codes that share the job's number. Selecting everything that matched double counted, because the tracker already carries each phase as its own row. I settled it with one job where I already knew what the total should be under each rule. Exact match was right, and that job is now the one I check every run against.

### Stale reads

The runner only takes a total when it can prove the number changed from the last report. Two jobs in a row with the same total look exactly like a report that didn't refresh, so those get flagged as suspect. To clear them I pull each suspect again with the known job in between, so every report follows a different number. On the last full run 30 jobs got flagged and all 30 came back fine. At least one pair really was a tie.

### A hidden browser tab runs slow

With the browser pane hidden, Chromium throttled the page's timers and the pull went from about 10 seconds a job to 30 and then 90. Running the runner's sleep through a Web Worker timer fixed it, since worker timers don't get throttled when the page is hidden. After that it held about 9 seconds a job with the pane out of sight.

### The app restarted in the middle of a run

The run was about three quarters done when the desktop app hosting the browser pane restarted. The per-job checkpoint in the browser's local storage made it, but the sign-in didn't, and the signed-out page redirects to a different origin where you can't read that storage. A static page on the same origin (robots.txt) doesn't redirect, so I was able to read the checkpoint from there. The next version will write results to disk every 25 jobs.

### Checking totals at every step

Counts and hour totals get compared at each hop, from the browser checkpoint to the raw file to the CSV to the database. They matched to the hundredth of an hour. It's one line per hop and I don't have to wonder whether an export dropped rows.

## One I got wrong first

The first look at the data said bid hours matched actual hours to the hour on more than half the jobs, and I wrote down that somebody must be overwriting the bid at billing time. I hadn't tested that. A second source (the file dates on the estimates and the daily crew sheets) showed the bids were written days before the work started. The simple explanation was the right one. Small jobs get bid in whole shifts and take whole shifts. I pulled the note after that.
