# OCI–Azure interconnect scenarios

Where should the application run, where should its data live, and what will it cost to connect them? I developed these six scenarios for partner engineers comparing designs that use Microsoft Azure and Oracle Cloud Infrastructure (OCI). Each one includes a workload, the services on both sides, usage assumptions, and a monthly bill of materials.

**Start with the [split-stack application](RevOpp3.md).** The application stays on Azure while its Oracle database runs on OCI. Follow a request across ExpressRoute and FastConnect, then use the bill of materials to see which costs come from the connection and which come from running the workload.

| Scenario | Design question |
| --- | --- |
| [1. Dedicated connectivity](RevOpp1.md) | How does growing traffic between Azure applications and OCI databases affect the capacity and cost of the connection? |
| [2. Analytics and AI](RevOpp2.md) | Which Azure data needs to move to OCI for warehousing, analytics, or model processing? |
| [3. Split-stack application](RevOpp3.md) | What does it take to keep the application tier on Azure and the Oracle database tier on OCI? |
| [4. E-Business Suite and shared reporting](RevOpp4.md) | How can teams make EBS data on OCI available to reporting tools on Azure? |
| [5. Cross-cloud disaster recovery](RevOpp5.md) | What needs to be replicated or provisioned on OCI to recover a workload normally hosted on Azure? |
| [6. MySQL HeatWave](RevOpp6.md) | How can an application on Azure use MySQL HeatWave on OCI for analytics? |

The cost tables are worked examples. For a customer estimate, update the region, traffic volumes, capacity, and unit prices for the proposed deployment.
