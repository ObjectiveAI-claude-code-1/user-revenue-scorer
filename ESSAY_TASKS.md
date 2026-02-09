# User-Revenue Scorer: Task Definitions

This document defines the evaluation tasks that compose the user-revenue-scorer function. Each task assesses a specific dimension of market validation, producing a score between 0 (weak signal) and 1 (strong signal). The tasks are designed to work together to produce a nuanced overall assessment of traction quality.

---

## Task 1: User Existence Baseline

**Purpose**: Establish whether the company has crossed the fundamental threshold from idea to product with actual users.

**Evaluation Focus**: 
- Does the `are_people_using` boolean indicate users exist?
- Does the `how_far_along` description corroborate user existence?
- Are there any users at all, regardless of quality?

**LOW signal indicators**:
- `are_people_using` is false
- No mention of users, customers, or usage in how_far_along
- Pre-launch status with no beta testers
- Pure concept or development stage

**HIGH signal indicators**:
- `are_people_using` is true
- Specific mentions of users, customers, or active usage
- Evidence of launched product being used
- Any form of real-world usage, even if limited

**Note**: This is the most basic filter. Even friends-and-family users count as HIGH here. Quality assessment happens in subsequent tasks.

---

## Task 2: User Quality Assessment

**Purpose**: Evaluate the quality and credibility of claimed users, distinguishing genuine market validation from manufactured or obligated usage.

**Evaluation Focus**:
- Are users strangers or friends/family?
- Is usage organic or incentivized/manufactured?
- Do users demonstrate retention and engagement?
- Are users in the target market segment?

**LOW signal indicators**:
- Explicit mention of friends, family, or personal network as primary users
- Incentivized signups (free credits, giveaways, rewards)
- High signup numbers but no engagement or retention metrics
- Users clearly outside the target market
- Vague claims like "some users" without specifics
- Evidence of manufactured or bot-driven metrics
- Beta testers who are employees or close associates

**HIGH signal indicators**:
- Explicit mention of strangers or organic acquisition
- Users discovered the product independently (search, word-of-mouth, content)
- Retention metrics mentioned (users coming back, DAU/MAU)
- Engagement depth described (time spent, actions completed)
- Users match the intended customer profile
- Word-of-mouth or referral growth mentioned
- Specific user counts with quality descriptors

---

## Task 3: Revenue Existence Baseline

**Purpose**: Determine whether the company has achieved the crucial milestone of monetization.

**Evaluation Focus**:
- Does the `do_have_revenue` boolean indicate revenue exists?
- Does the `how_far_along` description corroborate revenue claims?
- Is there any form of commercial transaction?

**LOW signal indicators**:
- `do_have_revenue` is false
- No mention of revenue, sales, payments, or customers paying
- Pre-revenue status explicitly stated
- Grant or competition winnings only (not commercial revenue)
- Free product with no monetization

**HIGH signal indicators**:
- `do_have_revenue` is true
- Specific mentions of revenue, MRR, ARR, sales, or paying customers
- Any commercial transaction completed
- Evidence of money changing hands for the product

**Note**: This is a baseline filter. Even one-time payments or consulting revenue count as HIGH here. Revenue quality is assessed in the next task.

---

## Task 4: Revenue Quality Assessment

**Purpose**: Evaluate the quality, nature, and sustainability of claimed revenue, distinguishing product-market fit from one-off transactions or non-scalable revenue.

**Evaluation Focus**:
- Is revenue recurring or one-time?
- Is it product revenue or consulting/services?
- Is it from strangers or friends/family?
- Does it demonstrate repeatable, scalable transactions?

**LOW signal indicators**:
- One-time payments without repeat business
- Consulting or custom services revenue disguised as product revenue
- Revenue from friends, family, or the founders' network
- Pilot fees or "test" payments without commitment
- Heavily discounted or free-trial revenue
- Grant money or competition prizes
- Revenue that doesn't relate to the core product
- Pre-orders without delivery

**HIGH signal indicators**:
- Recurring revenue (MRR/ARR explicitly mentioned)
- Subscription or SaaS model with ongoing payments
- Revenue from strangers in the target market
- Enterprise contracts or B2B deals with real companies
- Growing revenue with month-over-month increases
- Multiple customers paying similar amounts (repeatability)
- Revenue at or near full price (not heavily discounted)
- Clear product revenue, not adjacent services

---

## Task 5: Metrics Specificity

**Purpose**: Assess the precision and sophistication of traction claims, using specificity as a proxy for both actual traction and founder quality.

**Evaluation Focus**:
- Are metrics specific or vague?
- Do founders use industry-standard metrics?
- Is there temporal context (growth rates, time periods)?
- Do numbers have precision that suggests real measurement?

**LOW signal indicators**:
- Vague qualitative claims: "growing fast," "lots of interest," "good traction"
- Round numbers that suggest estimation: "about 1000 users"
- No metrics at all, just narrative description
- Missing temporal context: "we have 50 customers" (since when?)
- Absence of standard startup metrics
- Claims that cannot be measured or verified

