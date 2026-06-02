# ANNUAL ON-DEMAND COST CALCULATION

**Reference:** https://aws.amazon.com/ec2/pricing/on-demand/

**Instance type:** m5.xlarge
- Hourly rate = $0.192
- Number of instances = 4

**Calculation:**
```
Annual On-Demand cost = Hourly rate × Hours per day × Days per year × Number of instances
Annual On-Demand cost = $0.192 × 24 × 365 × 4 = $6,727.68
```

---

# ANNUAL RESERVED INSTANCE SAVINGS CALCULATION

**Reference:** https://aws.amazon.com/ec2/pricing/reserved-instances/pricing/

## PAYMENT OPTIONS: NO UPFRONT

**Instance type:** m5.xlarge
- Hourly rate = $0.121
- Number of instances = 4

**Annual On-Demand cost:**
```
$0.121 × 24 × 365 × 4 = $4,239.84
```

**3-Year Standard RI (No upfront)**
- Hourly rate = $0.083
- Number of Instances = 4

**Annual RI cost:**
```
$0.083 × 24 × 365 × 4 = $2,908.32
```

**Savings Calculation:**
```
Savings % = (On-Demand Rate - RI Effective Rate) ÷ On-Demand Rate × 100%
          = ($0.1920 - $0.083) ÷ $0.1920 × 100%
          = $0.109 ÷ $0.1920 × 100%
          = 0.5677 × 100%
          = 56.77% (rounds to 57%)
```

---

## PAYMENT OPTIONS: PARTIAL UPFRONT

**Instance type:** m5.xlarge
- Hourly rate = $0.116
- Number of instances = 4

**Annual On-Demand cost:**
```
$0.116 × 24 × 365 × 4 = $4,064.64
```

**3-Year Standard RI (Partial upfront)**
- Hourly rate = $0.076
- Number of Instances = 4

**Annual RI cost:**
```
$0.076 × 24 × 365 × 4 = $2,663.04
```

**Savings Calculation:**
```
Savings % = (On-Demand Rate - RI Effective Rate) ÷ On-Demand Rate × 100%
          = ($0.1920 – $0.076) ÷ $0.1920 × 100%
          = 60%
```

---

## PAYMENT OPTIONS: ALL UPFRONT

**Instance type:** m5.xlarge
- Hourly rate = $0.113
- Number of instances = 4

**Annual On-Demand cost:**
```
$0.113 × 24 × 365 × 4 = $3,959.52
```

**RI monthly fees:** $0.00

**3-Year Standard RI (All upfront)**
- Hourly rate = $0.072
- Number of Instances = 4

**Annual RI cost:**
```
$0.072 × 24 × 365 × 4 = $2,522.88
```

**Savings Calculation:**
```
Savings % = (On-Demand Rate - RI Effective Rate) ÷ On-Demand Rate × 100%
          = ($0.1920 – $0.072) ÷ $0.1920 × 100%
          = 62%
```

---

# PRICING TABLE I

| Pricing Model | Term | Payment Option | Upfront Fee (4 instances) | Monthly Fee (4 instances) | Effective Hourly Rate | Annual Cost (4 instances) | Savings vs On-Demand |
|---|---|---|---|---|---|---|---|
| On-Demand | N/A | N/A | $0 | $560.64 | $0.1920 | $6,727.68 | 0% |
| Standard RI | 1-Year | No Upfront | $0 | $353.32 | $0.121 | $4,239.84 | 37% |
| Standard RI | 1-Year | Partial Upfront | ~$600 | ~$200 | $0.116 | $4,064.64 | 39.5% |
| Standard RI | 1-Year | All Upfront | ~$1,200 | $0 | $0.113 | $3,959.52 | 41.1% |
| Standard RI | 3-Year | No Upfront | $0 | $242.36 | $0.083 | $2,908.32 | 57% |
| Standard RI | 3-Year | Partial Upfront | $4,036 | $110.96 | $0.076 | $2,663.04 | 60% |
| Standard RI | 3-Year | All Upfront | $7,588 | $0 | $0.072 | $2,522.88 | 62% |

---

# ANNUAL SAVINGS PLANS CALCULATIONS

**Reference:** https://aws.amazon.com/savingsplans/pricing/

**On-Demand rate:** $0.192

**Annual On-Demand (4 instances):**
```
$0.192 × 24 × 365 × 4 = $6,727.68
```

**Savings Plans rate:** $0.141

**Annual Savings Plan (4 instances):**
```
$0.141 × 24 × 365 × 4 = $4,938.24
```

**Total Savings:** $1,789.44

**Savings Percentage:**
```
Savings % = ($0.192 - $0.141) ÷ $0.192 × 100%
          = $0.051 ÷ $0.192 × 100%
          = 0.265625 × 100%
          ≈ 27%
```

---

# PRICING TABLE II

| Pricing Model | Term / Payment | Hourly Rate (1 instance) | Annual Cost (4 instances) | Savings vs On-Demand | Flexibility | Commitment |
|---|---|---|---|---|---|---|
| On-Demand | N/A | $0.1920 | $6,727.68 | 0% | Highest | None |
| Compute Savings Plan | 1-year, No Upfront | $0.141 | $4,938.24 | 27% | High (cross-instance, region, OS, services) | $0.564/hour |
| Standard RI | 1-year, No Upfront | $0.121 | $4,239.84 | 37% | Low (locked to instance family, region, OS, tenancy) | 1 year |
| Standard RI | 3-year, No Upfront | $0.083 | $2,908.32 | 57% | Low (locked to instance family, region, OS, tenancy) | 3 years |
| Standard RI | 3-year, All Upfront | $0.072 | $2,522.88 | 62% | Low (locked to instance family, region, OS, tenancy) | 3 years + upfront |

---

# FINAL RECOMMENDATION

## CTO Version

For OluPay's payment processing API running 4 × m5.xlarge instances 24/7, I recommend adopting **3-year Standard Reserved Instances with No Upfront payment**. This reduces annual compute cost from $6,727.68 to $2,908.32, saving **$3,819.36 per year (57%)** while ensuring guaranteed capacity for this predictable, always-on workload. Although Compute Savings Plans offer greater flexibility, the workload is stable enough that the deeper cost savings from a 3-year Reserved Instance provide the best long-term value for OluPay's infrastructure needs.

---

# FINAL COMPARISON TABLE

| Metric | On-Demand | 1-Year RI | 3-Year RI (Recommended) | Compute Savings Plan |
|---|---|---|---|---|
| Annual Cost | $6,727.68 | $4,239.84 | $2,908.32 | $4,938.24 |
| Monthly Cost | $560.64 | $353.32 | $242.36 | $411.52 |
| Savings vs On-Demand | 0% | 37% | 57% | 27% |
| Commitment | None | 1 year | 3 years | 1 year |
| Capacity Reservation | No | Yes | Yes | No |
| Flexibility | Highest | Low (instance-specific) | Low (instance-specific) | High (cross-service/family) |
