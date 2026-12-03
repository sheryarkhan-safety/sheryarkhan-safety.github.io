<!-- Plain-text copy of https://sheryarkhan-safety.github.io/systems/key-control/ for readers and tools that prefer Markdown. Last updated 3 December 2026. -->

# Key control reporting

Reporting built on the key cabinet's own event export. It shows which keys are out, who holds them, which are overdue and every exception the cabinet logged, and prints the key position for each shift handover.

Designed and built by Sheryar Khan. Runs in the browser on a desktop. Screens use demonstration data.

## The problem

An electronic key cabinet records every key taken and returned. The record is complete, but it arrives as a long export of events. On a shift the questions are short: which keys are out, who has them, and which should be back by now. Answering those from the raw export takes too long to happen every shift.

## What I built

A reporting tool that reads the cabinet's own export and does the sorting. It shows:

- every key out of the cabinet, longest first, with the person holding it
- keys past their amber and red time limits
- every exception the cabinet logged, rated by severity, such as a key returned by a different person, a key put in the wrong slot or the cabinet door left open
- trends: when keys are taken, which run late and which change hands outside the cabinet
- a breakdown by department, and rule breaches by day, week, month or chosen dates

One click drafts the chase email to whoever holds an overdue key. A shift handover sheet prints the key position at the start and end of a shift. Reports can be edited, header and footer included, before they go out. Managers and security officers have separate sign-ins with different access.

## How it works

1. Export the event report from the cabinet.
2. Load it into the tool. Nothing is typed in by hand.
3. Read the overview: keys out, overdue keys and open exceptions.
4. Chase anything overdue with the drafted email, or follow up an exception.
5. Print the handover sheet at the change of shift.

## Screens

- [Key cabinet events turned into a daily picture: keys out, overdue and missing. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/keys-1.webp)
- [Every key out of the cabinet, longest first, with one click to chase the holder. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/keys-2.webp)
- [Keys held past the amber and red time limits. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/keys-3.webp)
- [Every exception the cabinet logged, rated by severity. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/keys-5.webp)
- [Trends: when keys are taken, which run late and which change hands outside the cabinet. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/keys-6.webp)
- [The key position at the start and end of a shift, ready to print. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/keys-4.webp)

## What it changes

Key control stops being something looked at during an audit and becomes part of every shift. An overdue key shows up the same shift, with the holder's name beside it, and the incoming officer starts with the key position in writing.

## Common questions

### What should a key control report show each shift?

Which keys are out and who holds them, which are past their time limit, and any exception the cabinet logged since the last shift, such as a key returned by someone other than the person who took it. The handover sheet puts the same picture on paper for the incoming officer.

### Who designed and built it?

I did, for my own department. It is not a product for sale.

### Is the data on these screens real?

No. Every key, person and event on these screens is made up. No hotel, guest or colleague information is shown.

[All systems](https://sheryarkhan-safety.github.io/systems/) | [Portfolio](https://sheryarkhan-safety.github.io/) | [CV](https://sheryarkhan-safety.github.io/cv.html)
