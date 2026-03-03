# User Story Framework

## Overview

A comprehensive guide to writing effective Agile user stories using best practices from Paweł Huryn's methodology. Covers the 3 C's, INVEST criteria, and 9 tactics for splitting stories.

## When to Use

**Good fit:**
- Agile/Scrum product backlog management
- Sprint planning and backlog refinement
- Features that need team collaboration
- Work that delivers user value

**Not ideal:**
- Technical tasks (use Task type instead)
- Bugs (use Bug type instead)
- Research spikes (use Spike type instead)

## The Framework

### User Story Format

**Standard Format:**
```
As a [user type]
I want [action to perform]
So that [the desired outcome]
```

**Job Story Format** (context-focused):
```
When [the context] as a [user type]
I want [action to perform]
So that [the desired outcome]
```

### The 3 C's

**Card**: The basic WHO/WHAT/WHY statement

**Conversation**: Discussion with team about reasoning, benefits, and strategic alignment

**Confirmation**: Acceptance criteria as a concise checklist (not detailed test cases)

### INVEST Criteria

Evaluate stories against these qualities:

- **Independent**: Self-contained, not dependent on other stories
- **Negotiable**: Details can be discussed with team/stakeholders
- **Valuable**: Delivers value to the user
- **Estimable**: Effort can be estimated
- **Small**: Completable within a single iteration (2-4 weeks)
- **Testable**: Clear criteria for successful implementation

## User Story Structure

```
Title: [Clear, concise title]

User Story:
As a [user type]
I want [action to perform]
So that [the desired outcome]

Context:
[Background information, links to designs, relevant context]

Details:
- [Key interactions if design isn't self-explanatory]
- [Business rules summarized clearly]

Acceptance Criteria:
[ ] Criterion 1
[ ] Criterion 2
[ ] Criterion 3

Strategic Connection:
- Product Outcome: [How this contributes to product goals]
- Strategy Alignment: [How this aligns with product strategy]
```

## 9 Tactics to Split User Stories

When a story is too large, split using these proven tactics:

### 1. Happy Path vs. Alternative Paths
Deliver core functionality first without exceptions.  
**Example:** Basic purchase flow before handling out-of-stock scenarios.

### 2. Workflow Step
Break by stages in a workflow.  
**Example:** Application submission before approval stages.

### 3. Business Rule
Separate specific business rules.  
**Example:** Check product availability as separate from cart functionality.

### 4. Interface Elements
Split by UI components.  
**Example:** "Recently viewed" section separate from "Specifications" section.

### 5. Data Types
Start with one data type.  
**Example:** Text posts before images/videos on social platform.

### 6. Platform or Device
Focus on one platform first.  
**Example:** Web before mobile, or iOS before Android.

### 7. Non-Functional Requirements
Address performance/security incrementally.  
**Example:** Optimize load time for product search separately.

### 8. Enabling Features
Build necessary infrastructure first.  
**Example:** Basic API before dependent features (avoid months in "groundwork mode").

### 9. User Type (Persona)
Focus on specific user segment. This is implemented by default in user story format.

## Common Mistakes to Avoid

1. **Everything must be a User Story** → Mix formats (Stories, Tasks, Bugs, Spikes)
2. **Fully specified before Refinement** → Bring incomplete stories to discussions
3. **Fully specified before implementation** → Details emerge during development
4. **Acceptance Criteria set in stone** → They're guides, not contracts
5. **Unlimited changes anytime** → Handle significant changes as separate stories
6. **More backlog = better** → Remove items that can't be completed within 3 months
7. **Acceptance Criteria as Test Cases** → Outline boundaries, not specific steps
8. **Not connected to outcomes** → Always tie to product goals

## Example User Story

**Title:** Bulk Edit Task Properties

**User Story:**  
As a project manager  
I want to edit multiple tasks at once  
So that I can quickly update priorities and deadlines without clicking into each task individually

**Context:**  
Power users managing 50+ tasks have requested this. Currently takes 10+ minutes to update task properties across a project phase. Linear and Height both have this feature.

**Details:**
- Multi-select tasks with checkboxes
- Bulk actions: Update status, priority, assignee, due date
- Confirmation dialog before applying changes
- Undo action available for 30 seconds

**Acceptance Criteria:**
- [ ] Can select multiple tasks using checkboxes
- [ ] Can update status, priority, assignee, and due date for selected tasks
- [ ] Confirmation dialog shows before applying changes
- [ ] Changes apply to all selected tasks simultaneously
- [ ] Undo button appears for 30 seconds after bulk edit

**Strategic Connection:**
- Product Outcome: Increase power user retention by reducing time spent on administrative tasks
- Strategy Alignment: Supports "productivity for teams" positioning

## Key Principles

- **Product Discovery First:** Stories result from validated product ideas
- **Collaborative:** Entire team participates in creating and refining stories
- **Time Budget:** 4-8 hours/week max on backlog management
- **Timing:** Specify details 4-6 weeks in advance max
- **Value:** Stories should go through all software layers (UI, logic, data, infrastructure)

## Attribution

Based on "How to Write User Stories: The Ultimate Guide" by Paweł Huryn. Incorporates Agile/Scrum best practices and 20+ years of industry experience.
