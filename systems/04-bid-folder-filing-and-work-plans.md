# Bid folder filing and work plans

- **For:** the estimating lead in the industrial group at the contractor I work for
- **Stack:** Python, PowerShell, python-docx, openpyxl, pypdf, Windows OCR, a scheduled run on a work laptop
- **Status:** the nightly filing run went into service in December 2026. Job number matching and work plan drafting are getting added in that order. Work plan drafting is a rebuild, since the first version got turned down.

## The problem

Bids get dropped into a shared drive by whoever wrote them. Over a year that turned into a few hundred bid folders in no real order, with loose files, duplicates and revisions all mixed together. Job numbers were sometimes getting requested twice because nobody could find the first one. And every awarded job needs a written work plan.

## What I built

A run that goes every evening once the office is off the clock.

```mermaid
flowchart TD
  A[New files in the bid folders] --> B[Read inside the file: client, location, scope]
  B --> C[File into client and location folders]
  C --> D[Wrap loose bids in their own job folder]
  D --> E[Match new job numbers and add them to folder names]
  E --> F[Run summary pushed to my phone with questions]
```

The rules it follows came from the estimating lead over a few conversations:

- One job number is one job. Two folders with the same number get combined.
- File names aren't enough. The run reads the PDF or Word file for the client, location and scope before it decides where something goes.
- A loose exact duplicate of a file that's already in its job folder gets removed. A file with the same name and different contents is kept and marked as a new copy.
- The folder where new job numbers get created belongs to a coworker, and it's read-only for the run. It can copy from there and that's it. It never edits or moves anything in there, and it never changes a file's modified date.
- It reports every night whether there was anything to file or not, and brings me its questions.

## Work plans

The first version built a work plan for every bid automatically and was set up to email it to safety. The estimating lead didn't like the plans it turned out.

The rebuild starts from the other end. Before a single plan gets drafted, every existing work plan on the drive gets read for what's in it and how it's written, and that becomes the writing guide. What comes out is a Word file kept with the job, and nothing gets emailed automatically.

## Running jobs against a shared drive

Going through about 100,000 files on this drive taught me most of what's in [lessons/long-jobs-on-a-shared-drive.md](../lessons/long-jobs-on-a-shared-drive.md). The short version is the drive sits across a slow link, other people are working in it while the job runs, and anything that takes hours is going to get interrupted at least once.
