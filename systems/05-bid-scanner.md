# Bid scanner

- **For:** a small industrial company I co-own
- **Stack:** Python, Playwright, the Claude API (a small model to screen, a large one to analyze), python-docx, SMTP, a weekly scheduled run
- **Status:** live, runs weekly. Built on my own time.
- **Code:** the analysis pipeline is in [bid-scanner](https://github.com/ReadSunn/bid-scanner).

## The problem

New public and private bid opportunities in Alaska show up as listings with plan sets and spec books attached, and some of those run hundreds of pages. Three partners with day jobs weren't going to read all of them to find the two or three a small crew could actually do.

## What I built

```mermaid
flowchart LR
  A[New listings and their documents] --> B[Tier 1: small model screens for relevance]
  B --> C[Tier 2: large model reads the survivors in depth]
  C --> D[Fit gate]
  D --> E[Word briefing, ranked]
  E --> F[Emailed to the partners]
```

It runs in two tiers to keep the cost down. A small, fast model reads every listing and only answers whether this could involve our kind of work. Only what it flags goes on to the large model, which reads the specs and writes up the scope, bid date, owner and the catches.

After that there's a fit gate written in plain language. The test is whether a small crew with rented equipment could do the work itself. Big federal programs that need engineer stamps, tank inspection certifications, bonding or certified welders are a pass. I plan to loosen the gate as the company grows.

It has two modes. The weekly run only looks at listings it hasn't seen before. A full scan rereads everything (244 projects at the last baseline) and takes an hour or two.

What comes out is one ranked Word briefing, with anything due inside ten business days at the top.

## What broke

### A broken API key looked like a quiet week

The key in the config lost its first character. Tier 1 is built to flag a listing when it isn't sure, so every call errored, every project got flagged, and tier 2 found nothing relevant. The run finished and probably emailed my partners a briefing saying there was nothing to bid. That pattern is a check now. If everything's flagged and nothing's relevant, the run failed and the results don't get reported as real.

### "Logged in" was just a print statement

The site started rejecting the saved login. The script printed "Logged in" no matter what, found no listings and reported "no new projects" every week. The last real results were in mid July and I didn't catch it until November. Now the script actually verifies the login and exits with its own code when it fails. A scan that finds zero projects exits with a different code and leaves the seen list alone. Every run writes a status file, and the scheduled task reads that file and doesn't just trust that the process exited.

### Two copies drifted apart

The scanner lived in one folder with a synced copy in another, and a scheduled run was using the copy. The copy was still on an old prompt. Every run now starts by comparing hashes of the two. If they're different the main one wins, the other gets backed up and replaced, and the drift gets reported.

### Secrets were sitting next to the code

The API key and mail password were in a config file in a cloud-synced folder. They live in one file in the user profile now, outside anything synced, and I rotated both when I moved them.

### A strict prompt found almost nothing

Later on I built a second copy of the scanner for my employer, scoped to its lines of work, for a demo. On that copy the first prompt was a hard bid/no-bid gate, and on a full scan it passed 1 project out of about 200. I rewrote it as an awareness briefing with a confidence grade on each project, and the same scan turned up about 20.

### Long scans died halfway

On the employer copy a full scan got killed twice, once when the tool that launched it restarted and once on a single enormous plan set PDF. That copy now checkpoints after every project so a restart picks back up, caps how long and how much it'll parse per document, and gets launched by the Windows Task Scheduler so it isn't a child of the tool that started it.

## Next

More feeds. SAM.gov's opportunities API, the state's public notices, the transportation department's bid calendar and the municipal boards.
