# Agent guide

This repository is Ayiemba Rodgers' personal portfolio and engineering work
log. Keep changes focused, professional, and easy to maintain.

## Repository boundaries

- `README.md` is the public portfolio landing page. Keep the LinkedIn link and
  featured work current.
- `work-plan.md` is the current day's work plan and closeout.
- `openems/` is a separate nested repository for Aurex EMS, not part of this
  portfolio's Git history. Do not change or commit it when working on the
  portfolio. If a task explicitly targets EMS, work inside `openems/` and
  follow any instructions in that repository.

## Updating the work log

When refreshing `work-plan.md` at the end of a workday:

- Use the day's main pull request title as the work-plan heading when there is
  one, and include the date and verified status.
- Summarize the goal, completed work, skills used, and what the day closed
  with. Be specific, concise, and do not claim unverified results.
- End with the next day's starting point and a final concise `NEXT:` line.
- Keep the README's work-log link and summary aligned with the current plan.

## Working practices

- Explain complex or ambiguous work in plain language and get approval before
  making a broad or consequential change. For a clearly requested, focused
  change, proceed directly.
- Inspect the relevant files and Git status before editing; preserve unrelated
  user changes.
- Keep the portfolio simple. Do not add credentials, tokens, private data, or
  unrelated project files.
- Validate focused changes (for example, run `git diff --check`) and report any
  limitations honestly.
- Do not commit or push unless explicitly asked.
