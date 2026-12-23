---
name: AI Loop
slug: ai-loop
pitch: The day's biggest story in your field, and which buzzwords are rising.
category: digest
data: Claude
uses_claude: true
pattern: daily digest that also builds a dataset
screenshot: screenshots/ai-loop.png
shipped: 2026-12-22
---

# AI Loop

> The day's biggest story in your field, and which buzzwords are rising.

**For:** anyone who wants to keep up with a fast-moving field without checking the news all day
**Category:** digest
**Data:** web search by a daily Claude scheduled task, with an archive in your connected [Google Drive]
**Uses Claude usage after setup:** Yes, 1 scheduled run a day
**Difficulty:** Needs a connected app

## What it shows
- **Small:** one headline at a time, with arrows to page through
- **Medium:** two headlines at a time, each with a topic icon
- **Large:** the lead story on top, then four more headlines per page

In every size, the chart icon switches to your tracked terms and how many saved stories used each one in the last 7 days. In medium and large, tap a headline to open the article.

## The prompt
Copy this into Claude on your phone (the newest Claude app):

> Make me a Home Screen widget called "[AI Loop]". Its one job: show me the day's biggest news in [AI], so I stay in the loop without checking the news.
>
> It shows the single most important story first, chosen for [someone building AI agents]. Below it, up to 11 more headlines I can page through: [AI] first, then other big [tech] news, with 1 or 2 stories from [Africa]. Give each a small topic icon: [Agents, Models, Chips, Money, Jobs, Policy, Africa, Tech]. Tapping a headline opens the article.
>
> One button: a chart icon that switches to trends. Trends always shows the same 4 terms or roles, so I can compare weeks: [forward deployed engineer, harness engineering, goal drift, loop engineering]. Next to each, show a slim bar and how many saved stories used it in the last 7 days.
>
> Data: a scheduled task that runs every morning at about [7 AM, my time zone] and searches the web. Use only stories from the last 24 hours, check the dates, and only link to pages it actually opened.
>
> Archive: each run also saves one dated JSON file to a [Google Drive] folder called "[AI Loop Archive]". Save every story with its source, date, link and terms. Save every [funding round or acquisition] with who paid, who received, the amount, the type, the date, the link and whether it is agreed or still in talks. Also note up to 3 new [AI] terms from the day's news. Never change or delete older files.
>
> If a run fails, keep the last news and show how old it is.
>
> Style: calm front page. White in light mode, near-black in dark mode, with [violet] as the only accent. Big bold lead headline, lighter rows below, no boxes.

## Customise it
- Swap [AI] for your field: [fintech], [climate], [football transfers], [film]
- Swap the tracked terms for [competitor names] or [job titles]
- Change [Africa] to [your region], or remove it
- Track [product launches] or [new laws] in the archive instead of deals
- Don't need the history? Remove the Archive paragraph. The 7-day counts rely on those files, so remove the trends button too.

## Pattern
A daily digest that also builds a dataset: you read today's news, and the archive keeps the history. It also works as a weekly competitor brief for a team, a chat bot that posts a morning summary, or a web page that charts how a field's vocabulary changes.

## Notes
- It updates once a day, not live. New results can take anywhere from a few minutes to over an hour to reach the widget.
- The trend counts start on day one, so they mean more after a week or two.
- Each morning's run counts toward your Claude plan. To stop it, delete the task under "Scheduled" in Claude. Removing the widget from your Home Screen may not stop it.
- Headlines are chosen and shortened by Claude, so open the article before you quote one.

![AI Loop, large size](../screenshots/ai-loop.png)
