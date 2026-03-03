# Impact Estimation Framework

## Overview

A systematic approach to estimating the business impact of product features before building them. Helps PMs make data-backed cases for prioritization and resource allocation.

**Impact = Users Affected × Current Action Rate × Expected Lift × Value per Action**

## When to Use

**Good fit:**
- Justifying major feature investments
- Quarterly planning and roadmap prioritization
- Stakeholder alignment on priorities
- Building business cases for leadership

**Not ideal:**
- Small bug fixes (overhead not worth it)
- Features with no measurable business metric
- Highly exploratory or research-oriented work

## The Framework

### Step 1: Users Affected

**Question:** How many users will be exposed to this feature?

**Examples:**
- All new signups: 5,000 users/month
- Existing users who see onboarding: 70% of signups = 3,500 users/month
- Enterprise customers only: 500 users/month

**Considerations:**
- Gradual rollout or 100% launch?
- Targeting specific segments?
- Adoption curve (not everyone uses features immediately)

### Step 2: Current Action Rate

**Question:** What percentage of users currently take the desired action?

**Examples:**
- Activation rate: 45% of signups complete first task
- Invite rate: 12% of users invite a teammate
- Feature adoption: 23% of users use advanced filters

**How to find:**
- Query analytics (Mixpanel, Amplitude)
- Export usage data and calculate baseline
- Segment by user type if relevant

### Step 3: Expected Lift

**Question:** How much will this feature improve the action rate?

**Sources for estimates:**
1. Similar features you've shipped: "Last onboarding improvement gave +8pp lift"
2. Competitor benchmarks: "Linear's activation is 65%, we're at 45%"
3. User research: "60% of drop-offs are due to X, fixing X could recover 60% of that"
4. A/B test results from similar features
5. Expert judgment from team

**Pro tip:** Create three scenarios (pessimistic, realistic, optimistic) to bound estimates.

**Example:**
- Current: 45% activation
- Problem: 60% drop-off due to confusion (from survey)
- Conservative estimate: Recover 20% of drop-off = +13pp lift to 58%

### Step 4: Value per Action

**Question:** What is each incremental action worth to the business?

**For activation improvements:**
- Activated user → Paying customer conversion: 60%
- Average revenue per user: $12/month
- Average customer lifetime: 24 months
- **Value per activated user:** $12 × 60% × 24 = $172.80 LTV

**For retention improvements:**
- Each percentage point retention = X users stay longer
- Extended LTV = retention improvement × ARPU × extended months

**For viral features:**
- Each invite → 40% acceptance → 60% activation → 60% conversion
- **Value per invite:** 40% × 60% × 60% × $172.80 = $41.47

### Step 5: Calculate Impact

**Example: Guided Onboarding**

**Current State:**
- Users affected: 3,500/month (70% of 5,000 signups)
- Current activation: 45%
- Value per activation: $172.80 LTV

**Projected Impact:**
- Expected lift: 45% → 58% (+13pp)
- New activated users: 2,030/month
- Incremental users: +130/month
- Annual LTV value: 130 × 12 × $172.80 = $269,856
- Year 1 revenue: 130 × 12 × $12 × 60% = $134,784 ARR

**Investment:**
- Engineering: $100,000

**ROI:**
- Year 1: 1.35x
- 3-year LTV: 2.7x

## Three Scenarios Approach

Always create three scenarios to acknowledge uncertainty:

**Pessimistic (20th percentile):**
- Lower adoption (30% vs 70%)
- Lower lift (45% → 50% vs 58%)
- Minimum expected impact

**Realistic (50th percentile):**
- Expected adoption (70%)
- Conservative lift based on data (45% → 58%)
- Most likely case

**Optimistic (80th percentile):**
- High adoption (90%)
- Strong lift plus secondary effects (45% → 62% + retention)
- Best-case if everything works

## Common Mistakes

**Don't:**
- Assume 100% of users will use the feature
- Take the most optimistic benchmark
- Forget conversion rates in value calculation
- Include every possible secondary effect
- Present a single number without uncertainty

**Do:**
- Use historical data from your company
- Be conservative with lift estimates
- Show your work (make assumptions explicit)
- Create multiple scenarios
- Validate assumptions with data where possible

## Attribution

Based on growth analytics methodologies from Reforge, Amplitude, and Intercom. Synthesized from 8+ years of B2B SaaS product work.
