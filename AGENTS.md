## Portfolio & Work Plan Maintenance Rules

This repository (`Aurex`) is the living engineering portfolio and command center for **Aurex EMS** (`aurex-energy/ems`). The nested `ems/` directory is an active local working copy and must remain gitignored.

### Automatic Sync Protocol
Whenever a feature, bundle import, architectural decision, or PR is completed in `ems/` (`aurex-energy/ems`):

1. **Update `work-plan.md`:**
   - Check off completed tasks under **1. Active Sprint (`In Progress`)** and promote the next item from **Up Next**.
   - Update phase statuses in **2. Phased Delivery Roadmap** if a milestone finishes.
   - If a structural or tooling constraint was decided, append a concise 2–3 line entry under **3. Architecture & Engineering Decisions (Mini-ADR)**.
   - Prepend a dated bullet (`- **MMM D, YYYY** — Summary ([aurex-energy/ems#PR](url))`) to **4. Shipped Log**.

2. **Update `README.md` (High-Signal Milestones Only):**
   - Prepend major merged PRs or completed roadmap phases to the **Work log** section using the exact format:
     `- **MMM D, YYYY** — Concise summary ([aurex-energy/ems#PR](url)).`
   - Keep the `README.md` Work log capped at the **5 most recent major milestones** (move older items into the collapsible `<details>` archive or rely on `work-plan.md`).

3. **Safety & Hygiene Constraints:**
   - Never commit files from `ems/` into this repository.
   - Keep updates factual, concise, and grounded in merged commits or verified local builds.
