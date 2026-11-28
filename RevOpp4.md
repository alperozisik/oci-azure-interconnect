# 4. E-Business Suite data for Azure reporting

Finance and operations run Oracle E-Business Suite (EBS) on OCI, while reporting teams use Azure. Azure Data Factory orchestrates the movement of EBS master and transaction data into Azure Data Lake Storage. Reporting tools such as Power BI can then use that data while EBS continues to serve the operational workload.

![The OCI load balancer, EBS compute and Oracle Database form the operational side. The private link joins that environment to Data Factory and Data Lake Storage on Azure.](assets/slides/slide-58.png)

*Slide 58 · The OCI load balancer, EBS compute and Oracle Database form the operational side. The private link joins that environment to Data Factory and Data Lake Storage on Azure.*

## Operating the design

The sizing example allows for 50,000 Data Factory activities and 10 TB in Azure Data Lake Storage. The partner maintains the pipelines, monitors synchronization and handles changes to the EBS source data.

## Worked bill of materials

Slide 57 uses the webinar’s February 2026 production assumptions. The amounts are illustrative USD figures and exclude migration, initial setup, development and testing. The partner line covers recurring operations.

| Service | Paid to | Configuration in the bill | Qty | Monthly USD | Annual USD |
| --- | --- | --- | --- | --- | --- |
| Azure Data Factory | Azure | Standard Pipeline | 1 | $1,000 | $12,000 |
| ExpressRoute Circuit | Azure | Standard Circuit | 2 | $4,000 | $48,000 |
| Virtual Network Gateway | Azure | ErGw3AZ | 1 | $276 | $3,312 |
| Data Lake Storage | Azure | 10TB | 1 | $204 | $2,448 |
| FastConnect Circuit | OCI | 10 Gbps, 2 ports, HA | 2 | $3,795.60 | $45,547.20 |
| EBS Compute | OCI | VM.Standard.E4.Flex | 1 | $700 | $8,400 |
| Oracle Database | OCI | 8 OCPU, 2TB storage | 1 | $1,400 | $16,800 |
| OCI Object Storage | OCI | 50TB | 1 | $1,250 | $15,000 |
| OCI Load Balancer | OCI | Flexible Load Balancer | 1 | $166.03 | $1,992.36 |
| Data Transfer (Egress) | Azure/OCI | Outbound Data Transfer | - | $150 | $1,800 |
| Managed Data Integration | Partner | Integration Service | - | $500 | $6,000 |
| Total |  |  |  | $13,441.63 | $161,299.56 |

Source slides in *Oracle – Azure Interconnect Reference Architectures & BoM* include the scenario introduction (21), the walkthrough (54–55), sizing and bill (56–57), architecture (58) and partner/customer value (59–60).

[Back to the six scenarios](README.md)
