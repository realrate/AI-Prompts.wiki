At RealRate we are using AI to run our develeopment and products. 
Here are links to control the related costs. 
Holger has the access credentials. 

# ChatGPT

Used by the customers via the website chatbot and by the team directly. 

## Usage
**https://platform.openai.com/settings/organization/usage**

## Limits

Tier-based  
| Concept         | Role / Purpose         | Time Scope | Enforcement Type |
|-----------------|------------------------|------------|------------------|
| Budget          | Planning               | Monthly    | Soft control     |
| Usage limit     | Financial safety brake | Monthly    | Hard stop        |
| Rate limits     | Technical safety rails | Tokens or requests per minute / day <br> TPM, RPM, RPD | Hard stop |

https://platform.openai.com/settings/organization/limits

# GitHub

Used by the team to run GitHub Actions workflows and GitHub Copilot.

## Usage

### Overview

| Billing Term | Meaning                                      |
|--------------|----------------------------------------------|
| Gross        | Metered usage (before inclusions or credits) |
| Included     | Included usage (covered by plan or quota)    |
| Net          | Billed amount (after inclusions and credits) |

https://github.com/organizations/realrate/settings/billing

### By SKUs

Stock Keeping Units = billable products

| SKU / Product             | Cost Type        | Cost Characteristics                         |
|---------------------------|------------------|----------------------------------------------|
| Copilot Business          | Fixed            | Monthly seat-based cost, allocated over time |
| Copilot Premium Requests  | Variable         | Additional usage-driven, billed per request  |
| GitHub Actions            | Variable         | Usage-driven (compute minutes, storage)      |

https://github.com/organizations/realrate/settings/billing/usage?group=2

### Premium Requests

Billed requests exceeding the premium requests usage included with Copilot licenses.

**https://github.com/organizations/realrate/settings/billing/premium_requests_usage?group=1&chart_selection=1**

## Budgets
https://github.com/organizations/realrate/settings/billing/budgets