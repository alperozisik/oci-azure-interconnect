# 5. Cross-cloud disaster recovery

The customer runs its primary applications on Azure and needs a recovery environment on OCI. The design provisions standby compute, database and storage so recovery can proceed after an outage. The recovery plan has to cover replication, failover and the return to normal operation.

![Read the diagram in two directions. The horizontal paths connect Azure and OCI in each region pair. The vertical paths show the regional resilience design, including OCI database and storage replication. Azure Site Recovery appears on the Azure side.](assets/slides/slide-66.png)

*Slide 66 · Read the diagram in two directions. The horizontal paths connect Azure and OCI in each region pair. The vertical paths show the regional resilience design, including OCI database and storage replication. Azure Site Recovery appears on the Azure side.*

## Operating the design

The bill includes protection for 40 Azure instances, two OCI standby compute instances and four FastConnect ports across two regions. The partner monitors replication, rehearses failover and keeps the recovery runbook aligned with production changes.

## Worked bill of materials

Slide 65 uses the webinar’s February 2026 production assumptions. The amounts are illustrative USD figures and exclude migration, initial setup, development and testing. The partner line covers recurring operations.

| Service | Paid to | Configuration in the bill | Qty | Monthly USD | Annual USD |
| --- | --- | --- | --- | --- | --- |
| Azure Site Recovery | Azure | Standard Protection | 40 | $480 | $5,760 |
| Blob Storage | Azure | 20TB | 2 | $408 | $4,896 |
| ExpressRoute Circuit | Azure | Standard Circuit, 2Gbps | 4 | $8,000 | $96,000 |
| Virtual Network Gateway | Azure | ErGw3AZ | 2 | $552 | $6,624 |
| FastConnect Circuit | OCI | 10Gbps, 4 ports | 4 | $7,591.20 | $91,094.40 |
| Compute (DR Standby) | OCI | VM.Standard.E4.Flex, 8 OCPU | 2 | $349.21 | $4,190.52 |
| Compute (App Tier) | OCI | VM.Standard.E4.Flex, 8 OCPU | 4 | $1,181.34 | $14,176.08 |
| Oracle Database (Autonomous) | OCI | 2 peak | 2 | $2,016 | $24,192 |
| Object Storage | OCI | 50TB | 1 | $523.99 | $6,287.88 |
| Block Volume | OCI | Standard Block Volume | 2 | $243.72 | $2,924.64 |
| Data Transfer (Egress) | Azure/OCI | Outbound Data Transfer | - | $300 | $3,600 |
| Managed DR Service | Partner | DR Automation/Monitoring | - | $400 | $4,800 |
| Total |  |  |  | $22,045.46 | $264,545.52 |

**Reading the source.** The sizing slide lists four Azure virtual network gateways, while the bill prices two. The quantities and costs below follow slide 65.

Source slides in *Oracle – Azure Interconnect Reference Architectures & BoM* include the scenario introduction (22), the walkthrough (62–63), sizing and bill (64–65), architecture (66) and partner/customer value (67–68).

[Back to the six scenarios](README.md)
