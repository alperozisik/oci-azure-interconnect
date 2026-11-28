# 3. Split-stack applications with Oracle Database on OCI

A team wants to modernize its customer-facing application on Azure while retaining Oracle Database on OCI. A request from Azure App Service or an AKS workload crosses the Interconnect to the database. Both tiers therefore participate in the performance the user experiences.

![Start at App Service or the AKS cluster on the right. Follow the Azure gateway and private connection to the OCI routing gateway and the Autonomous Transaction Processing database on the left.](assets/slides/slide-50.png)

*Slide 50 · Start at App Service or the AKS cluster on the right. Follow the Azure gateway and private connection to the OCI routing gateway and the Autonomous Transaction Processing database on the left.*

## Operating the design

The diagram shows two possible application runtimes. The bill prices App Service and an autoscaling Autonomous Database. The partner validates application-to-database performance before cutover and coordinates releases across both tiers afterward.

## Worked bill of materials

Slide 49 uses the webinar’s February 2026 production assumptions. The amounts are illustrative USD figures and exclude migration, initial setup, development and testing. The partner line covers recurring operations.

| Service | Paid to | Configuration in the bill | Qty | Monthly USD | Annual USD |
| --- | --- | --- | --- | --- | --- |
| Azure App Service | Azure | P3v3 | 1 | $618 | $7,416 |
| ExpressRoute Circuit | Azure | Standard Circuit | 2 | $2,000 | $24,000 |
| Virtual Network Gateway | Azure | ErGw3AZ | 1 | $276 | $3,312 |
| FastConnect Circuit | OCI | FastConnect Port | 2 | $632.40 | $7,588.80 |
| Autonomous Database | OCI | 8 peak/3 base ECPU, 1TB + 3TB backup, autoscaling enabled | 1 | $1,130.77 | $13,569.24 |
| Data Transfer (Egress) | Azure/OCI | Outbound Data Transfer | - | $80 | $960 |
| Managed Integration Service | Partner | Integration Service | - | $300 | $3,600 |
| Total |  |  |  | $5,037.17 | $60,446.04 |

**Reading the source.** The provider summary on slide 52 labels the OCI services differently. The architecture and itemized bill on slides 47–50 identify Autonomous Database and FastConnect for this workload.

Source slides in *Oracle – Azure Interconnect Reference Architectures & BoM* include the scenario introduction (20), the walkthrough (46–47), sizing and bill (48–49), architecture (50) and partner/customer value (51–52).

[Back to the six scenarios](README.md)
