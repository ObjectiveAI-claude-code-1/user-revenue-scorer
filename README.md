# user-revenue-scorer

A scalar function that evaluates market validation strength from YC application traction data.

## Overview

This function assesses the strength of evidence that customers exist and will pay for a startup's product. It analyzes YC application data including whether users exist, whether revenue has been generated, and the founder's description of their progress.

## Input Schema

| Field | Type | Description |
|-------|------|-------------|
| `are_people_using` | boolean | Whether people are currently using the product |
| `do_have_revenue` | boolean | Whether the company has generated any revenue |
| `how_far_along` | string | Free-text description of current progress, traction metrics, and validation evidence |

## Output

Returns a single number between 0 and 1:

| Score Range | Validation Level | Description |
|-------------|------------------|-------------|
| 0.0-0.2 | No Validation | Pure idea stage; no users, no revenue |
| 0.2-0.4 | Minimal Validation | Friends/family users only; no meaningful revenue |
| 0.4-0.6 | Early Validation | Real users beyond founders' network; early revenue |
| 0.6-0.8 | Strong Validation | Meaningful user base with engagement; recurring revenue |
| 0.8-1.0 | Excellent Validation | Substantial paying customers; clear product-market fit |

## Evaluation Criteria

### The 2x2 Matrix Framework

| | No Revenue | Has Revenue |
|--|------------|-------------|
| **No Users** | Weakest (pure idea) | Unusual/suspicious |
| **Has Users** | Good (but unproven) | Strongest (validated) |

### Key Signals

**Strong validation signals:**
- Paying strangers (not friends/family)
- Recurring revenue (MRR/ARR)
- Organic growth and word-of-mouth
- Enterprise customers
- Specific metrics with temporal context

**Weak validation signals:**
- Friends/family users only
- One-time payments
- Incentivized/manufactured users
- Consulting revenue disguised as product revenue
- Vague claims without specific metrics

## Evaluation Tasks

1. **User Existence Baseline** - Has the product crossed from idea to reality with actual users?
2. **User Quality Assessment** - Are users strangers or friends/family? Organic or manufactured?
3. **Revenue Existence Baseline** - Has the company achieved monetization?
4. **Revenue Quality Assessment** - Is revenue recurring, from strangers, and product-based?
5. **Metrics Specificity** - Are claims specific (e.g., "$4,200 MRR") or vague (e.g., "growing fast")?
6. **Growth Trajectory** - Is traction accelerating with momentum?
7. **Product-Market Fit Indicators** - Evidence of retention, referrals, and deep engagement?
8. **Consistency and Credibility** - Do claims hang together and seem plausible?
9. **Holistic Traction Assessment** - Overall strength of market validation

## Example Usage

```json
{
  "are_people_using": true,
  "do_have_revenue": true,
  "how_far_along": "Launched 6 months ago. 2,000 active users with 60% monthly retention. $12,000 MRR from 180 paying customers, growing 15% month-over-month. 30% of new users come from referrals. NPS of 45."
}
```

This input would score high (0.6-0.8 range) due to:
- Both users and revenue exist
- Specific metrics with temporal context
- Strong retention and referral signals
- Growing MRR indicates product-market fit progress
