# EC2 Pricing Model Comparison

AWS EC2 pricing analysis comparing On-Demand, Reserved Instances, and Compute Savings Plans for a fintech workload running 24/7 in us-east-1.

## Table of Contents

- [Overview](#overview)
- [Project Scope](#project-scope)
- [Pricing Models Analyzed](#pricing-models-analyzed)
- [Key Findings](#key-findings)
- [Recommendation](#recommendation)
- [Files](#files)
- [Cost Comparison](#cost-comparison)
- [Getting Started](#getting-started)
- [Resources](#resources)

## Overview

This project provides a detailed analysis of AWS EC2 pricing options for OluPay's payment processing API. The analysis compares three primary pricing models to determine the most cost-effective solution for a predictable, always-on infrastructure workload.

The infrastructure consists of **4 × m5.xlarge instances** running 24/7 in the us-east-1 region.

## Project Scope

- **Instance Type:** m5.xlarge
- **Number of Instances:** 4
- **Usage Pattern:** 24/7 (always-on)
- **Region:** us-east-1
- **Workload Type:** Fintech payment processing API
- **Commitment Horizon:** Multi-year analysis (1-year and 3-year options)

## Pricing Models Analyzed

### 1. On-Demand
- No upfront commitments required
- Highest flexibility
- Hourly rate: **$0.192**
- Annual cost (4 instances): **$6,727.68**

### 2. Reserved Instances (RI)
Three payment options analyzed:

#### No Upfront
- 1-Year: $0.121/hour | **37% savings** | Annual: $4,239.84
- 3-Year: $0.083/hour | **57% savings** | Annual: $2,908.32

#### Partial Upfront
- 1-Year: $0.116/hour | **39.5% savings** | Annual: $4,064.64
- 3-Year: $0.076/hour | **60% savings** | Annual: $2,663.04

#### All Upfront
- 1-Year: $0.113/hour | **41.1% savings** | Annual: $3,959.52
- 3-Year: $0.072/hour | **62% savings** | Annual: $2,522.88

### 3. Compute Savings Plans
- 1-Year, No Upfront
- Hourly rate: **$0.141**
- Annual cost (4 instances): **$4,938.24**
- Savings: **27%**
- Greater flexibility (cross-instance, region, OS, services)

## Key Findings

| Metric | On-Demand | 1-Year RI | 3-Year RI | Compute Savings Plan |
|--------|-----------|----------|----------|---------------------|
| **Annual Cost** | $6,727.68 | $4,239.84 | $2,908.32 | $4,938.24 |
| **Monthly Cost** | $560.64 | $353.32 | $242.36 | $411.52 |
| **Savings vs On-Demand** | 0% | 37% | **57%** | 27% |
| **Commitment** | None | 1 year | 3 years | 1 year |
| **Capacity Reservation** | No | Yes | Yes | No |
| **Flexibility** | Highest | Low | Low | High |

## Recommendation

**Adopt 3-Year Standard Reserved Instances with No Upfront payment.**

### Rationale:
- Reduces annual compute cost from **$6,727.68 to $2,908.32**
- Annual savings: **$3,819.36 (57%)**
- Provides guaranteed capacity for predictable, always-on workload
- Although Compute Savings Plans offer greater flexibility, the workload is stable enough that the deeper cost savings from a 3-year RI provide the best long-term value
- No upfront payment reduces financial commitment while still achieving maximum savings

## Files

- **`AWS_PRICING_ANALYSIS.md`** - Detailed pricing calculations and comparisons
- **`README.md`** - This file

## Cost Comparison

### Annual Savings with Recommended Plan
- **Current (On-Demand):** $6,727.68
- **Recommended (3-Year RI, No Upfront):** $2,908.32
- **Total Annual Savings:** $3,819.36
- **3-Year Total Savings:** $11,458.08

## Getting Started

1. Review the [AWS_PRICING_ANALYSIS.md](AWS_PRICING_ANALYSIS.md) file for detailed calculations
2. Consult the pricing tables in that document for specific payment options
3. Consider your organization's cash flow and commitment capacity
4. Implement the recommended plan or choose an alternative based on your risk tolerance and flexibility needs

## Resources

- [AWS EC2 Pricing - On-Demand](https://aws.amazon.com/ec2/pricing/on-demand/)
- [AWS EC2 Pricing - Reserved Instances](https://aws.amazon.com/ec2/pricing/reserved-instances/pricing/)
- [AWS Savings Plans Pricing](https://aws.amazon.com/savingsplans/pricing/)
- [AWS Pricing Calculator](https://calculator.aws/)

---

**Last Updated:** June 2, 2026
