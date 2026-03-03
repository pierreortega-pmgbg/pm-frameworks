# Devil's Advocate: Stress-Testing Product Strategy

## Overview

A critical thinking technique where you deliberately challenge your own strategy to find holes, weaknesses, and faulty assumptions. The strategic equivalent of "red team" testing in security. The goal is to kill bad ideas before wasting months building them.

## When to Use

**Good fit:**
- Before committing to major strategic decisions
- Validating product strategy before roadmap planning
- After initial strategy draft (before presenting to leadership)
- When team consensus feels too easy (groupthink risk)

**Not ideal:**
- Minor feature decisions (overhead not worth it)
- After work has already started (too late)
- When team morale is fragile (handle with care)

## The Framework

### Step 1: State Your Strategy Clearly

Write out your strategy using Rumelt's Kernel:
- **Diagnosis:** The challenge/opportunity
- **Guiding Policy:** Your approach
- **Coherent Actions:** Key initiatives

### Step 2: Challenge Every Assumption

Go through each part and ask devil's advocate questions.

## Devil's Advocate Questions

### Diagnosis Challenges

**"Are we solving the right problem?"**
- What if the problem isn't as important as we think?
- What evidence do we have this is THE constraint?
- Could we be solving a symptom instead of root cause?

**"Is our timing right?"**
- What if the market isn't ready yet?
- What if we're too late and the window has closed?
- What needs to be true about market timing?

**"Do we really understand the customer?"**
- What if our research is biased or unrepresentative?
- What if we're listening to loudest customers, not majority?
- What if stated preferences don't match actual behavior?

### Guiding Policy Challenges

**"Why will customers choose us?"**
- What if customers don't care about our differentiation?
- What if our "unique value prop" isn't unique?
- What's our honest answer to "why not just use [competitor]?"

**"Why can't competitors copy this?"**
- What prevents larger, better-funded competitors from copying in 6 months?
- What if our "moat" is just a speed bump?
- Which parts are truly defensible vs. just execution?

**"What are we giving up?"**
- What customer segments are we NOT serving?
- What features/opportunities are we saying NO to?
- What if the thing we're deprioritizing is actually more valuable?

**"Do we have the right to win?"**
- What gives us an unfair advantage?
- What if we're not uniquely positioned to execute?
- Why us, why now?

### Coherent Actions Challenges

**"Can we actually execute this?"**
- What if we don't have the technical capability?
- What if we're underestimating how long this takes?
- What resources/skills are we assuming we have?

**"Are these actions truly coherent?"**
- Do these initiatives reinforce each other?
- What if we're spreading ourselves too thin?
- Could we cut half and still execute the strategy?

**"What could kill this?"**
- What's the single point of failure?
- What external event would make this obsolete?
- What if our key assumption is wrong?

## Pre-Mortem Technique

**Setup:** Imagine it's 12 months from now. Your strategy failed completely. Why?

**Instructions:** Write the postmortem explaining what went wrong.

**Value:** Forces you to confront likely failure modes BEFORE you start building.

**Example:**
"It's Q4 2026. Our AI strategy failed because users didn't adopt voice interface. People are self-conscious talking to computers in offices. Use cases were too narrow. We also underestimated competitors - Notion shipped similar features 3 months later with better integrations. AI costs were 4x projections, forcing us to charge $20/month vs $12, killing conversion. Real mistake: we built what was cool, not what users needed."

## Validation Framework

For every major assumption, ask: **"What needs to be true for this to work?"**

Then validate each one.

**Example:**

**Strategic Bet:** "Build AI voice interface"

**What needs to be true:**
1. Voice accuracy >95% in noisy environments → Test with 50 users in real settings
2. Users prefer voice over typing → Time study + user testing
3. AI costs <$2/user/month → Build prototype, measure costs
4. Voice works on web platform → Technical spike
5. Users use it regularly (not just once) → Measure retention in beta

## Common Mistakes

**Don't:**
- Assume "we'll execute better than competitors"
- Say "this is obviously a good idea"
- Rely on "customers will love this" without evidence
- Think "we'll be first to market" guarantees success

**Do:**
- Be honest about weaknesses and threats
- Validate assumptions with data
- Consider realistic failure scenarios
- Update strategy based on findings

## Attribution

Based on critical thinking methodologies from red team exercises, pre-mortem analysis (Gary Klein), and strategic planning practices. Synthesized from B2B SaaS product work.
