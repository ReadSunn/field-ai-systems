# Long jobs on a shared drive

These are my notes from going through about 100,000 files on a company file share from a remote site, over two days, while other people were working in the same folders. About two thirds of them got opened and read. The photos, about 31,000 of them, only got cataloged from their metadata, and a few thousand files were skipped on purpose.

## The slow link

The file server answered in about 60 ms from site. Every file open costs several round trips, so small files moved at about four a second per stream no matter how fast the laptop was. Since the wait is per file and not CPU, running parallel workers scales well.

Big reads share the site's link with everybody else, so I capped the total read rate (lower during the day, higher at night) so the job couldn't take the link away from the crew.

And don't read the share again when a local cache will do. Parsing 6,000 workbooks from the local cache took under ten minutes. The same read over the link took hours.

## Not locking other people's files

A plain file open in Python holds the file without delete sharing. While that handle's open, anybody who tries to rename, move or save the file gets "file in use", and so does anybody moving the folder it's in. A scanner touching thousands of files is going to break somebody's save at random.

The fix is to open with full sharing (read, write and delete), read all the bytes, close right away and parse from memory, so no handle is held while it's parsing. I also route files by what's in them instead of by their extension, which catches misnamed files and means each file only gets fetched once.

## Files moving during the run

During one two-hour stretch more than a thousand files got moved by a reorganization that was going on at the same time. So now when a file isn't found, the job assumes it got moved instead of marking it broken. Then the job walks the share again and links files back up by name, size and modified time. A move inside the share keeps all three, so anything already captured is kept without reading it again.

Anything that has to last is keyed on something that doesn't change when a file moves, like a job number, instead of the full path.

## Interruptions

Processes started from a desktop app die with it. Two long jobs stopped in the same second the app that launched them restarted, even though they'd been "detached". Launching through WMI makes Windows the parent and the job survives.

I use a supervisor. It's a small separate process that keeps the workers alive, restarts one that crashes or hangs, and marks the file that killed it. One PDF stalled a worker for 25 minutes and it got handled with nobody watching.

The supervisor can't be allowed to die though. Mine crashed while it was restarting workers during a memory shortage, and the run sat dead for hours. Every spawn is in a retry loop now and the whole loop body is wrapped so it logs and keeps going.

A couple other things. A laptop that slept isn't a hung worker, so a jump in the clock has to be told apart from a stall. And everything checkpoints per item to disk. Both jobs did, so when they got interrupted I lost time but no work.

## Memory ran out before CPU did

Going from 4 workers to 10 looked free because the CPU was mostly idle. But the laptop only had about 3 GB of memory free. Big scanned PDFs ran it out, 8 of the 10 workers died and 121 files got wrongly marked unreadable. So now I check free memory before adding workers.

I also quit blaming a file for one crash. Under memory pressure a perfectly good file can kill its worker, so a file only gets marked after a second crash, and an out-of-memory error makes the worker wait and retry.

Only one worker at a time gets to handle a file over a size limit. A named mutex does that, and an abandoned mutex still gets granted, so a crashed worker can't lock out the rest.

## Reading files in the right order

The first version went through files in extension order and was about to spend nine hours on photos before reading a single estimate. Same total work in a different order (spreadsheets, then documents, then photos) let the analysis start hours earlier.

## Small things

- Paths over 259 characters need the long path prefix.
- Office lock files and Mac resource forks aren't documents, so skip them.
- A password-protected Office file isn't a corrupt one. Report it as what it is.
- Windows' built-in OCR works offline from Python.
- With saved emails, the useful stuff is often in the attachments.
- Compare counts and sums at every hop between formats.
- Hand-typed category columns can't be trusted for filtering. Classify by what's in the file.
