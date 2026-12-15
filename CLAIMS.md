# Where the numbers come from

This goes through the numbers in these write-ups that say how many, how long or how often something was, and where each one comes from. I went back through my records for most of them on December 15, 2026. Most held up. Some were rounder than the page made them sound. Some were wrong and I fixed them. Two I couldn't find a record for.

I tried to get all the counts and times. Numbers that only describe me or the page aren't here, like three partners, a three-week rotation or seven systems. Loose words like "almost all", "most" and "weekly" aren't either.

## How to read the "Comes from" column

- **Test.** A test proves it and I can run it again any time.
- **Counted.** Counted from the thing itself, like a repo, a log or a results file. The date says when.
- **Measured.** Timed or counted during a run and written down that day.
- **Notes.** In my project notes. Usually written the day it happened, and the row says when it wasn't. Nobody measured it, but it isn't from memory.
- **Setting.** A number I picked. It's true because that's what the rule or the config says.
- **Estimate.** Nobody measured it.
- **Not checked.** I didn't go back to the record for this one.
- **No record.** I looked and couldn't find where it came from. Treat it as from memory until I do.
- **Not mine.** Somebody else's number.
- **Same as above.** Another row already covers it.

Where the exact number is about my employer's work, the row keeps it as round as the page does and the exact one stays in my notes.

## What I changed when I checked

These were on the pages until December 15, 2026 and didn't match the record.

| Page | It said | It says now | Why |
|---|---|---|---|
| Purchasing report builder | The main script is about 700 lines | About 4,800 lines as of November 2026 | 700 came from a log line in July. The last deploy record, from November 9, 2026, has it at about 4,800. |
| Training expiry notices | The last notice goes out at 15 days | 14 days | 15 was the original ask. The flow got built at 14. |
| Bid scanner | A full scan rereads 244 projects and takes an hour or two | A couple hundred listings, a few hours | I couldn't find the run 244 came from. The one timed run I have took about 3.2 hours for 143 new listings. |
| Bid scanner | Live, runs weekly | On a weekly schedule since November 2026, and it has missed some weeks | Two clean weekly runs are on record. One failed its login, one didn't start and one died partway. |
| Bid scanner, silent failures | The broken login reported "no new projects" every week for about four months | It reported "no new projects", and for most of that stretch the weekly run wasn't even on a schedule | The dates hold up. The "every week" didn't. |
| Bid scanner | The first-screen fix isn't in yet | A new screen went live on December 14, 2026 | It went live eight days after I wrote the page. |
| Finance dashboard | The last two features took five grading passes each | The last one took five. The one before passed on its third, and a follow-up took two more | The five grade files in the second folder cover two changes. |
| Personal operating system | 24 skills | 25 | One got added after the page was written. |
| Personal operating system | In a proof run right now | The proof run ended December 11, 2026 | It ended. |
| Personal operating system | Three active projects at most | Added that I've gone over it once on purpose | There was a fourth in December 2026. |
| Personal operating system, silent failures | Task files disappeared twice | Twice, and a third time a sync rolled the folder back | The third one is in my notes from August 2026. |
| Silent failures | Over a thousand files got moved by other people | By a reorganization running at the same time | The reorganization was my own job, running in another session. |
| Silent failures | I checked on a long overnight job | The job checked in as running clean | The check-in was the session's own report. |
| Long jobs, bid folder filing, README | Reading about 100,000 files | Going through about 100,000 files | About two thirds were opened and read. The photos were only cataloged from their metadata. |

## Purchasing report builder

| Number | Comes from | Detail |
|---|---|---|
| The main script is about 4,800 lines | Counted | From the deploy record of November 9, 2026. |
| Four stored procedures and four connectors | Notes | From my reference notes on the flow. They were put together later and describe it as of July 1, 2026. |
| A report showed 4 purchase orders when there were 3 | Notes | Written the day of the fix, July 2, 2026. |
| The grand total was many times what it should've been | Notes | Both totals are in my log from that day. They're my employer's numbers, so they stay there. |
| The first fix dropped zero rows | Not checked | I didn't look for the log line. |
| The second loader fix went out with 12 unit tests | Notes | The log line that day says 12 of 12 passed. I didn't run them again for this table. They sit with the report builder, which isn't mine to publish. |

## Job hours pull

