# User-Revenue Scorer: An Essay on Validating Market Traction

## Purpose and Philosophy

The user-revenue-scorer is a scalar function designed to evaluate the strength of market validation evidence from Y Combinator application materials. It addresses one of the most fundamental questions in startup evaluation: **Has this company demonstrated that real people will pay real money for what they're building?**

This function operates on a simple but profound insight: startups exist at the intersection of execution and market demand. While vision, team quality, and technical innovation all matter, nothing substitutes for evidence that customers exist and will pay. The user-revenue-scorer quantifies this evidence along a continuous scale from 0 (pure idea, no validation) to 1 (clear product-market fit with substantial paying customers).

## The Inputs: A Structured View of Traction

The function accepts three inputs that together paint a picture of a startup's current traction:

### are_people_using (boolean)
This binary flag indicates whether the product has any users at all. It's the first gate—a startup with no users has not yet crossed the threshold from concept to reality. However, this boolean alone is insufficient; what matters is not merely *that* people are using the product, but *who* those people are and *why* they're using it.

### do_have_revenue (boolean)
Revenue represents the ultimate market signal. When someone parts with money, they're making a concrete statement about value. This boolean separates companies that have achieved the crucial milestone of monetization from those still operating on promises and potential.

### how_far_along (string)
This free-text field provides the nuance that the boolean flags cannot capture. Here, founders describe their progress with specificity—or vagueness that itself tells a story. The richness of this input allows the function to assess not just whether traction exists, but its quality, source, and trajectory.

## The Output: A Continuous Signal of Validation

The function produces a single scalar value between 0 and 1. This output is not merely a mechanical combination of the inputs but a nuanced assessment of validation quality. The scale is defined as:

- **0.0-0.2 (No Validation)**: Pure idea stage. No users, no revenue. The startup exists only in the founders' imagination and perhaps a pitch deck.
- **0.2-0.4 (Minimal Validation)**: Friends and family users only, or trivial, manufactured usage. No meaningful revenue. The company has activity but hasn't proven anything to strangers.
- **0.4-0.6 (Early Validation)**: Real users beyond the founders' network. Perhaps early revenue. The company has begun to demonstrate that strangers find value in what they're building.
- **0.6-0.8 (Strong Validation)**: A meaningful user base with genuine engagement. Recurring revenue. The company has evidence of a repeatable business, not just one-off transactions.
- **0.8-1.0 (Excellent Validation)**: Substantial paying customers in the target market. Clear product-market fit. The company has demonstrated not just demand but a scalable, monetizable business.

## The 2x2 Matrix: A Framework for Evaluation

At the heart of this function lies a simple but powerful framework: the user-revenue matrix.

|                    | **No Revenue**           | **Has Revenue**           |
|--------------------|--------------------------|---------------------------|
| **No Users**       | Weakest (pure idea)      | Unusual/suspicious        |
| **Has Users**      | Good (but unproven)      | Strongest (validated)     |

### Quadrant Analysis

**Users + Revenue (Strongest)**: This is the gold standard. When strangers pay money for a product, they're casting the most meaningful vote possible. This combination indicates the company has found something people want *and* are willing to pay for.

**Users Only (Good)**: Many successful companies start here. Usage without revenue can indicate genuine value creation even if monetization hasn't begun. However, the quality of these users matters enormously. Free users are easy to acquire; paying customers prove something deeper.

**Revenue Only (Unusual)**: This quadrant is inherently suspicious. How can a company have revenue without users? This might indicate consulting revenue (work-for-hire disguised as product), pre-orders without delivery, or misrepresentation. The function must probe carefully when encountering this pattern.

**Neither (Weakest)**: This is the starting point for every company, but applications should show some progress beyond it. A company with no users and no revenue is asking to be evaluated purely on potential—which is the riskiest evaluation.

## Quality Dimensions: Not All Traction Is Created Equal

### Quality of Users

The function must distinguish between users who represent genuine validation and those who don't:

