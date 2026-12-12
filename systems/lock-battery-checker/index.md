# Lock Battery Checker

A browser tool that turns the door lock system's battery report into a work list for officers, then proves the work with the next report. The demo below is the real tool, running on made-up data.

Designed and built by Sheryar Khan, Assistant Manager, Safety & Security and Health & Safety. The demo uses made-up data.

Live demo: https://sheryarkhan-safety.github.io/lock-battery-checker/

## The problem
 Electronic door locks run on batteries. The lock system can export a report with the last battery level each lock sent, but it is one long row per door. Turning that into a list officers can work from takes time by hand, and a printed list on its own says nothing about whether the work was done. 
## What I built
 A tool that reads the report in the browser and does the sorting. It gives: 
- a work list at any battery limit, in four parts: below the limit, no reading, device errors and close to the limit
- lifts, gates and other shared doors first on every list
- a building map with every door, floor by floor
- a live checklist where officers mark each door Done, No access or Fault, add the new reading, and send the update by email
- a follow-up check: the next report confirms each door was fixed
- history and a forecast of which doors reach the limit in the coming weeks, with a flag on any lock that is low again soon after a change
- an evidence pack: the list, the work log and the check in one printed document
 The report is read on the computer it is opened on and never uploaded. The email update opens in Outlook, ready to send. Wording and settings can only be changed by the admin. 
## How it works
 
- Export the battery report from the lock system.
- Load it and pick the limit, for example below 20%.
- Print the list, or work from the live checklist on the round.
- Load the next report to confirm each door.
- Print the evidence pack for the file.

## Screens

- Pick a battery limit and the list builds itself: below the limit, no reading, device errors and close to the limit. Demonstration data.
- Every door, floor by floor. Floor 8 is selected, with one door's reading and forecast. Demonstration data.
- Officers mark each door Done, No access or Fault as they work, with the new reading. Demonstration data.
- The next report checks the work: fixed, still below, or no new reading. Demonstration data.
- History: doors due in the next 14 and 30 days, and a count for each week ahead. Demonstration data.
- The evidence pack: the list as issued, the work log and the check result in one printed document. Demonstration data.

## What it changes
 Batteries get changed from a list, on a planned round, before a lock fails at the door. The next report shows the new reading for each door, so the work is confirmed by the lock system and not only by a tick on paper. The forecast shows which doors are due in the next few weeks, so the round can be planned.

## Common questions

### Why work from the battery report instead of waiting for the lock to warn?

A lock warns at the door, which is seen by whoever is trying to get in, not by the team. The report shows every lock at once, so the low ones can be changed on a planned round.

### Does the forecast know when a battery will run out?

It estimates. It uses how fast each lock lost charge between past reports. Battery readings are coarse, so the date is a guide, and the screen says so.

### Who designed and built it?

I did, for my own department. It is not a product for sale.

### Is the data in the demo real?

No. The hotel, rooms, officers and readings are made up. The demo runs in your browser and does not save or send anything.
