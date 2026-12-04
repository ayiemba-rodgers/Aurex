# Engineering Work Plan & Log

> **North Star:** Build **Aurex**, a modular OpenEMS-based energy management product for commercial and industrial facilities in Kenya and across Africa. **Aurex Energy** is the organization developing and maintaining the product. The initial target scope includes solar PV, battery storage, EV charging, heat pumps, and time-of-use tariffs; these are roadmap goals until implemented and verified.

## Next-work selection

This is the repeatable process for choosing work; it is separate from build or CI automation.

- Use open GitHub issues and the phased roadmap as the candidate pool; keep this plan as the curated view of selected work rather than duplicating the full backlog.
- Each candidate should state its intended outcome, user/product value and evidence, dependencies/readiness, relative effort or risk, and acceptance criteria.
- Prioritize urgent correctness, security, or compliance work first; then work that unblocks the active phase; then choose the highest-value ready item that fits capacity. Break ties by unblock value and clear acceptance criteria.
- Revisit the order after a PR merges, a milestone completes, or a new urgent issue appears. Record a brief reason when promoting an item to In Progress; mark blocked work with its specific dependency.

---

## 1. Active Sprint

### In Progress (Now)
- [ ] **Import core OpenEMS OSGi bundles and `.bndrun` configs** into the remote Aurex repository ([`aurex-energy/aurex`](https://github.com/aurex-energy/aurex)) using the local `openems/` checkout.
- [ ] **Verify a local Edge runtime smoke test** in `openems/` after the core bundles and `.bndrun` launch descriptors are in place.

**Selection rationale:** Core bundles and launch configs unblock meaningful Java validation and the Edge smoke test, both of which are currently blocked by missing projects.

### Up Next (Ranked)
- [ ] **Enable Java pull-request validation** after the imported projects make build, resolve, and Checkstyle tasks run meaningfully.
- [ ] **Import `ui/` and `tools/integration_tests/`**; enable UI/integration checks and npm/pip Dependabot only after their respective inputs are present.
- [ ] **Review release, Docker, and documentation publishing** separately after outputs, destinations, and credentials are verified; keep publishing gated until then.
- [ ] **Design Kenya Time-of-Use (ToU) tariff model** (e.g., KPLC commercial peak/off-peak schedules) as a custom OpenEMS controller/service.

### Blocked / Watching
- **Build validation is blocked:** Gradle task configuration currently fails because `:io.openems.backend.application` is missing. Full build, resolution, and Checkstyle remain unverified; see [`UPSTREAM.md`](https://github.com/aurex-energy/aurex/blob/main/UPSTREAM.md).

---

## 2. Phased Delivery Roadmap

| Phase | Scope | Status |
| :--- | :--- | :--- |
| **Phase 1: Build Foundation** | Repo setup, Gradle/Kotlin build tooling, `cnf`, upstream parity tracking ([UPSTREAM.md](https://github.com/aurex-energy/aurex/blob/main/UPSTREAM.md)) | **Done** |
| **Phase 2: Edge Core & Runtime** | Import core OpenEMS Edge bundles, `.bndrun` configs, and enable automated CI builds | **In Progress** |
| **Phase 3: UI & Integration Suite** | Import Angular/TypeScript UI, integration tests, and Docker publishing pipeline | Planned |
| **Phase 4: Regional Energy Logic** | Custom OpenEMS controllers for Kenyan ToU tariffs, solar+BESS peak shaving, and EV load management | Planned |

---

## 3. Architecture & Engineering Decisions (Mini-ADR)

*Keep short 2–3 line notes on major technical choices so future sessions and AI agents preserve context:*

- **ADR-001 — Upstream OpenEMS Parity:** Track upstream OpenEMS imports explicitly via `UPSTREAM.md` and incremental PRs rather than a bulk dump, keeping build verification and license compliance (`AGPL-3.0` / `EPL-2.0`) clean at every step.
- **ADR-002 — Gated Automation Until Inputs Are Ready:** Enable each validation workflow only when its required source and build inputs are present and a meaningful local run succeeds. Keep release and publishing workflows gated until their destinations and credentials are reviewed.
- **ADR-003 — Local and Remote Repositories:** Use `openems/` as the local Aurex development checkout and [`aurex-energy/aurex`](https://github.com/aurex-energy/aurex) as its remote GitHub repository. Keep the local checkout gitignored so the portfolio repository remains separate.
- **ADR-004 — Product and Organization Naming:** **Aurex** is the product, **Aurex Energy** is the organization, and **OpenEMS** is the upstream platform. Use Aurex in product descriptions; retain the organization name for appropriate attribution, ownership, and support contexts.
- **ADR-005 — Meaningful Build Gates:** A successful wrapper/version check or empty/no-op build is not product validation. Require relevant projects and successful build/test/resolve checks before treating CI as green; preserve upstream license and attribution notices.

---

## 4. Shipped Log

- **Dec 4, 2026** — Clarified Aurex product positioning, tailored the product README, and standardized product-facing naming ([aurex-energy/aurex#8](https://github.com/aurex-energy/aurex/pull/8)).
- **Dec 3, 2026** — Imported the Gradle wrapper and `cnf`, and adapted upstream build guidance for Aurex ([aurex-energy/aurex#4](https://github.com/aurex-energy/aurex/pull/4)).
- **Dec 2, 2026** — Prepared the Aurex GitHub baseline ([aurex-energy/aurex#2](https://github.com/aurex-energy/aurex/pull/2)).
