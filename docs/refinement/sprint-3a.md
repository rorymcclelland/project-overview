# Sprint 3a refinement: keep refreshing while the PC is away

Refined 15 December 2026, updated the same day. Status: awaiting Rory's answers. A small sprint, proposed to run before Sprint 3 (answer in place), which stays refined and ready as it is.

## Update, 15 December 2026

After this was written, the PC refreshes came back. The morning and afternoon tasks now run on weekdays at 08:41 and 13:19 Taipei time, are no longer paused, and both ran on 15 December. The dashboard refreshed at 04:31 UTC that day with Job Scout read from its folder. For a day the premise of O3a-1 looked out of date, and the questions below were reworked.

## Update, 18 December 2026

The PC went offline again between the afternoon refresh on 17 December and 07:23 Taipei time on 18 December: the Job Scout tasks at 07:23 and 08:10 were held with the device marked absent. The dashboard refresh tasks are tied to the same PC. The PC was back by 08:41 the same morning: the dashboard refresh then ran on it as usual, with Job Scout read from its folder, and the held Job Scout tasks caught up at about 09:01. Every dashboard refresh since 15 December has run on the PC. So the absence cost the dashboard nothing, and the recommendation in Q1 is to park the cloud refresh until an absence lasts long enough to matter. Building it daily stays the option to take if you want the cover anyway. The notes under "What we know" are as found on 15 December.

## What we know

