# 1. Dedicated connectivity and ExpressRoute growth

An enterprise already runs applications on Azure and critical Oracle databases on OCI. Every live transaction and analytics job that crosses between them uses the same private connection. As more workloads join, the network team has to revisit bandwidth, redundancy and utilization.

![Follow the path from Azure App Service through the virtual network gateway and ExpressRoute to FastConnect and the OCI dynamic routing gateway. The Oracle Autonomous Transaction Processing database and its Object Storage backup sit on the OCI side.](assets/slides/slide-34.png)

*Slide 34 · Follow the path from Azure App Service through the virtual network gateway and ExpressRoute to FastConnect and the OCI dynamic routing gateway. The Oracle Autonomous Transaction Processing database and its Object Storage backup sit on the OCI side.*

## Operating the design

The example sizes two 1 Gbps connections on each side and assumes 10 TB of bidirectional traffic per month. The partner monitors utilization and tests the redundant paths as traffic grows.

## Worked bill of materials

Slide 33 uses the webinar’s February 2026 production assumptions. The amounts are illustrative USD figures and exclude migration, initial setup, development and testing. The partner line covers recurring operations.

| Service | Paid to | Configuration in the bill | Qty | Monthly USD | Annual USD |
| --- | --- | --- | --- | --- | --- |
| ExpressRoute Circuit | Azure | Standard Circuit | 2 | $1,000 | $12,000 |
| ExpressRoute Premium (Opt.) | Azure | Premium Add-on | 1 | $300 | $3,600 |
| Virtual Network Gateway | Azure | ErGw3AZ | 1 | $276 | $3,312 |
| FastConnect Circuit | OCI | FastConnect Port | 2 | $316.20 | $3,794.40 |
| DRG / VCN | OCI | DRG, VCN | - | Included | Included |
| Data Transfer (Egress) | Azure/OCI | Outbound Data Transfer | - | $150 | $1,800 |
| Managed Network Service | Partner | Managed Network Service | - | $300 | $3,600 |
| Total |  |  |  | $2,342.20 | $28,106.40 |

**Reading the source.** The provider summary on slide 36 uses different network amounts from the itemized bill on slide 33. The table below follows slide 33.

Source slides in *Oracle – Azure Interconnect Reference Architectures & BoM* include the scenario introduction (18), the walkthrough (30–31), sizing and bill (32–33), architecture (34) and partner/customer value (35–36).

[Back to the six scenarios](README.md)
