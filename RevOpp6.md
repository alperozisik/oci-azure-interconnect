# 6. MySQL HeatWave analytics for Azure applications

A customer-facing application stays on Azure App Service. It sends operational data over the Interconnect to MySQL HeatWave on OCI for in-memory analytics. This lets the application use MySQL for transactional and analytical work while its front end stays in Azure.

![The upper row shows Azure App Service connected to the primary OCI HeatWave system. The lower row adds a second Azure application environment and a cross-region HeatWave replica. The diagram also shows the Azure storage and data integration services.](assets/slides/slide-74.png)

*Slide 74 · The upper row shows Azure App Service connected to the primary OCI HeatWave system. The lower row adds a second Azure application environment and a cross-region HeatWave replica. The diagram also shows the Azure storage and data integration services.*

## Operating the design

The example sizes HeatWave at 32 OCPUs and 512 GB of memory. Its second-region replica and backup replication are separate cost items. The partner manages database operations, validates the integration and maintains the recovery configuration.

## Worked bill of materials

Slide 73 uses the webinar’s February 2026 production assumptions. The amounts are illustrative USD figures and exclude migration, initial setup, development and testing. The partner line covers recurring operations.

| Service | Paid to | Configuration in the bill | Qty | Monthly USD | Annual USD |
| --- | --- | --- | --- | --- | --- |
| Azure App Service | Azure | Premium (P3v3, 8 cores) | 1 | $900 | $10,800 |
| Azure Blob Storage | Azure | 2TB, geo-replicated | 1 | $250 | $3,000 |
| Azure Data Factory | Azure | Standard | 1 | $100 | $1,200 |
| Azure Site Recovery | Azure | Standard Protection | 1 | $240 | $2,880 |
| ExpressRoute Circuit | Azure | Standard Circuit (1 Gbps) | 2 | $2,000 | $24,000 |
| MySQL HeatWave Service | OCI | MySQL HeatWave | 1 | $2,634.61 | $31,975.32 |
| OCI Object Storage | OCI | 500 GB | 1 | $12.50 | $150 |
| FastConnect Circuit | OCI | FastConnect Port (1 Gbps) | 2 | $1,264.80 | $15,177.60 |
| MySQL HeatWave Cross-Region Replica | OCI | Cross-Region Replica | 1 | $1,900 | $22,800 |
| OCI Object Storage Cross-Region Replication | OCI | Replication (500 GB) | 1 | $75 | $900 |
| Managed HeatWave Ops | Partner | Managed Operations & Integration | - | $500 | $6,000 |
| Total |  |  |  | $9,876.91 | $118,522.92 |

**Reading the source.** The annual line items printed on slide 73 add up to $118,882.92. Its printed annual total is $118,522.92, which equals twelve times the monthly total. The HeatWave service row shows $31,975.32 annually against $2,634.61 monthly. Both figures are reproduced as shown.

Source slides in *Oracle – Azure Interconnect Reference Architectures & BoM* include the scenario introduction (23), the walkthrough (70–71), sizing and bill (72–73), architecture (74) and partner/customer value (75–76).

[Back to the six scenarios](README.md)