- **The dashboard stopped refreshing on 11 December 2026.** Its last refresh was at 13:20 UTC that day. Rory is in Taiwan from 1 December 2026 to about early March 2027, and his PC is offline.
- **The scheduled refreshes are tied to the PC.** The morning and afternoon tasks name two PC folders (`C:\Data\code\Project overview` and Job Scout's folder), so the scheduler pauses them while the PC is absent: both read "paused, device absent" on 15 December. The on-change task names the same folders.
- **The refresh already works without the PC.** `docs/refresh.md` has a cloud path, and `scripts/refresh.ts` handles it: git projects refresh as normal, first records carry over unchanged from the last refresh, and Job Scout is marked "not refreshed" with its last good refresh time (O1-4 case 3, in CI). What is missing is a scheduled task that can start without the PC.
- **What a cloud refresh would show today.** RFI Respond, Project Overview and the moved-on flags for Studio and the website come from GitHub and stay current. Studio, the task app and the website keep their first records (9 November) until each writes its own record in its repo. Job Scout keeps its 10 November row, marked not refreshed.

## O3a-1 Refresh without the PC (S)

**The job.** While Rory is away from his PC, the dashboard still refreshes by itself, so what it shows is at most a day old and says plainly what could not be refreshed.

**Before and after.** Today: the page has shown the same data since 11 December, and its Sources panel shows the age. After: a refresh runs in the cloud on the agreed schedule (Q1); every git project is current; Job Scout's card says "Not refreshed" with its last good refresh; first records carry over as they are. When the PC is back, the PC refreshes take over again (Q2).

**What changes.**
- A new scheduled task, "Project overview refresh (cloud)", with no PC folders, so nothing pauses it. Its instructions run the cloud path of `docs/refresh.md` only, with the same rules as the other refresh tasks: read projects only, write only the dashboard, never ask Rory to approve anything, stop and say which step failed.
- `docs/refresh.md` gains a short section, "While Rory's PC is away", naming the cloud task, its schedule and its end (Q2).
- No change to `scripts/refresh.ts` is expected. If any case below fails, the fix comes with a test.
- The PC tasks are left as they are: they resume by themselves when the PC is back.

**Test cases.**
1. The cloud task exists with the agreed schedule, names no PC folder, and ends as agreed in Q2 (by hand: the task list).
2. With the PC offline, one cloud run completes and replaces both tables; the Sources panel shows the new time (by hand: fire the task once).
3. In that run, Job Scout reads "Not refreshed" with its last good refresh time, and Studio, the task app and the website carry over their first records unchanged (CI: O1-4 case 3; by hand: the run's report).
4. In that run, RFI Respond is still read from its newest record, on branch `sprint-27` (by hand: the run's report).
5. If the dashboard's current tables cannot be read, the run stops at that step, says so, and writes nothing to the dashboard (by hand: the task's instructions read so; checked in review).
6. Hostile: rows read back from the dashboard as the previous tables are checked before use, and a malformed row is dropped, not shown (CI: the existing checks on previous rows).
7. After the end agreed in Q2, the cloud task no longer runs and the PC tasks run again (by hand, when Rory is back).

**Steps for case 1 (by hand).** 1. List the scheduled tasks. 2. Success: "Project overview refresh (cloud)" is enabled, shows the agreed schedule and end, and lists no PC folder.

**Steps for cases 2 to 4 (by hand).** 1. Fire the cloud task once. 2. Read its summary. 3. Open the dashboard. 4. Success: the summary says it ran in the cloud and lists each project's source; the Sources panel shows the run's time; Job Scout's card reads "Not refreshed" with 11 December as its last good refresh; RFI Respond's source reads "branch sprint-27".

**Steps for case 7 (by hand).** 1. After the agreed end, list the scheduled tasks. 2. Success: the cloud task is ended, and the morning and afternoon tasks are no longer paused once the PC is on.

**Out of scope.** Reading Job Scout without the PC (its records are only on the PC; see F-1). Reading live from GitHub (O-L1). Changing any project.

**Boundaries.** Rule 3: the cloud run only reads projects and writes the dashboard. Rule 4: no credentials; public repos are read anonymously, and the dashboard through Rory's own connection. Rule 5: the cloud run never sees Job Scout's folder; Job Scout's last row is carried over inside the private dashboard and never written to this repo.

**Dependencies.** None. Independent of Sprint 3.

**Risks.**
- Every cloud run marks Job Scout "not refreshed". That is honest and expected; the card already says when it was last refreshed.
- If both a cloud run and a PC run happen on the same day (Q2 (b)), whichever finishes last wins, so Job Scout may read "not refreshed" for part of a day although the PC is on.
- Each run is one short session of build time.

## O3a-2 Add Brief Challenger (S, if Q4 is yes)

**The job.** Brief Challenger appears on the dashboard like the other sprint projects.

**What changes.** One line in `projects.json`: `brief-challenger`, sprint, read from its repo. Brief Challenger already writes a checked `docs/status.json` (Sprint 2, building, two items waiting, written 16 November).

**Test cases.**
1. `projects.json` still passes CI with the new line.
2. The next refresh shows a Brief Challenger card with Sprint 2, building, and its two waiting items in the inbox (by hand: the run's report and the dashboard).
3. If a run cannot read the private repo, the card says so plainly ("no record" or "not refreshed", with the reason) and the other projects still refresh (CI: O1-1 case 7).

**Unknown.** A cloud run reads repos anonymously, so it may not be able to read a private repo; a PC run may be able to. Case 2 shows whether the refresh can. If not, the card says why, and I come back to you with the choice of giving the refresh read access to that one repo or leaving it.

**Boundaries.** Rule 2: its status is its own record, taken as written. Brief Challenger's repo is private: the refresh reads it only where the session has access, and if it cannot, the card says "not refreshed", as for any unreachable source. Nothing from it is copied into this repo.

## The sprint as a whole

Order: O3a-1 (unless Q1 is (b)), then O3a-2. Under a day. No spike: the cloud path already ran on 9 November. Demo: the first cloud run's report and a screenshot of the dashboard afterwards, as a private demo page.

The scheduled task itself is set up from Rory's main chat once he says go, since that is where his scheduled tasks are made.

## Questions for Rory

**Q1. The PC comes and goes: should the cloud refresh (O3a-1) go ahead?**
- (a) Build it to run every day at about 08:30 Taipei time (00:30 UTC). On days the PC is on, the PC refresh at 08:41 finishes after it and replaces its rows, so Job Scout stays current; on days the PC is off, the page is still at most a day old.
- (b) **Recommended:** park it. Keep this write-up in the backlog, ready if the PC goes away for days, and run O3a-2 on its own.
- (c) Build it as a fallback for weekends only, at about 09:00 Taipei time on Saturday and Sunday. This does not cover weekdays when the PC is off, as on 18 December.

**Q2. If Q1 is (a) or (c): when does the cloud task end?**
- (a) **Recommended:** it ends by itself on 6 March 2027; you can end it sooner by saying so.
- (b) Keep it for good.

**Q3. If Q1 is (a) or (c): on-change refreshes?** The on-change task is tied to the PC too, and works again while the PC is on.
- (a) **Recommended:** leave it as it is.
- (b) Add a cloud version of the on-change task as well, and change the sprint skills to start it.

**Q4. Add Brief Challenger to the dashboard in this sprint (O3a-2)?**
- (a) **Recommended:** yes. It already keeps a status record, and it is one line.
- (b) No.