| Number | Comes from | Detail |
|---|---|---|
| A few hundred jobs | Counted | Counted in the pull on December 5, 2026. The exact count is in my run notes. |
| 30 jobs flagged as suspect, all 30 fine, at least one real tie | Measured | Run notes from December 5, 2026. The pull got split in two by an app restart, and the 30 are across both halves. |
| About 10 seconds a job with the pane showing, then 30 and 90 with it hidden | Measured | Timed over batches of jobs on December 5, 2026. The batch counts are in my run notes. |
| About 9 seconds a job after the fix | Measured | Timed over a short batch with the pane hidden, same day. |
| About three quarters done when the app restarted | Counted | From the job count at the moment it restarted. |
| Results to disk every 25 jobs | Setting | Planned for the next version. It isn't built. |
| Totals matched to the hundredth of an hour at every hop | Measured | Compared at each hop on December 5, 2026. |
| Bid hours matched actual hours on more than half the jobs | Counted | Counted December 5, 2026. The exact share is in my run notes. |
| Bids were written days before the work started | Counted | About five days, from the dates on the estimates and the daily crew sheets. |

## Training and certification expiry notices

| Number | Comes from | Detail |
|---|---|---|
| The workbook covers about 40 people | Counted | Counted when it was built in October 2026. Not counted since. |
| Notices at 45, 30 and 14 days, and a Monday digest | Setting | From the flow's settings. The flow is built and still turned off. |
| Two changes left before it gets turned on, and one addition to the layout | Not checked | I didn't go back to the notes on these. |
| A column sat empty for weeks | Not checked | Loose wording. I didn't go back and count the weeks. |

## Bid folder filing and work plans

| Number | Comes from | Detail |
|---|---|---|
| A few hundred bid folders | Counted | Counted during the sort on December 5 and 6, 2026. The exact counts are in my notes. |
| About 100,000 files, over two days | Counted | A little over 100,000 file records, December 5 and 6, 2026. About two thirds were read by what's in them, about 31,000 photos were cataloged from metadata and a few thousand were skipped on purpose. |
| The nightly run went into service in December 2026 | Notes | The first scheduled runs are logged December 5 and 6, 2026. |
| Job numbers sometimes got requested twice | Notes | The estimating lead told me so and gave me an example. I never counted how often. |
| The rules came over a few conversations | Notes | They're in my notes from several calls on December 5 and 6, 2026. |

## Bid scanner