**Strong User Signals**:
- **Strangers**: People with no social obligation to the founders who chose the product on its merits
- **Organic acquisition**: Users who discovered the product themselves, indicating genuine demand
- **Retention**: Users who return repeatedly, demonstrating ongoing value
- **Engagement depth**: Users who spend significant time or complete core actions
- **Target market alignment**: Users who fit the ideal customer profile, not just anyone
- **Word-of-mouth referrals**: Users who actively recommend the product to others

**Weak User Signals**:
- **Friends and family**: People using the product as a favor, not from genuine need
- **Incentivized users**: People who signed up for rewards, credits, or giveaways
- **One-time visitors**: High signups but no return usage
- **Wrong segment**: Users outside the target market who may not represent scalable demand
- **Manufactured metrics**: Bots, fake accounts, or manipulated usage numbers

The function must read between the lines. When founders say "we have 1,000 users," the crucial question is: 1,000 *what kind* of users?

### Quality of Revenue

Just as not all users are equal, not all revenue dollars carry the same signal:

**Strong Revenue Signals**:
- **Recurring revenue (MRR/ARR)**: Subscriptions indicate ongoing value and predictable business
- **Paying strangers**: Money from people outside the founders' network
- **Product revenue**: Money paid for the core product, not adjacent services
- **Enterprise contracts**: B2B deals with established companies willing to pay significant amounts
- **Growing revenue**: Month-over-month growth indicating momentum
- **Healthy unit economics**: Revenue that exceeds customer acquisition cost
- **Multi-cohort retention**: Customers from different time periods all continuing to pay

**Weak Revenue Signals**:
- **One-time payments**: Single transactions without repeat business
- **Consulting/services revenue**: Money for custom work that doesn't scale
- **Pilot revenue**: Small amounts paid to "test" the product without commitment
- **Grant or competition money**: Non-commercial revenue that doesn't indicate market demand
- **Family/friends payments**: Money from social obligation rather than value perception
- **Heavily discounted or subsidized transactions**: Revenue that doesn't reflect true willingness to pay

The function must assess not just *whether* revenue exists but *what kind* of revenue it is.

## Specific Metrics: The Language of Traction

Sophisticated founders speak in specific metrics. The function should recognize and value:

- **MRR (Monthly Recurring Revenue)**: The gold standard metric for subscription businesses
- **ARR (Annual Recurring Revenue)**: MRR × 12, common for enterprise sales
- **Growth rate**: Week-over-week or month-over-month percentage increases
- **Retention/churn**: What percentage of users or revenue is retained over time
- **DAU/MAU ratio**: Daily vs. monthly active users indicates engagement depth
- **LTV (Lifetime Value)**: Expected total revenue from a customer relationship
- **CAC (Customer Acquisition Cost)**: What it costs to acquire each customer
- **NPS (Net Promoter Score)**: How likely users are to recommend the product

The presence of these metrics indicates founders who understand their business deeply. Absence may indicate early stage or lack of analytical rigor.

## Evaluative Dimensions

The function evaluates traction across multiple dimensions, each probing a different aspect of validation quality:

### 1. User Existence and Nature
Does the product have users? Who are they? The function must distinguish between real engagement and vanity metrics. A founder who says "10 daily active users who love us" may be more validated than one claiming "50,000 signups."

### 2. User Quality Assessment
Are users strangers or friends? Organic or manufactured? Retained or churning? The function examines the texture of user claims to assess whether they represent genuine market validation.

### 3. Revenue Existence and Type
Does the company have revenue? Is it product revenue or consulting? Recurring or one-time? The nature of revenue matters as much as its existence.

### 4. Revenue Quality Assessment
Is revenue from strangers? Is it growing? Does it indicate repeatable transactions with positive unit economics? Revenue quality determines whether a company has found a business or just made a sale.

### 5. Metrics Specificity
Do founders speak in specific numbers or vague generalities? Specificity indicates both traction and founder sophistication. "We're growing fast" versus "We grew 20% week-over-week for the last 8 weeks" tells very different stories.

