<!-- Plain-text copy of https://sheryarkhan-safety.github.io/systems/agency-scheduling/ for readers and tools that prefer Markdown. Last updated 3 December 2026. -->

# Agency scheduling

A system for planning agency security cover from the event sheets, checking every revision before cover is approved, and checking the agency invoice line by line against the hours booked.

Designed and built by Sheryar Khan. Runs in the browser on a desktop. Screens use demonstration data.

## The problem

Event sheets change, often more than once in the week of the event. Guest numbers move, timings move and rooms get combined, and each change can affect security cover that is already booked. At the end of the week, the agency invoice has to match the hours that were booked.

## What I built

A scheduling system that starts from the event sheets.

- Each event sheet is read three ways and checked before anything is approved. A revised sheet is matched to the original on event name, date and number, and the system shows what changed and what it means for cover already booked.
- Guest numbers are tested against room and floor limits minute by minute. Rooms that share fire exits are counted together, with an allowance for staff.
- Flags go up for anything that needs action: an event not yet confirmed, a cloakroom with nobody on it, or third-party electrical equipment still waiting for its PAT evidence or insurance.
- The week's cover is laid out by officer, post, shift and hours. The agency's weekly cover sheet, the security team's briefing and a managers' briefing are all built from the same schedule.
- The agency invoice is checked line by line against the hours booked before it is signed off.

No money is shown on these screens.

## How it works

1. Import the week's event sheets.
2. Review what was read, and confirm anything the checks could not verify.
3. Plan the cover by post and shift, with room and floor limits in view.
4. Issue the agency's cover sheet and the team briefings.
5. When the invoice arrives, check it line by line against the hours booked, then send it on.

## Screens

- [The week's agency cover at a glance: officer, post, shift and hours. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/agency-1.webp)
- [Event sheets read three ways and checked before anything is approved. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/agency-2.webp)
- [Guests in every room at a chosen minute, against room and floor limits. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/agency-3.webp)
- [The agency's weekly cover sheet, built from the schedule. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/agency-5.webp)
- [The security team's weekly briefing, built from the same schedule. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/agency-6.webp)
- [The agency invoice checked line by line against the hours booked. No money is shown. Demonstration data.](https://sheryarkhan-safety.github.io/assets/img/agency-4.webp)

## What it changes

Cover is planned from the latest version of each event, not whichever copy was printed. Capacity is checked against the way people would actually leave the building. The invoice is signed off against a record, not from memory.

## The standards behind it

- Private Security Industry Act 2001: contract security officers need the right SIA licence for the work.
- Regulatory Reform (Fire Safety) Order 2005: the fire risk assessment sets how many people the escape routes can serve, which is where room and floor limits come from.

Check the current text on legislation.gov.uk before relying on this.

## Common questions

### How do you check an agency security invoice?

Line by line against the hours booked for each officer, shift and post. Anything that doesn't match is queried before sign-off, and only a checked invoice goes on to finance.

### Who designed and built it?

I did, for my own department. It is not a product for sale.

### Is the data on these screens real?

No. Every event, room, officer and figure is made up, and no rates or money are shown. No hotel, client, supplier or colleague information is shown.

[All systems](https://sheryarkhan-safety.github.io/systems/) | [Portfolio](https://sheryarkhan-safety.github.io/) | [CV](https://sheryarkhan-safety.github.io/cv.html)
