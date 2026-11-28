# 2. AI and analytics with Azure as the primary platform

The analytics team already uses Azure Synapse and Data Lake Storage. It wants to train models or process selected datasets on OCI while keeping its existing Azure workflow. Data travels over the private connection to Autonomous Data Warehouse or to an RDMA-enabled GPU cluster for compute-intensive work.

![Synapse and Data Lake Storage are on the Azure side. The OCI side groups the warehouse, GPU compute and Object Storage behind its routing gateway.](assets/slides/slide-42.png)

*Slide 42 · Synapse and Data Lake Storage are on the Azure side. The OCI side groups the warehouse, GPU compute and Object Storage behind its routing gateway.*

## Operating the design

The single A100 GPU node is budgeted for 730 hours. It is the largest line item, so the runtime of the training workload matters more to this example than the storage line alone. The partner builds the pipelines and monitors transfers and job execution across both clouds.

## Worked bill of materials

Slide 41 uses the webinar’s February 2026 production assumptions. The amounts are illustrative USD figures and exclude migration, initial setup, development and testing. The partner line covers recurring operations.

| Service | Paid to | Configuration in the bill | Qty | Monthly USD | Annual USD |
| --- | --- | --- | --- | --- | --- |
| Azure Synapse Analytics | Azure | DWU100c | 1 | $1,512 | $18,144 |
| ExpressRoute Circuit | Azure | 1 Gbps Circuit | 2 | $2,000 | $24,000 |
| ExpressRoute Premium (Opt.) | Azure | Premium Add-on | 1 | $300 | $3,600 |
| Virtual Network Gateway | Azure | ErGw3AZ | 1 | $276 | $3,312 |
| Data Lake Storage | Azure | 10TB | 1 | $204 | $2,448 |
| FastConnect Circuit | OCI | FastConnect 1 Gbps | 2 | $405.48 | $4,865.76 |
| Autonomous Data Warehouse | OCI | 1 OCPU, 10TB storage + 30TB backup | 1 | $1,780.62 | $21,367.44 |
| OCI GPU Compute Cluster | OCI | BM.GPU.A100.8 (RDMA-enabled) | 1 | $14,000 | $168,000 |
| OCI Object Storage | OCI | 7.168TB | 1 | $182.53 | $2,190.36 |
| Data Transfer (Egress) | Azure/OCI | Outbound Data Transfer | - | $150 | $1,800 |
| Managed Data Integration | Partner | Integration Service | - | $500 | $6,000 |
| Total |  |  |  | $21,310.63 | $255,727.56 |

Source slides in *Oracle – Azure Interconnect Reference Architectures & BoM* include the scenario introduction (19), the walkthrough (38–39), sizing and bill (40–41), architecture (42) and partner/customer value (43–44).

[Back to the six scenarios](README.md)