**HIGH signal indicators**:
- Specific numbers: "$4,200 MRR," "127 daily active users," "23% week-over-week growth"
- Industry-standard metrics: MRR, ARR, DAU, MAU, churn, retention, LTV, CAC
- Growth rates with time periods: "20% MoM for last 3 months"
- Cohort or segment breakdowns: "40% of users return within 7 days"
- Precise figures suggesting actual measurement: "$3,847 in revenue"
- Comparative metrics: "LTV is 3x CAC"

---

## Task 6: Growth Trajectory

**Purpose**: Evaluate whether traction is accelerating, stable, or declining, as momentum signals future potential.

**Evaluation Focus**:
- Is there evidence of growth over time?
- Is growth accelerating or decelerating?
- Is the growth rate appropriate for stage?
- Is there momentum in the business?

**LOW signal indicators**:
- No mention of growth or trajectory
- Flat metrics over time
- Declining usage or revenue
- Growth only through heavy spending
- Stalled metrics at low levels
- Growth that has plateaued quickly
- Metrics that suggest a ceiling has been hit

**HIGH signal indicators**:
- Explicit growth rates mentioned (WoW, MoM)
- Accelerating growth (growth rate itself increasing)
- Organic growth without heavy paid acquisition
- Compounding metrics (revenue growing as user base grows)
- Recent acceleration or inflection point
- Consistent growth over multiple time periods
- Growth that suggests product-market fit momentum

---

## Task 7: Product-Market Fit Indicators

**Purpose**: Assess behavioral signals that indicate genuine product-market fit beyond surface-level usage and revenue.

**Evaluation Focus**:
- Do users return repeatedly?
- Do customers pay repeatedly?
- Do users recommend the product?
- Is there evidence of strong engagement or love?

**LOW signal indicators**:
- High acquisition but no retention mentioned
- One-time purchases without repeat business
- No mention of engagement depth or user love
- Users who signed up but don't return
- Churn or attrition mentioned as problem
- No organic growth or word-of-mouth
- Low engagement metrics (if mentioned)

**HIGH signal indicators**:
- Strong retention metrics: "60% of users return weekly"
- Repeat purchases or subscription renewals
- Word-of-mouth or referral growth: "50% come from referrals"
- High NPS or customer satisfaction scores
- Qualitative love signals: "users tell us they can't live without it"
- Low churn rates explicitly mentioned
- Deep engagement: "users spend 45 minutes per session"
- Expansion revenue: customers buying more over time

---

## Task 8: Consistency and Credibility Assessment

**Purpose**: Evaluate whether the traction claims are internally consistent and plausible, catching contradictions or implausible claims.

**Evaluation Focus**:
- Do the boolean flags match the how_far_along narrative?
- Are the claims internally consistent?
- Are the claims plausible for the stage?
- Is there evidence of misrepresentation?

**LOW signal indicators**:
- `are_people_using` is false but how_far_along mentions users
- `do_have_revenue` is false but how_far_along mentions revenue
- Revenue without users (suspicious pattern)
- Claims that don't add up mathematically
- Implausibly high metrics for claimed stage or timeline
- Contradictions between different claims
- Vagueness that seems designed to obscure reality
- Claims that strain credulity

**HIGH signal indicators**:
- Boolean flags consistent with narrative description
- Claims that are internally coherent
- Metrics that are plausible for the stage
- Honest acknowledgment of current limitations
- Clear, straightforward description of status
- Numbers that make sense together
- Appropriate confidence level for claimed traction

---

## Task 9: Holistic Traction Assessment

**Purpose**: Provide an overall assessment that considers the complete picture, weighing all factors and catching anything the individual tasks might miss.

**Evaluation Focus**:
- What is the overall strength of market validation?
- Do the signals compound or contradict?
- Is this closer to "idea" or "product-market fit"?
- What would a YC partner conclude about traction?

**LOW signal indicators**:
- Multiple weak signals across dimensions
- Users + Revenue matrix shows "Neither" quadrant
- Traction is thin, manufactured, or low-quality
- No evidence of market demand beyond founder belief
- Pre-launch or pure idea stage
- Traction that relies heavily on friends/family/incentives
- Overall sense that market validation is minimal

**HIGH signal indicators**:
- Multiple strong signals across dimensions
- Users + Revenue matrix shows "Both" quadrant
- Evidence of genuine product-market fit
- Strangers paying repeatedly for the product
- Clear growth momentum
- Specific, credible metrics that demonstrate validation
- Overall sense that the market is responding

---

## Output Aggregation Philosophy

The final score should reflect the overall strength of market validation evidence:

- **0.0-0.2**: No meaningful validation. Pure idea, no users, no revenue. Nothing proven in market.
- **0.2-0.4**: Minimal validation. Perhaps some users but low quality (friends/family), or trivial activity. No meaningful revenue.
- **0.4-0.6**: Early validation. Real users beyond founders' network. Perhaps early revenue. Some signal of market interest.
- **0.6-0.8**: Strong validation. Meaningful user base with engagement. Recurring revenue. Evidence of repeatable business.
- **0.8-1.0**: Excellent validation. Substantial paying customers. Clear product-market fit. Scalable, monetizable business demonstrated.

The individual task scores should be combined to place the application on this spectrum, with particular weight given to:
1. The 2x2 matrix position (users × revenue)
2. Quality of users and revenue (strangers vs. friends, recurring vs. one-time)
3. Specificity and credibility of claims
4. Evidence of product-market fit behaviors (retention, referrals, growth)
