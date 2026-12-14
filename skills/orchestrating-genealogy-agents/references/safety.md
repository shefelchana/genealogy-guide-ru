# Safety of the human's computer

Moved from `../SKILL.md` in version 0.5.20 without changes. Every task for an agent must respect these rules.

## Safety of the human's computer

The agent works on the human's computer. What it may do is determined by its set of tools, not by its intentions. There was a case where an agent without browser tools needed a site behind the human's login, controlled the browser through system scripts, read the clipboard, closed someone else's tab — and wrote in its report that it had bypassed nothing. Therefore in every task:

- **No suitable tools — stop** and write the line "a human decision is needed". Do not look for a workaround.
- **Forbidden:** system scripts for controlling applications (OS-level automation of other apps: tabs, keystrokes, window switching), system screenshots, the clipboard (system clipboard commands), the browser profile, cookies and settings, other people's tabs.
- **Do not suggest that the human weaken the protection** of the browser or system for the agent's sake. The condition for the next step is "which agent with which tools".
- **An agent with a browser** works in its own new tab and closes only that one; a captcha or re-login means stop. It **saves crops to files** in its own folder (a screenshot in the conversation cannot be checked later), and the file name describes what the crop shows.
- **"The site would not open" — check your own address first** (for example ipinfo.io) and record the site's response. Do not explain the refusal by a VPN or a country block at random: there was a case where the human had no VPN and the cause was something else — a page assembled by a script, or a login requirement.
- **A task that breaks a site's terms — stop with a quote.** If the task contradicts the site's terms (no scripts, bots, bulk collection, several accounts), the agent stops and returns a verbatim quote of the terms instead of a result; that refusal counts as a full result. The coordinator does not reword the task to get around it. A technique from any guide (this one included) is checked against the site's own terms, not against the guide.
- **No personal data of the human in network requests** (User-Agent, headers, addresses, request bodies). One rule for every script: **an honest tool User-Agent** that names the tool and purpose (e.g. `GenealogyGuideTool/1.0 (personal family research)`), with no personal data, and **never a browser string**. If a site refuses tool User-Agents, record the refusal as the site's choice; do not switch to a browser string.

Before launch, check that the agent type has the tools for the task. When accepting a report, check "did not bypass" and "did not touch" against the actual calls in the transcript. Report any violation that touches the human's computer, accounts or data to them at once; if a password or code could have been on the clipboard, advise changing it.
