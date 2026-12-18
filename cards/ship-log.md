---
name: Ship Log
slug: ship-log
pitch: One tap a day when you ship something. Watch the streak grow.
category: tracker
data: on-device
uses_claude: false
pattern: one-tap daily streak
screenshot: screenshots/ship-log.png
shipped: 2026-12-17
---

# Ship Log

> One tap a day when you ship something. Watch the streak grow.

**For:** builders, creators, students, anyone who wants proof of daily progress
**Category:** tracker
**Data:** on-device only
**Uses Claude usage after setup:** No
**Difficulty:** Copy-paste

## What it shows
- **Small:** current streak in days, this week's 7 squares, and an "I shipped" button
- **Medium:** adds your best streak and an 8-week grid
- **Large:** a 16-week grid, this week / this month / best counts, and a big button

## The prompt
Copy this into Claude on your phone (the newest Claude app):

> Make me a Home Screen widget called "[Ship Log]". Its one job: let me log, with one tap, each day I [ship something].
> It shows my current streak in days first, and a GitHub-style grid of the days I logged.
> One button: "[I shipped]", which marks today. Tapping it again undoes today.
> Data: stored on the phone only, no internet, no account.
> The day rolls over at midnight. Refresh about every 60 minutes, and update straight away when I tap.
> Style: calm, focused, flat, [green] ground with one accent colour.
> Customise: what counts as shipping = [a feature, a post or a pitch]; week starts on [Monday].

## Customise it
- Rename it to [Gym Log], [Read Log] or [Pray Log]: same shape, different habit
- Change the colour to [your brand colour]
- Add a weekly goal, e.g. "show [3] of [5] this week"
- Start the week on [Sunday] instead of Monday
- Change the button text to [Done today]

## Needs
- **Data source:** on the phone only. Nothing leaves your device.
- **Connected app:** none
- **Claude usage:** none after setup

## Pattern
One-tap daily streak. Also works as a habit feature in an app, a WhatsApp check-in bot, or a public "days shipped" badge on a portfolio.

## Notes
- Your tap shows up straight away. Otherwise the phone refreshes widgets on its own timer (roughly every 15 to 60 minutes), so the midnight rollover can appear a little late.
- One tap per day counts. Missing a day resets the current streak; your best streak is kept.
- Data lives on this phone only, so it won't carry over to a new phone or a second device.

![Ship Log widget, small and medium](../screenshots/ship-log.png)
