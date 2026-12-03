# Ayiemba Rodgers

**Founder and Lead Systems Engineer at Aurex Energy**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/ayiemba-rodgers)
[![Aurex](https://img.shields.io/badge/Project-Aurex-2EA44F?style=flat&logo=github)](https://github.com/aurex-energy/aurex)
[![Slack Community](https://img.shields.io/badge/Slack-Community_Support-4A154B?style=flat&logo=slack)](https://aurex-energy.slack.com/archives/C0CNYU0800L)
[![Email](https://img.shields.io/badge/Email-info.aurexenergy%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:info.aurexenergy@gmail.com)
![Stack](https://img.shields.io/badge/Stack-Java_%7C_Gradle_%7C_OSGi_%7C_OpenEMS_%7C_TypeScript-informational?style=flat)

---

I lead **Aurex Energy**, the organization that develops and maintains **Aurex**, an OpenEMS-based facility energy management system (FEMS).

**Local development checkout:** `openems/` · **Remote Aurex repository:** [`aurex-energy/aurex`](https://github.com/aurex-energy/aurex)

---

## Featured work

**[Aurex](https://github.com/aurex-energy/aurex)** — OpenEMS-based facility energy management software.

- **Edge Control:** Orchestrates distributed energy resources (`solar`, `storage`, `EV chargers`, `heat pumps`) through OSGi bundles.
  - **Tariff-Aware Dispatch:** Optimizes `load shifting` and `peak shaving` against dynamic time-of-use electricity tariffs.
- **User Interface (UI):** Provides facility monitoring and user interaction.
- **Backend Control:** Aggregates distributed Edge nodes and provides administrative controls.

**[Aurex Energy](https://github.com/aurex-energy)** — The organization behind Aurex.

- Funds, builds, ships, deploys, and maintains Aurex software.

<details>
<summary><b>Interactive System Overview (Click to expand)</b></summary>
<br>

```mermaid
graph LR
    subgraph Field["Facility Assets"]
        PV[Solar PV]
        BESS[Battery Storage]
        EV[EV Chargers]
        HP[Heat Pumps]
    end

    subgraph Core["Aurex Edge"]
        OSGi[OSGi Modular Core]
        Tariff[Time-of-Use Optimizer]
    end

    Field <-->|Modbus / IoT| OSGi
    Tariff --> OSGi
    OSGi <-->|Telemetry & Control| Cloud[Monitoring & Analytics]
```

</details>
