# Aurex

**An OpenEMS-based energy management system**

Aurex is a modular energy management product in development for commercial and
industrial facilities in Kenya and across Africa. It is built on OpenEMS;
OpenEMS refers to the upstream platform, while Aurex is the product.

## Intended product scope

The roadmap targets coordinated energy management for solar PV, battery
storage, EV charging, heat pumps, and time-of-use tariffs. Planned areas
include:

- **Edge control:** site-level monitoring and control of energy assets.
- **Backend:** aggregation and administration of distributed Edge systems.
- **User interface:** facility monitoring and user interaction.
- **Regional energy logic:** tariff-aware dispatch and load management.

These are roadmap goals, not claims that the functionality is already
implemented or available.

## Current implementation status

The [product repository](https://github.com/aurex-energy/aurex) currently
contains the Gradle build foundation, `cnf/` workspace configuration, and
project-level GitHub configuration. Core Edge and Backend bundles, application
`.bndrun` files, the UI, and integration tests have not yet been imported.

The Gradle wrapper is present, but full Gradle project tasks cannot currently
configure because referenced application and bundle projects are missing. No
complete Aurex build or Edge runtime has been verified yet.

## Upstream and licensing

See the [upstream import record](https://github.com/aurex-energy/aurex/blob/main/UPSTREAM.md)
for imported OpenEMS sources and project-specific adaptations. Preserve
applicable upstream attribution and license notices; the repository includes
[EPL-2.0](https://github.com/aurex-energy/aurex/blob/main/LICENSE-EPL-2.0) and
[AGPL-3.0](https://github.com/aurex-energy/aurex/blob/main/LICENSE-AGPL-3.0)
license texts.

## Project planning

See the portfolio's [Aurex work plan](../../work-plan.md) for active work,
roadmap phases, and the process used to select the next task.
