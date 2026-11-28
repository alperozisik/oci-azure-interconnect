# OCI–Azure Interconnect reference architectures and bills of materials

These six examples come from the February 2026 Oracle partner webinar *Oracle – Azure Interconnect Reference Architectures & BoM*, presented by Imad ElYassir and Alper Ozisik. Each follows a workload across Azure ExpressRoute and OCI FastConnect, shows the original architecture diagram, and breaks down the example bill across Azure, OCI and the partner operating the solution.

![Slide 17 groups the six opportunities into networking, analytics and AI, split-stack applications, unified data management, disaster recovery and MySQL HeatWave.](assets/slides/slide-17.png)

*The six scenarios as introduced on slide 17.*

| Scenario | Architecture question | Webinar slides |
| --- | --- | --- |
| [1. Dedicated connectivity and ExpressRoute growth](RevOpp1.md) | How does traffic from Azure applications to OCI databases change the capacity a customer needs? | 29–36 |
| [2. AI and analytics with Azure as the primary platform](RevOpp2.md) | Which parts of an Azure analytics pipeline benefit from OCI warehouse or GPU capacity? | 37–44 |
| [3. Split-stack applications with Oracle Database on OCI](RevOpp3.md) | How does an Azure application reach its Oracle database on OCI? | 45–52 |
| [4. E-Business Suite data for Azure reporting](RevOpp4.md) | How can Azure reporting teams use operational data held in E-Business Suite on OCI? | 53–60 |
| [5. Cross-cloud disaster recovery](RevOpp5.md) | Which resources must already be available when the primary application fails? | 61–68 |
| [6. MySQL HeatWave analytics for Azure applications](RevOpp6.md) | How can an Azure application use HeatWave for MySQL analytics and recover across regions? | 69–76 |

## How to read the estimates

Slides 26–27 define the scope. The examples use public USD list prices for a representative production deployment and omit regional price differences, bring-your-own-license adjustments, migration, initial setup, and development or test environments. Partner fees cover recurring operations such as monitoring, integration and governance. Use the quantities to understand each design and reprice them for the target deployment.

The itemized bill on each scenario page comes from its numbered BoM slide. Where a summary slide or annual figure differs, the scenario page identifies the discrepancy. Slide images are from the original presentation, © 2026 Oracle and/or its affiliates.
