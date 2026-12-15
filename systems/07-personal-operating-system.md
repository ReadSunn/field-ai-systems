# Personal operating system on Claude

- **For:** me
- **Stack:** Claude (chat, scheduled tasks, custom skills), MCP connectors, an Obsidian vault served over MCP from a small server I host, Notion, Gmail and Google Calendar
- **Status:** live. I rebuilt it from the ground up in October 2026. The proof run across a full rotation ended December 11, 2026 and I haven't graded it yet.

## The problem

I work 6 to 6 on a three-week rotation, co-own a small company with two partners, and build tools for my employer on top of the day job. At this point I basically run an operating system on Claude. I'm one person keeping three things going at once (the day job, the company and my personal stuff) on Slope work weeks, and I can't be dropping things. I also need to find out fast when a piece of it stops working.

Anything I end up doing on a regular basis gets turned into a skill or an automation.

## How it's laid out

```mermaid
flowchart TD
  subgraph inputs [Inputs]
    A[Email and calendar]
    B[Voice recorder captures]
    C[Bid scanner]
    D[Finance dashboard connector]
  end
  subgraph runs [Scheduled runs]
    E[Morning brief, 5:20 am]
    F[Evening run]
    G[Monthly audit]
  end
  subgraph records [Records]
    H[Memory: facts that change]
    I[Vault: notes, decision log, meeting notes]
    J[Tasks and projects]
    K[Skills: written procedures]
  end
  inputs --> E
  inputs --> F
  E --> L[One board I check, one push to my phone]
  F --> I
  F --> J
  G --> M[Regression checklist]
  records --> E
```

The Obsidian vault is the memory and knowledge layer, Notion is the action layer with tasks and projects, and the scheduled runs sit around them.

- The morning brief runs before my shift. It's one push and one board with what needs me that day.
- The evening run files the day's voice captures and anything new into the vault and the task list. It only pushes when something needs me.
- The monthly audit checks the whole system against a written checklist and tells me what drifted.
- Every fact lives in one place. Facts that change go in memory, durable knowledge goes in the vault, decisions go in a decision log as one line with the reason, and tasks go in the task list. Anywhere else just links to it instead of keeping a copy.
- A repeated procedure gets written down once as a skill. There are 25 so far, some adapted from other people's work. If I correct the same thing three times it gets promoted into a rule or a skill.

## Rules it runs under

- Nothing goes to another person without me reading it first. One line on the monthly checklist is that no sent message that month was written by a scheduled run.
- It only stops for me when it has to. Every project starts with an interview that ends in a written definition of done, and after that the build runs straight through and only stops when something goes public, goes to another person, can't be undone or needs my eye on it.
- I keep it to three active projects at most. Each one has a done-when, a kill-if, a next action and a hard stop date, and new ideas go to a parking lot with a cap on it. I've gone over the three once, on purpose.
- Pushes to my phone are limited. I get one in the morning, one evening summary of the work drive run, and an evening wrap only when something needs me. Urgent ones are for a short list of reasons, three a day at most, and none overnight.
- Tools other people use get changed on a copy first. It gets tested and swapped in one move, and the old version is kept so it can go right back.

## The regression checklist

The checklist has nine lines and the monthly audit proves each one again with fresh evidence. A few examples are the morning brief ran on at least 27 of the last 30 days, a backup landed on at least 25 of the last 30 nights, and nothing got sent by a scheduled run.

I added it because more than once a fix has slid back to how it was before and nobody noticed.

## What broke

### Task files vanished

The definitions for my scheduled tasks lived in a cloud-synced folder, and files disappeared out of it twice. A third time a sync rolled the folder back, and that one fixed itself. Every audit run now checks that each registered task still has a readable file.

### A run said it wrote something and it hadn't

In a simulation the brief reported that it updated the board, and the board hadn't changed. Both briefs read the board back now after writing to it.

### Two sessions wrote the same record

One session replaced a field from a copy it had read 25 minutes earlier and wiped out lines another session had just added. I got them back out of the page's version history, and records get read again right before they're replaced.

### A fix that never got installed

I had a fix written and saved for one of my nightly jobs and it never actually got put in place. I found out a couple weeks later by comparing a hash of the live script against the saved one. Since then I compare the running copy against the saved one before I call a change done.

There are more of these in [lessons/silent-failures.md](../lessons/silent-failures.md).
