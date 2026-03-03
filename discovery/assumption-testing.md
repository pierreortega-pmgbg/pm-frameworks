# Assumption Testing Framework

## Overview

A systematic approach to identifying and validating critical assumptions before building products or features. Helps PMs reduce risk by testing the riskiest assumptions first with the least investment.

## When to Use

**Good fit:**
- Early-stage product ideas (high uncertainty)
- Major strategic initiatives
- New market entry
- Before significant resource investment

**Not ideal:**
- Features with low risk/uncertainty
- Improvements to existing features
- Time-sensitive bug fixes

## The Framework

### Step 1: List Assumptions

**Categories of assumptions:**

**Desirability (Do customers want this?)**
- Problem is painful enough to solve
- Our solution addresses the problem
- Customers prefer our approach
- They'll switch from current solution

**Feasibility (Can we build this?)**
- Technical implementation is possible
- We have required expertise
- Performance meets requirements
- Integration with systems works

**Viability (Should we build this?)**
- Customers will pay enough
- Unit economics work
- We can acquire customers affordably
- Market size is sufficient

### Step 2: Rank by Risk

**For each assumption, assess:**
- **Importance:** How critical is this to success? (1-5)
- **Certainty:** How confident are we? (1-5)
- **Risk Score:** Importance × (5 - Certainty)

**Prioritize high-risk assumptions:**
- High importance + Low certainty = Test first
- Low importance + High certainty = Test later or not at all

### Step 3: Design Tests

**Test types by risk level:**

**Highest Risk → Most Rigorous Test**
- Prototype + user testing
- Landing page + sign-ups
- Pre-sales / LOI (Letter of Intent)
- MVP with real transactions

**Medium Risk → Moderate Rigor**
- Customer interviews (5-10)
- Competitor analysis
- Expert consultation
- Survey (quantitative)

**Lower Risk → Light Touch**
- Secondary research
- Team discussion
- Quick prototype
- Analytics review

### Step 4: Run Tests

**For each test:**
1. Define success criteria upfront
   - What result would validate assumption?
   - What result would invalidate it?
   - What's the decision threshold?

2. Run the test
   - Execute with discipline
   - Avoid cherry-picking data
   - Document what you learn

3. Analyze results
   - Did we hit success criteria?
   - What did we learn?
   - What new assumptions emerged?

### Step 5: Decide

**Based on results:**
- **Validated:** Proceed with confidence
- **Invalidated:** Pivot or kill idea
- **Unclear:** Run more focused test

## Example

**Idea:** AI voice interface for task management

**Critical Assumptions:**

| Assumption | Importance | Certainty | Risk | Test |
|------------|-----------|----------|------|------|
| Users prefer voice over typing | 5 | 2 | 15 | Prototype + user testing |
| Voice accuracy >95% | 5 | 3 | 10 | Technical spike |
| Users comfortable using voice in office | 4 | 2 | 12 | Customer interviews |
| AI costs <$2/user/month | 5 | 2 | 15 | Cost analysis + prototype |
| Voice works reliably on web | 4 | 4 | 4 | Technical spike |

**Test Plan:**
1. **Week 1:** Technical spike on voice accuracy and web compatibility
2. **Week 2:** Build basic prototype
3. **Week 3:** User testing with 10 users in real office settings
4. **Week 4:** Analyze costs and decide

**Success Criteria:**
- Voice accuracy >95% in tests
- 7/10 users prefer voice over typing
- Users use it >3x/week in office
- AI costs <$2/user/month at scale

**Decision:** If all pass → Build MVP. If any fail → Pivot approach.

## Common Mistakes

**Don't:**
- Test lowest-risk assumptions first (waste of time)
- Skip defining success criteria upfront
- Continue building after assumptions invalidated
- Run tests that can't actually change your mind

**Do:**
- Test highest-risk assumptions first
- Use lean methods (interviews, prototypes, not full builds)
- Be honest about what you learn
- Pivot or kill ideas when assumptions fail

## Attribution

Based on Lean Startup (Eric Ries), Strategyzer Testing Business Ideas (Alexander Osterwalder), and product validation methodologies. Synthesized from B2B SaaS product work.