| Number | Comes from | Detail |
|---|---|---|
| Spec books that run hundreds of pages | Not checked | I didn't count pages for this. |
| A full scan rereads a couple hundred listings | Counted | 229 in a saved snapshot from June 2026 and 178 open on December 14, 2026. |
| A full scan takes a few hours | Estimate | The one timed run I have is a weekly run on November 22, 2026 that took about 3.2 hours for 143 new listings. Nobody has timed a full scan. |
| On a weekly schedule since November 2026, and it has missed some weeks | Notes | The schedule was set November 3, 2026. My notes and the run logs show clean runs on November 22 and 29, a failed login on November 16, a run that didn't start on December 6 and one that died on December 13. |
| Anything due inside ten business days goes to the top | Setting | It's in the weekly run's instructions. |
| The API key lost its first character | Notes | Fixed June 18, 2026. |
| Last real results in mid July, caught in November, about four months | Notes | One note has the last real results on July 15, 2026 and another has the last run on July 3. Found and fixed in the second week of November 2026. |
| The strict prompt passed 1 project out of about 200, and the rewrite turned up about 20 | Measured | July 14, 2026. The exact counts are in my notes. |
| A full scan got killed twice | Notes | Both written down the day they happened, July 14, 2026. |
| Two weekly runs in a row flagged nothing | Counted | The run logs for November 22 and November 29, 2026 both say 0 flagged. |
| The screen turned down the liner job ten times out of ten | Measured | December 6, 2026. The record is in [bid-scanner](https://github.com/ReadSunn/bid-scanner/blob/main/runs/2026-12-06/README.md). |
| 178 open listings through the new screen, 3 kept, and the old screen had kept none | Notes | From my notes of December 14, 2026. They don't say the old screen was run on the 178 again that day. The record is in [bid-scanner](https://github.com/ReadSunn/bid-scanner/blob/main/runs/2026-12-14/README.md). |

## Personal finance dashboard

Except where a row says otherwise, these were counted from the repo on December 15, 2026. It hasn't changed since November 16.

| Number | Comes from | Detail |
|---|---|---|
| Nine steps plus a card payoff step | Counted | It's in the engine code that way. |
| About 36,000 lines of TypeScript | Counted | 36,421 lines in the .ts and .tsx files. |
| 1,076 tests in 53 files, all passing | Test | I ran them again on December 15, 2026. 1,076 passed in 53 files. |
| 46 pull requests with 44 merged | Counted | From GitHub. The other 2 are open drafts. |
| 207 commits since June 2026 | Counted | The first one is from late June 2026. |
| Most of the commits are authored by Claude | Counted | 129 of the 207. |
| The last feature took five grading passes. The one before passed on its third, and a follow-up took two more | Counted | From the grade files in the two feature folders. |
| Five tools, all marked read-only | Test | Five are registered, and a test in the repo checks that every one is marked read-only. |
| A build sat unfinished for 18 days | Notes | Written August 18, 2026, the day I found it. |

## Personal operating system on Claude

| Number | Comes from | Detail |
|---|---|---|
| 25 skills | Counted | Counted in my account on December 15, 2026. That's the 24 in my last backup plus one added since. |
| Rebuilt in October 2026, proof run ended December 11, 2026 | Notes | The rebuild started October 3, 2026. The rotation the proof run covered was November 17 to December 11. |
| Morning brief at 5:20 am, one evening summary, three urgent pushes a day at most | Setting | From the push rules I set in October 2026. |
| Three active projects at most | Setting | It's a rule. My notes show one time I went over it on purpose, in December 2026. |
| A correction I make three times gets promoted to a rule or a skill | Setting | It's a rule. |
| The checklist has nine lines | Counted | Counted December 15, 2026. |
| The brief on at least 27 of the last 30 days, a backup on at least 25 of the last 30 nights | Setting | Those are the pass marks on two of the lines. |
| More than once a fix has slid back | Not checked | I didn't go back to the notes for this one. |
| Task files disappeared twice, and a sync rolled the folder back a third time | Notes | Twice by July 2026, from the audit log. The third is in my notes from August 2026. |
| A copy read 25 minutes earlier | Notes | December 5, 2026. |
| The uninstalled fix turned up a couple weeks later | No record | My notes have the fix dated October 24, 2026 and a reminder on November 10 to check that it was installed. Two days later they say it's in. They don't say it was ever missing or how I found out. |

## Lessons: long jobs on a shared drive

Everything here is from December 5 and 6, 2026.

| Number | Comes from | Detail |
|---|---|---|
| About 100,000 files over two days, two thirds read, about 31,000 photos, a few thousand skipped | Same as above | Same record as the bid folder row. |
| The server answered in about 60 ms | Measured | A little under 60 on average. |
| About four small files a second per stream | Measured | From my notes during the run. |
| 6,000 workbooks parsed from the local cache in under ten minutes | Measured | A little over 6,000. |
| The same read over the link took hours | Estimate | Nobody timed it. |
| More than a thousand files moved in one two-hour stretch | Counted | About 1,200 in about two hours. Over the whole two days about 2,000 got moved and linked back up. |
| Two long jobs stopped in the same second | Notes | Written that afternoon. |
| One PDF stalled a worker for 25 minutes | Notes | From my notes that day. By the end of the run two files had done it. |
| The run sat dead for hours | Measured | From 11:36 pm to 6:10 am. |
| From 4 workers to 10, about 3 GB free, 8 of the 10 died, 121 files wrongly marked | Measured | All four are in the notes from the morning after. |
| A file only gets marked unreadable after a second crash | Setting | It's a rule in the job. |
| About to spend nine hours on photos | Estimate | A projection made at the time. That run got stopped before it happened. |
| The analysis started hours earlier | Estimate | Nobody timed it. |
| Paths over 259 characters | Not mine | A Windows path limit. |

## Lessons: silent failures

| Number | Comes from | Detail |
|---|---|---|
| About four months before I caught the broken login | Same as above | Same record as the bid scanner row. |
| A nightly job failed eleven times with no alert | No record | The failure is in my notes. The count of eleven isn't. The one record I have of that kind of failure shows two failed runs in one day. |
| A laptop slept for about seven weeks | Notes | Early September to late October 2026, from the audit I wrote the day after it was found. |
| An updated skill wasn't installed for sixteen days | Notes | August 2 to August 18, 2026. Checked by file size and date. |
| Files vanished twice and a third time, over a thousand files moved | Same as above | Same records as the rows in the other tables. |
| A dropped drive marks every remaining file as failed in a few seconds | Estimate | Nobody timed it. |
| A job died 22 minutes after a clean check-in and sat dead for six and a half hours | Measured | The check-in was at 11:14 pm. It was dead at 11:36 pm and got restarted at 6:10 am. |

## The count

74 rows, not counting the 3 that point back at another row. 2 are tests I can run again. 31 were counted or measured. 20 are from my notes. 8 are settings. 5 are estimates. 5 I didn't check. 1 is somebody else's number. 2 have no record.

14 things on the pages got changed because of this.
