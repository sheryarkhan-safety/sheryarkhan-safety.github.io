<!-- Plain-text copy of https://sheryarkhan-safety.github.io/systems/staff-lockers/ for readers and tools that prefer Markdown. Last updated 3 December 2026. -->

# Staff locker register

One register for both staff changing rooms. It shows who holds each locker and what is free or out of use, and two sheets pull out anyone holding more than one locker and every locker that needs repair.

Designed and built by Sheryar Khan. A spreadsheet workbook. Screens use demonstration data.

## The problem

A locker register has to answer three questions at a glance: who holds this locker, which ones are free, and which ones need repair. When it can't, new starters wait, people end up with two lockers, and broken locks go unreported.

## What I built

One register, laid out the same way for both changing rooms. Each locker has its holder, department, status, the date it was assigned, its type, its condition and notes such as a key deposit paid or a padlock issued. Live counts along the top show the total, occupied, available, under maintenance and broken.

Two sheets do the checking:

- one pulls out anyone holding more than one locker
- one lists every locker out of use, which becomes the repair list

## How it works

1. Assign a locker with the holder, department, date and type.
2. Update the status when someone leaves or a lock fails.
3. Check the two summary sheets.
4. Hand the repair list to maintenance.

## Screens

- [Every locker with its holder, status and condition, and live counts along the top. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/lockers-1.webp)
- [The second changing room runs on the same register, so both are managed one way. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/lockers-4.webp)
- [Anyone holding more than one locker, on one sheet. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/lockers-2.webp)
- [Every locker out of use, pulled onto one repair list. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/lockers-3.webp)

## What it changes

Both changing rooms are run the same way, the repair list writes itself, and anyone with two lockers shows up without a search.

## Common questions

### How do you find lockers that need repair?

Mark the locker as under maintenance or broken when the problem is reported. A summary sheet lists every locker that is out of use, so the repair list is always current.

### Who designed and built it?

I did, for my own department.

### Is the data on these screens real?

No. Every name, locker, date and note is made up. No hotel or colleague information is shown.

[All systems](https://sheryarkhan-safety.github.io/systems/) | [Portfolio](https://sheryarkhan-safety.github.io/) | [CV](https://sheryarkhan-safety.github.io/cv.html)
