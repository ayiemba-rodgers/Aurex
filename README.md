# Ayiemba Rodgers

**Aurex Energy · Modular Energy Management Software**

Building an OpenEMS-based energy management platform for facilities in Kenya and across Africa—unifying solar, battery storage, EV charging, heat pumps, and time-of-use tariffs.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/ayiemba-rodgers)
[![Aurex EMS](https://img.shields.io/badge/Project-Aurex_EMS-2EA44F?style=flat&logo=github)](https://github.com/aurex-energy/ems)
[![Slack Community](https://img.shields.io/badge/Slack-Community_Support-4A154B?style=flat&logo=slack)]([YOUR-SLACK-INVITE-LINK](https://aurex-energy.slack.com/archives/C0CNYU0800L))
[![Email](https://img.shields.io/badge/Email-info.aurexenergy%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:info.aurexenergy@gmail.com)
![Stack](https://img.shields.io/badge/Stack-Java_%7C_Gradle_%7C_OSGi_%7C_OpenEMS_%7C_TypeScript-informational?style=flat)

---

## Featured work

**[Aurex EMS](https://github.com/aurex-energy/ems)** — Facility energy management system built.
- **Modular Edge Control:** Orchestrates distributed energy resources (solar, storage, EV chargers, heat pumps) through OSGi bundles.
- **Tariff-Aware Dispatch:** Optimizes load shifting and peak shaving against dynamic time-of-use electricity tariffs.
- **Production-Grade Foundation:** Configured with Gradle/Kotlin build tooling, automated CI/CD workflows, and upstream OpenEMS parity.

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

    subgraph Core["Aurex EMS (OpenEMS Edge)"]
        OSGi[OSGi Modular Core]
        Tariff[Time-of-Use Optimizer]
    end

    Field <-->|Modbus / IoT| OSGi
    Tariff --> OSGi
    OSGi <-->|Telemetry & Control| Cloud[Monitoring & Analytics]
