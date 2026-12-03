## Portfolio & Work Plan Maintenance Rules

This `git/` repository is Ayiemba Rodgers' portfolio and work log. It documents **Aurex**, an OpenEMS-based energy management product developed and maintained by **Aurex Energy** (the `aurex-energy` GitHub organization). The local development checkout is `openems/`; the remote Aurex repository is [`aurex-energy/aurex`](https://github.com/aurex-energy/aurex). Keep `openems/` gitignored and never add its files to this portfolio repository.

### Automatic Sync Protocol
Whenever Aurex work is completed in the local `openems/` checkout or merged into the remote [`aurex-energy/aurex`](https://github.com/aurex-energy/aurex) repository:

1. **Update `work-plan.md`:**
   - Check off completed tasks under **1. Active Sprint (`In Progress`)** and promote the next item from **Up Next**.
   - Update phase statuses in **2. Phased Delivery Roadmap** if a milestone finishes.
   - If a structural or tooling constraint was decided, append a concise 2–3 line entry under **3. Architecture & Engineering Decisions (Mini-ADR)**.
   - Prepend a dated bullet (`- **MMM D, YYYY** — Summary ([aurex-energy/aurex#PR](url))`) to **4. Shipped Log**.

2. **Keep `README.md` focused on the portfolio and featured Aurex work:**
   - Update it only for high-signal product milestones.
   - Keep day-to-day status and the detailed shipped log in `work-plan.md`.

3. **Safety & Hygiene Constraints:**
   - Never commit files from `openems/` into this repository.
   - Keep updates factual, concise, and grounded in merged commits or verified local builds.
