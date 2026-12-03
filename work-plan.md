# Engineering Work Plan & Log

> **North Star:** Build **Aurex**, a modular OpenEMS-based energy management platform developed and maintained by **Aurex Energy** for commercial and industrial facilities in Kenya and across Africa (solar PV, battery storage, EV charging, heat pumps, and time-of-use tariffs).

---

## 1. Active Sprint

### In Progress (Now)
- [ ] **Import core OpenEMS OSGi bundles and `.bndrun` configs** into the remote Aurex repository ([`aurex-energy/aurex`](https://github.com/aurex-energy/aurex)) using the local `openems/` checkout.
- [ ] **Verify a local Edge runtime smoke test** in `openems/` after the core bundles and `.bndrun` launch descriptors are in place.

### Up Next (Queue)
- [ ] **Import `ui/` and `tools/integration_tests/`** and un-gate npm/pip Dependabot updates (currently gated per the [Aurex README](https://github.com/aurex-energy/aurex/blob/main/README.md)).
- [ ] **Activate CI/CD build & release workflows** in `.github/workflows` once build inputs are complete.
- [ ] **Design Kenya Time-of-Use (ToU) tariff model** (e.g., KPLC commercial peak/off-peak schedules) as a custom OpenEMS controller/service.

### Blocked / Watching
- *None currently* — Gradle wrapper, `cnf`, and `UPSTREAM.md` baseline are merged and green.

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
- **ADR-002 — Gated Automation Until Full Import:** Keep build, Docker, and npm/pip Dependabot workflows gated until `.bndrun` and `ui/` land to avoid noisy CI failures during scaffolding.
- **ADR-003 — Local and Remote Repositories:** Use `openems/` as the local Aurex development checkout and [`aurex-energy/aurex`](https://github.com/aurex-energy/aurex) as its remote GitHub repository. Keep the local checkout gitignored so the portfolio repository remains separate.

---

## 4. Shipped Log

- **Dec 3, 2026** — Imported the Gradle wrapper and `cnf`, and adapted upstream build guidance for Aurex ([aurex-energy/aurex#4](https://github.com/aurex-energy/aurex/pull/4)).
- **Dec 2, 2026** — Prepared the Aurex GitHub baseline ([aurex-energy/aurex#2](https://github.com/aurex-energy/aurex/pull/2)).
