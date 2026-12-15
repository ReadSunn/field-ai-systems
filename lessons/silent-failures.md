# Silent failures

Almost every real problem I've had with these systems was a run that failed and looked fine. All of these happened to me, and I've put what I changed after each one.

## Runs that said they worked

The worst one was the bid scanner. The site started rejecting its login, the script printed "Logged in" anyway, found nothing, and reported "no new projects". It was about four months before I caught it. For most of that stretch the weekly run wasn't even on a schedule, and I didn't notice that either. It verifies the login now and exits with its own code when that fails, and zero results counts as a failure too.

I also had a nightly job fail eleven times with no alert because a network drive was unreachable. A "success" result in the scheduler turned out not to mean any work got done, so I go by what a run actually produced (rows written, files touched, a line in the log) instead of its exit status.

Then there was the laptop that ran one of my nightly jobs and slept for about seven weeks. None of it ran and nothing told me. That's where the heartbeat came from. Every run writes a dated line somewhere another run reads, and a missing line raises a flag.

## Wrong answers that looked normal

A damaged API key once made every screening call in the scanner fail. The screen was built to flag a listing when it wasn't sure, so every project got flagged, none came back relevant, and the whole thing looked like a slow week. That exact pattern is a named failure now and the results don't get reported.

On the job hours pull, a report that didn't refresh hands back the last job's number, and that looks like a perfectly good number. So a value only gets accepted when it changed, and anything left over gets pulled again against a job with a known, different total.

## Fixes that never made it in

I had the fail-loud version of a script written and saved as a file, and it never got put in place. I only found out by comparing a hash of what was running against what I'd written, and I do that every time now.

Same kind of thing with an updated skill that was ready to go. I never pasted it in, and sixteen days later the system was still running the old one. I don't assume a paste happened anymore. I compare what's installed against the saved copy.

And one run told me it had written to a page when it hadn't. Everything reads back after it writes now.

## Things that moved or disappeared

Files vanished out of a synced folder twice, and a third time a sync rolled the folder back and it fixed itself. So there's a check that every registered task still has its file.

During one long scan over a thousand files got moved by a reorganization that was running at the same time, and the first version logged all of them as unreadable. Not-found gets treated as moved now, and the files get linked back up by name, size and modified time.

When a whole shared drive drops, a simple loop will mark every remaining file as failed in a few seconds. So it checks that the root is reachable before it records any single failure.

## The check-in that said everything was fine

One night a long overnight job checked in as running clean. It died 22 minutes later and sat dead for six and a half hours. Since then I don't trust a check-in on an unattended run. Something has to be watching it that can restart it, and that watcher has to be able to keep itself alive.
