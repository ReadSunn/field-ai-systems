# Bid scanner

- **For:** a small industrial company I co-own
- **Stack:** Python, Playwright, the Claude API (a small model to screen, a large one to analyze), python-docx, SMTP, a weekly scheduled run
- **Status:** live. It's been on a weekly schedule since November 2026 and it has missed some weeks. Built on my own time. A new screen and new fit rules went live on December 14, 2026, and "What I built" below still describes the version before that. The last section has what changed.
- **Code:** the analysis pipeline is in [bid-scanner](https://github.com/ReadSunn/bid-scanner).

## The problem

New public and private bid opportunities in Alaska show up as listings with plan sets and spec books attached, and some of those run hundreds of pages. Three partners with day jobs weren't going to read all of them to find the two or three a small crew could actually do.

## What I built

```mermaid
flowchart LR
  A[New listings and their documents] --> B[Tier 1: small model, yes or no]
  B --> C[Tier 2: large model reads the flagged ones in depth]
  R[Fit rules] --> B
  R --> C
  C --> D[Word briefing, ranked by priority]
  D --> E[Emailed to the partners]
```

It runs in two tiers to keep the cost down. A small, fast model reads a short slice of every listing and answers yes or no. Only what it flags goes on to the large model, which reads the specs and writes up the scope, bid date, location and the catches.

Both tiers work from the same fit rules, written in plain language. The test is whether a small crew with rented equipment could do the work itself. Big federal programs that need engineer stamps, tank inspection certifications, bonding or certified welders are a pass. I plan to loosen the rules as the company grows.

It has two modes. The weekly run only looks at listings it hasn't seen before. A full scan rereads everything, a couple hundred listings, and takes a few hours.

What comes out is one Word briefing ranked by priority, and the report script emails it to my partners and me. The unattended weekly run stops short of that because it isn't allowed to send anything. It logs the run, and when something survives it opens a review task for me with anything due inside ten business days at the top.

## What broke

### A broken API key looked like a quiet week

The key in the config lost its first character. Tier 1 is built to flag a listing when it isn't sure, so every call errored, every project got flagged, and tier 2 found nothing relevant. The run finished and probably emailed my partners a briefing saying there was nothing to bid. That pattern is a check in the run procedure now. If everything's flagged and nothing's relevant, the run failed and the results don't get reported as real.

### "Logged in" was just a print statement

The site started rejecting the saved login. The script printed "Logged in" no matter what, found no listings and reported "no new projects". The last real results were in mid July and I didn't catch it until November. For most of that stretch the weekly run wasn't even on a schedule, and I didn't notice that either. Now the script actually verifies the login and exits with its own code when it fails. A scan that finds zero projects exits with a different code and leaves the seen list alone. Every run writes a status file, and the scheduled task reads that file and doesn't just trust that the process exited.

### Two copies drifted apart

The scanner lived in one folder with a synced copy in another, and a scheduled run was using the copy. The copy was still on an old prompt. Every run now starts by comparing hashes of the two. If they're different the main one wins, the other gets backed up and replaced, and the drift gets reported.

### Secrets were sitting next to the code

The API key and mail password were in a config file in a cloud-synced folder. They live in one file in the user profile now, outside anything synced, and I rotated both when I moved them.

### A strict prompt found almost nothing

Later on I built a second copy of the scanner for my employer, scoped to its lines of work, for a demo. On that copy the first prompt was a hard bid/no-bid gate, and on a full scan it passed 1 project out of about 200. I rewrote it as an awareness briefing with a confidence grade on each project, and the same scan turned up about 20.

### Long scans died halfway

On the employer copy a full scan got killed twice, once when the tool that launched it restarted and once on a single enormous plan set PDF. That copy now checkpoints after every project so a restart picks back up, caps how long and how much it'll parse per document, and gets launched by the Windows Task Scheduler so it isn't a child of the tool that started it.

### The cheap screen was making calls it couldn't make

Two weekly runs in a row flagged nothing, so I ran some made-up listings through the screen to see what it does with a job that's an obvious fit. It turned down a small landfill liner job ten times out of ten, and when I asked it why it said an early-stage company couldn't meet the installer experience clause or get the bond. The rules tell it to pass on bonding a small crew can't get, but it decided on its own that this bond was too big, and it made up the experience part. Those are calls for my partners and me to make. When I gave the same listing to the large model it rated it high priority and listed both as things to verify before bidding.

The first fix I tested was a second cheap question that only asks whether the work is one of our trades. What went in on December 14, 2026 was bigger. The screen got narrower and only asks whether a job is our kind of work, and bonding, experience, size and schedule go to the large model as flags on the job. Before the swap I ran all 178 open listings through the new screen and it kept 3. The old screen had kept none of them. I haven't proved every line of that plan yet, and the [plan](https://github.com/ReadSunn/bid-scanner/blob/main/plans/2026-12-09-first-screen-fix.md) says which ones are open. The numbers are in the [bid-scanner README](https://github.com/ReadSunn/bid-scanner#where-its-wrong-right-now). The public repo still has the old screen.

## Next

More feeds. SAM.gov's opportunities API, the state's public notices, the transportation department's bid calendar and the municipal boards.
