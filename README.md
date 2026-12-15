# Field AI systems

This is a write-up of the AI systems I've built and run. For each one it covers what it's for, how it works, what broke on me and what I changed.

I build for three places. One is the industrial contractor I work for on Alaska's North Slope, one is a small industrial company I co-own, and the third is my own stuff. I've left out company names, clients, coworkers and real data on purpose. Most of the code either belongs to my employer or sits right next to private data, so this repo is documentation only. The code I can share is in [bid-scanner](https://github.com/ReadSunn/bid-scanner) and [claude-skill-library](https://github.com/ReadSunn/claude-skill-library).

## Systems

| # | System | Built for | Main tools | Status |
|---|---|---|---|---|
| 1 | [Purchasing report builder](systems/01-purchasing-report-builder.md) | Admin group | Power Automate, Office Scripts, SQL, Excel | Live |
| 2 | [Job hours pull](systems/02-job-hours-pull.md) | Job cost tracking | JavaScript, Python, QuickBooks Time | In use, run attended |
| 3 | [Training and certification expiry notices](systems/03-training-expiry-notices.md) | Safety group and supervisors | Power Automate, Office Scripts, Excel | Workbook in use, notices not turned on yet |
| 4 | [Bid folder filing and work plans](systems/04-bid-folder-filing-and-work-plans.md) | Estimating | Python, PowerShell, OCR | Filing just went into service, work plans being rebuilt |
| 5 | [Bid scanner](systems/05-bid-scanner.md) | A company I co-own | Python, Playwright, Claude API | Live, on a weekly schedule |
| 6 | [Personal finance dashboard](systems/06-finance-dashboard.md) | Me | Next.js, TypeScript, Postgres, Plaid, MCP | Live |
| 7 | [Personal operating system on Claude](systems/07-personal-operating-system.md) | Me | Claude, MCP, scheduled tasks, skills | Live |

## Lessons

- [Silent failures](lessons/silent-failures.md) is about runs that failed and looked fine, and what catches each one now.
- [Long jobs on a shared drive](lessons/long-jobs-on-a-shared-drive.md) is what I learned going through about 100,000 files over a slow link while other people were working in the same folders.

## Where the numbers come from

[CLAIMS.md](CLAIMS.md) goes through the numbers in these write-ups and says where each one comes from. It says which ones I counted again, which are from my notes, which are estimates and which ones I couldn't find a record for. It also lists what I had to fix when I checked.

## How I build

I'm not a software engineer, and almost all of the code is written with Claude. My part is deciding what gets built, saying what done looks like, testing it with the people who'll actually use it and keeping it running.

This is how I go about it now, and most of it I learned the hard way:

1. I get interviewed first. Before anything gets built Claude asks me questions one at a time until there's a written definition of done that can actually be proved.
2. Everything gets built on a copy. Nothing other people use gets edited in place.
3. A second reviewer checks it. For anything that matters, a separate agent that never saw the build grades it against the definition of done, so the builder isn't grading its own work.
4. It goes live in one swap, and the old version stays put so it can go right back.
5. Every fix gets a line on a checklist that I prove again every month, because I've had fixes come undone before without anybody noticing.
