<!-- Plain-text copy of https://sheryarkhan-safety.github.io/systems/contractor-agency-control/ for readers and tools that prefer Markdown. Last updated 5 December 2026. -->

# Contractor and agency control

Status: In development.

An offline sign-in system for a hotel loading bay entrance. Contractors, agency security officers and visitors sign in on a tablet, and the security desk sees who is on site, what they are holding and what needs action.

Designed and built by Sheryar Khan. Runs on a kiosk tablet at the loading bay entrance and a PC on the security desk, with no internet. Stage 1 design mockups. Every name, company and licence number is made up.

## Why I'm building it

Most hotels still run the loading bay entrance on a paper book. Handwriting is hard to read, people forget to sign out, and keys and radios go out on a separate sheet. An agency officer's SIA licence gets checked when someone remembers to. When the fire alarm goes, nobody can say quickly who is still inside.

I wanted one record the security desk can trust at any hour, including when the network is down.

## Who it's for

Three groups sign in at the kiosk. Contractors give their company, the department they are working for and the job. Agency security officers clock in against the post they are rostered to. Visitors sign in against the person they have come to see.

The duty security officer runs it from the desk. The security manager owns the settings. Department heads close off contractor work, and the duty manager can look but not change anything.

## How it works

There are two devices. An 11-inch Android tablet sits in a locked stand at the loading bay entrance, and a Windows PC sits in the security office. They talk over Bluetooth from a few metres apart. There is no internet connection and no cloud account, and each device keeps its own encrypted copy of the record.

Face sign-in is optional and stays on the tablet. Officers always need a PIN.

## What it does

- Contractors scroll the Code of Practice to the end and sign it with a finger. They sign again when it changes or after 30 days, and get an induction on their first visit.
- The kiosk prints a badge on the day's colour roll, with a large day letter, a monthly contractor number and a signed QR code they scan to sign out. Yesterday's colour stops being valid.
- At shift start an officer sees their post, their rostered hours and any lateness to the minute. An expired or unchecked SIA licence stops the shift unless a supervisor overrides it and gives a reason. The duty security officer then checks the licence card and uniform.
- Keys, radios and fobs are tagged. The desk is told when one is overdue, and the holder cannot sign out until it is back.
- The live board shows who is on site, what they hold and what needs action. It has a night theme for the control room.
- Fire roll call is one button and works with no network. The tablet goes with the evacuation to the assembly point.
- An end-of-day sweep lists anyone still signed in. It never signs them out on its own.
- Engineering work carries a job number and a permit to work, and the department closes it off within 24 hours.
- Reports group by hour, day, week, month or year, with 15 standard reports and Word and Excel export.
- Settings are owner only and keep a history of every change, with restore.

## Where it is now

The stage 1 design mockups are finished, and those are the nine screens below. It has not been used with real people yet.

## Screens

- [Kiosk start screen on an 11-inch tablet at the loading bay entrance. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s1.webp)
- [Face sign-in. It is optional and the camera only starts when the person taps. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s2.webp)
- [Contractors scroll the Code of Practice to the end before they can sign. Text hidden here because each site writes its own. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s3.webp)
- [Officer shift start: lateness to the minute, SIA licence status and a PIN. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s4.webp)
- [Contractor badge, 62 by 100 mm, printed on the day's colour roll. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s5.webp)
- [Security desk live board: who is on site, what they are holding and what needs action. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s6.webp)
- [The same board in the night theme for the control room. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s7.webp)
- [Report builder, grouped by hour up to year, with Word and Excel export. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s8.webp)
- [Settings, owner only, with departments and a history of every change. Sample data.](https://sheryarkhan-safety.github.io/assets/img/contractor-s9.webp)

## The standards behind it

- Private Security Industry Act 2001: licensable security work needs a valid SIA licence.
- Management of Health and Safety at Work Regulations 1999, regulations 11 and 12: co-operation between employers who share a workplace, and information for people from outside who work in it.
- Regulatory Reform (Fire Safety) Order 2005, article 15: procedures for serious and imminent danger. Knowing who is on site is part of making those work.
- UK GDPR, articles 9 and 35: a face pattern used to identify someone is special category data, and high-risk processing needs an impact assessment first.

Check the current text on legislation.gov.uk before relying on this.

## Common questions

### Why does it run without the internet?

The record has to be there when it matters most, which is often when the network or the power is not. The tablet and the desk PC talk over Bluetooth and each keeps its own encrypted copy, so losing one device does not lose the record. It also means no person's details leave the building.

### What happens to face data?

Face sign-in is a choice, never a requirement. The camera starts only when someone taps it, the face pattern stays on the tablet and is never copied to the desk PC, and there is always a way in that is just as quick without it. Officers get an attendance photo at shift start, and that photo is not used for matching. Before face sign-in is used with real people it needs a data protection impact assessment and sign-off.

### Why check an SIA licence at the start of every shift?

A licence can be suspended or revoked between bookings. Working in a licensable role without a valid licence is an offence, and in many cases so is supplying or using an unlicensed officer. Checking at the start of the shift catches it before the officer is posted. Check the current text of the Act before relying on this.

### Is it finished?

No. The stage 1 design mockups are finished and it has not been used with real people yet.

### Is the data on these screens real?

No. Every person, company, room and licence number is made up. No colleague, contractor, site or employer information is shown.

[All systems](https://sheryarkhan-safety.github.io/systems/) | [Portfolio](https://sheryarkhan-safety.github.io/) | [CV](https://sheryarkhan-safety.github.io/cv.html)
