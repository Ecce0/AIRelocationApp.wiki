# Product Management Artifacts

## Product Backlog Philosophy

### What Gets In, What Stays Out

The Product Backlog is filtered through one simple question: **Does this deliver value, and is it a necessity or a want?**

Necessities get prioritized. Wants get queued. If something doesn't deliver value to users or enable future value, it doesn't belong in the backlog. This filter keeps the backlog lean and focused on outcomes, not feature bloat.

### Backlog Organization

The backlog is structured in three layers, prioritized in this order:

**1. Technical Debt (Foundation Layer)**
Address errors, bugs, and infrastructure issues that prevent the product from being valuable. You can't deliver user value if the product is broken. This comes first.

**2. User Stories (Value Layer)**
Features and improvements that directly serve user needs. These are queued and prioritized based on value delivered.

**3. Epics (Vision Layer)**
Larger initiatives that represent the bigger picture and future direction. These get broken down into user stories as they approach the top of the backlog.

This structure reflects a key product principle: **First, get out of the hole. Then, build the ladder.**

### Prioritization: Value Over Effort

When deciding what's next, the calculation is simple: **Value delivered divided by effort required.**

High value, low effort moves to the top. High value, high effort gets scheduled strategically. Low value work gets deprioritized or cut, regardless of effort.

This ensures every sprint delivers maximum impact with available capacity.

### User Story Format

User stories follow the Gherkin approach for clarity and testability:

**Given** [context or precondition]  
**When** [action or event]  
**Then** [expected outcome]

This format forces specificity. It makes acceptance criteria clear. It helps both the Product Owner (me) and the Engineer (also me) stay aligned on what success looks like.

**Example:**
```
Given a cloud professional currently earning $85K in Raleigh, NC
When they select Washington, DC as a target city
Then the app displays the equivalent salary needed to maintain their current lifestyle ($110K)
```

### Definition of Done

Work is done when it meets the standard of **intrinsic value**.

This means:
- The feature works as intended
- It solves the user problem it was designed to solve
- It's tested and validated in the dev environment
- It's documented (code comments, wiki updates if applicable)
- It could be shipped to users without embarrassment

Done doesn't mean perfect. It means valuable and functional.

---

## Sprint Documentation

### Sprint Structure

**Sprint Length:** 2 weeks

As a one-woman team, 2-week sprints provide enough time to make meaningful progress while maintaining regular inspect-and-adapt cycles. Shorter sprints would create too much overhead. Longer sprints would reduce agility.

### Sprint Goals

Each sprint has a focused goal that drives commitment and prioritization.

**Current Sprint Goal Example:**
"Address critical technical debt to restore product stability and enable frontend-backend integration."

This goal makes it clear: this sprint isn't about new features. It's about fixing what's broken so future sprints can deliver user value. Every task pulled into the sprint backlog must support this goal.

### Progress Tracking

**Tool:** GitHub Projects (moving forward)

Previously, tracking was manual and inconsistent. Going forward, GitHub Projects will provide visibility into:
- What's in progress
- What's blocked
- What's done

This serves two purposes: accountability to myself as Product Owner, and transparency for stakeholders (including hiring managers) who view the project.

### Sprint Retrospectives

**Current State:** Not conducting solo retrospectives

**Context:** As a solo developer, formal retrospectives feel performative and unnecessary. However, retrospective thinking happens informally after each sprint (What went well? What slowed me down? What should I change?).

**Work Experience:** I participate in team retrospectives in my current role, which informs how I think about continuous improvement even when working alone.

### Demonstrating Done

Work is demonstrated by **deploying to the dev environment and validating it meets expectations.**

This means:
- Code is deployed via CI/CD pipeline
- Functionality is manually tested
- Results match acceptance criteria

If it works in dev and meets the Definition of Done, it's shippable. That's the standard.

---

## Stakeholder Management

### Who Are the Stakeholders?

This project serves multiple stakeholder groups with different needs:

**Primary Stakeholders:**
- **Myself:** The original user and Product Owner
- **Laid-off professionals:** Users who need answers to broaden career horizons

**Secondary Stakeholders:**
- **Hiring managers:** Evaluating my product thinking and technical skills
- **Technical recruiters:** Assessing my capabilities for PO/PM roles
- **Professional network:** Potential users, collaborators, or advocates

Each group has different success criteria. The app must deliver value to users while demonstrating competency to hiring managers.

### Gathering Feedback (Future State)

**Current State:** No formal feedback mechanism in place

**Planned Approach:** Release a beta version to a test group and publish feedback transparently

This serves two goals:
1. **Validation:** Confirm the app solves real problems for real users
2. **Trust-building:** Show hiring managers that I validate assumptions, not just build features

Transparent feedback demonstrates product thinking in action. It shows I'm willing to be wrong and iterate based on evidence.

### Communicating Progress

**Current Gap:** I don't currently communicate progress or decisions in a structured way

**Future Improvement:** This is an area I'm actively working on

Effective stakeholder communication will include:
- Regular updates reflecting current state and roadmap
- Wiki documentation of product decisions and rationale
- Demo videos showing working features
- GitHub Project board visibility

This is a learned skill, and I'm building it intentionally.

### Documentation for Hiring Managers

The presence of hiring managers as stakeholders directly influences **what** and **how** I document.

**What I Document:**
- Product thinking (vision, personas, problem statements)
- Technical execution (architecture, code quality, infrastructure)
- Strategic decisions (prioritization, trade-offs, technical debt management)

**How I Document:**
- Professionally and clearly
- With transparency about gaps and growth areas
- Demonstrating both PO and engineering capabilities

**Code Refactoring Commitment:** I intend to refactor code to be readable and well-documented, ensuring hiring managers can evaluate both my product thinking and technical craftsmanship.

This dual documentation approach showcases the unique value I bring: **I can think like a Product Owner and execute like a Cloud Engineer.**

---

## Key Takeaway

These artifacts aren't just about building an app. They're about demonstrating **how I work**:
- Strategic prioritization (value over effort)
- Outcome focus (intrinsic value as the bar)
- Transparency (acknowledging gaps, committing to improvement)
- Dual competency (product thinking + technical execution)

This is product ownership in practice, documented for accountability and learning.