### 6. Growth Trajectory
Is traction accelerating, steady, or declining? Early-stage companies should show momentum. Flat metrics at small scale may indicate a ceiling rather than a floor.

### 7. Market Fit Indicators
Do users come back? Do they pay repeatedly? Do they refer others? These behaviors indicate not just initial interest but genuine product-market fit.

### 8. Credibility and Consistency
Do the claims hang together? Does the narrative make sense? Inconsistencies between boolean flags and the how_far_along description may indicate confusion or misrepresentation.

## The Epistemology of Traction Claims

The function must navigate the inherent uncertainty in founder-reported metrics:

**Selection Bias**: Founders present their best numbers. The function should assume positive framing and look for what's *not* said as much as what is.

**Definitional Ambiguity**: What counts as a "user"? A signup? Someone who completed onboarding? Daily active? The function must consider how metrics might be defined favorably.

**Temporal Specificity**: Are the metrics current? Growing? From what starting point? "We have 100 customers" means different things at month 1 versus month 12.

**Verification Impossibility**: The function cannot verify claims. It must assess plausibility and internal consistency, knowing that some claims may be optimistic.

## Boundary Cases and Edge Conditions

### The Pre-Launch Company
Some companies are pre-launch but have strong signals: letters of intent, pre-orders, waitlists. The function should recognize these as partial validation while acknowledging they're not equivalent to actual usage and revenue.

### The Pivot
A company may have users and revenue from a previous iteration that doesn't apply to their current direction. The function should assess relevance, not just existence.

### The Enterprise Sale
Enterprise B2B companies may have few customers but significant revenue. One $1M contract from a Fortune 500 company may indicate more validation than 10,000 free consumer signups.

### The Marketplace
Two-sided marketplaces face chicken-and-egg problems. The function should assess whether both sides show traction, not just one.

### The Deep Tech Company
Some companies require years of R&D before market validation is possible. The function should distinguish between "no validation yet" and "validation not applicable yet," though it will score both relatively low on this particular dimension.

## Values and Sentiments Underlying the Function

### Empiricism Over Optimism
The function values demonstrated results over projected potential. What has happened matters more than what might happen.

### Quality Over Quantity
A small number of highly engaged, paying strangers indicates more than a large number of passive, incentivized friends.

### Specificity Over Vagueness
Concrete metrics indicate both traction and founder quality. Vague claims earn skepticism.

### Recurring Over One-Time
Repeated transactions indicate sustainable value creation. One-time payments might be luck.

### Strangers Over Friends
Validation from people with no social obligation to the founders carries more weight.

### Organic Over Manufactured
Growth that happens naturally indicates market pull. Growth from heavy spending indicates market push.

### Consistency Over Contradiction
Claims should hang together logically. Internal inconsistency undermines credibility.

## Integration in the Broader Evaluation

The user-revenue-scorer is one dimension of startup evaluation, not the only dimension. A company with perfect traction but no defensibility might score highly here but poorly elsewhere. A company with no traction but exceptional team and market might score poorly here but warrant investment anyway.

This function answers a specific question: **How strong is the evidence that customers exist and will pay?** It does so with nuance, recognizing that traction comes in many forms and qualities, and that the difference between "some traction" and "strong traction" often matters more than the difference between "no traction" and "some traction."

The ultimate purpose is to help identify companies that have begun the crucial work of proving their business in the market—separating those who have validated hypotheses from those still operating on faith.

## Conclusion

The user-revenue-scorer embodies a fundamental truth about startups: the market is the ultimate arbiter of value. While vision and execution matter enormously, nothing substitutes for evidence that customers exist and will pay. This function provides a structured, nuanced assessment of that evidence, helping to separate companies with genuine market validation from those still searching for it.

By examining not just whether traction exists but what kind of traction it is, the function captures the complexity of early-stage validation while producing a single, comparable score. In doing so, it serves as one essential lens through which to view the most important question any startup must answer: **Will anyone pay for this?**
