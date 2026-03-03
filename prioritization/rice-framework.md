# RICE Framework

## Overview

RICE is a prioritization framework that scores features based on four factors: **Reach**, **Impact**, **Confidence**, and **Effort**. It was developed by Intercom to move prioritization discussions from subjective debates to data-driven decisions.

**RICE Score = (Reach × Impact × Confidence) ÷ Effort**

## When to Use

**Good fit:**
- Prioritizing features in a product backlog
- Comparing diverse initiatives with different value propositions
- Getting stakeholder alignment on priorities
- Quarterly planning and roadmap decisions

**Not ideal:**
- Very early-stage product (insufficient data for scoring)
- Single-metric optimization (use that metric directly)
- Short-term bug fixes (use severity-based prioritization)

## The Framework

### 1. Reach

**Question:** How many users will this impact within a time period (e.g., per quarter)?

**Examples:**
- All new signups: 5,000/quarter
- Active users who see feature: 3,500/quarter
- Enterprise customers only: 500/quarter

**Scale:** Absolute number of users

### 2. Impact

**Question:** How much will this impact each user?

**Scale:** 
- **3** = Massive impact
- **2** = High impact
- **1** = Medium impact
- **0.5** = Low impact
- **0.25** = Minimal impact

**Examples:**
- Massive (3): Solves critical problem, blocks core workflow
- High (2): Significant improvement, high-value use case
- Medium (1): Noticeable improvement, moderate value
- Low (0.5): Small improvement, nice-to-have
- Minimal (0.25): Tiny improvement, edge case

### 3. Confidence

**Question:** How confident are you in your Reach and Impact estimates?

**Scale:**
- **100%** = High confidence (strong data)
- **80%** = Medium confidence (some data)
- **50%** = Low confidence (hypothesis)

**Examples:**
- High (100%): User research + analytics + competitive data
- Medium (80%): User research OR analytics (not both)
- Low (50%): Gut feeling, assumption, no validation

### 4. Effort

**Question:** How much time will the entire team invest? (Product, design, engineering, QA)

**Scale:** Person-months

**Examples:**
- 0.5 = 2 weeks for one person
- 1 = 1 month for one person or 2 weeks for two people
- 3 = 3 months for one person or 1 month for three people

**Pro tip:** Include all functions (PM, design, eng, QA), not just engineering time.

## Common Mistakes

1. **Effort Inflation** - Teams overestimate effort to game the system. Mitigate by having engineering leads estimate.
2. **Confidence Neglect** - Setting everything to 100% confidence defeats the purpose. Be honest about uncertainty.
3. **Inconsistent Scales** - Reach should be consistent across features (e.g., all per quarter). Don't mix timeframes.
4. **Ignoring Context** - RICE scores are inputs to decisions, not the final decision. Consider strategy, dependencies, and risks.

## Attribution

Created by Intercom. Popularized by [Sean McBride's article](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/).
