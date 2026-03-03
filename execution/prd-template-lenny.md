# PRD Template (Lenny Rachitsky)

## Overview

A problem-focused PRD template created by Lenny Rachitsky that emphasizes understanding the problem before jumping to solutions. Designed for clarity and stakeholder alignment.

## When to Use

**Good fit:**
- New features or products
- Complex initiatives requiring alignment
- Cross-functional projects
- Features with unclear requirements

**Not ideal:**
- Small bug fixes
- Well-defined maintenance work
- Urgent hotfixes

## The Template

### [Project Title]

**Description: What is it?**  
[One paragraph describing the feature/product in plain language]

**Problem: What problem is this solving?**  
[The user problem or business problem. Be specific about who experiences it and when.]

**Why: How do we know this is a real problem and worth solving?**  
[Evidence: user research, analytics, support tickets, market data. Make the case that this matters.]

**Success: How do we know if we've solved this problem?**  
[Measurable success criteria. What metrics will move? What does success look like?]

**Audience: Who are we building for?**  
[Specific user personas or segments. Not "all users" - be focused.]

**What: Roughly, what does this look like in the product?**  
[High-level solution approach. Include mockups or wireframes if available. Focus on user experience.]

**How: What is the experiment plan?**  
[How will we validate this works? A/B test? Beta? Gradual rollout? How will we measure success?]

**When: When does it ship and what are the milestones?**  
[Timeline with key milestones. Be realistic about dependencies.]

---

## Example (TaskFlow)

### Guided Onboarding for New Users

**Description: What is it?**  
An interactive onboarding flow that walks new users through creating their first task list with pre-populated examples based on their role.

**Problem: What problem is this solving?**  
New users drop off during onboarding because they don't know what to put in tasks. 55% of signups create an account but never complete their first task. They see a blank canvas and don't know where to start.

**Why: How do we know this is a real problem and worth solving?**  
- User interviews (n=20): 16/20 mentioned "not knowing what to put" as the main barrier
- Support tickets: 45% of onboarding-related questions are "how do I get started?"
- Analytics: 80% of users who complete first task go on to become active users
- Competitor analysis: Linear, Height, and Notion all have guided onboarding with 60%+ activation rates vs our 45%

**Success: How do we know if we've solved this problem?**  
- Primary: Increase activation rate from 45% to 58% (users who complete first task)
- Secondary: Reduce time-to-first-task from 12 minutes to <5 minutes
- Tertiary: Reduce onboarding-related support tickets by 30%

**Audience: Who are we building for?**  
New signups, specifically:
- Individual users (not team invites)
- First-time productivity tool users (not power users from Notion/Linear)
- Primary personas: Solo founders, freelancers, small team leads

**What: Roughly, what does this look like in the product?**  
1. After signup, user selects their role (founder, freelancer, team lead, student)
2. System creates a sample project with 5 pre-populated tasks relevant to their role
3. Inline tooltips explain task fields (due date, priority, etc.)
4. Completion checklist shows progress (5 micro-tasks to activation)
5. After first task completed, celebratory moment + offer to invite teammates

[Mockups: Figma link here]

**How: What is the experiment plan?**  
- Ship to 100% of new signups (no existing users affected)
- Monitor activation rate daily for 2 weeks
- Run qualitative interviews with 10 users who went through flow
- Track drop-off points in funnel
- Compare activation by role (does pre-population relevance matter?)

**When: When does it ship and what are the milestones?**  
- Week 1: Design finalization + eng scoping
- Week 2-3: Implementation
- Week 4: QA + ship to production
- Week 5-6: Monitor + iterate
- Target ship date: March 15, 2026

---

## Tips for Using This Template

**Problem section is the most important:**
- Spend 80% of your time here
- Make the case with data
- Get stakeholder buy-in on the problem first

**Success metrics must be specific:**
- Not "improve activation"
- Yes "increase activation from 45% to 58%"

**What section should be high-level:**
- Not detailed specs
- Focus on user experience
- Link to designs/wireframes

**Keep it concise:**
- Aim for 1-2 pages max
- Details go in appendix or separate docs
- PRD should be readable in 10 minutes

## Attribution

Created by Lenny Rachitsky. Template available at https://www.lennyrachitsky.com/. Based on his work at Airbnb and with hundreds of product teams.
