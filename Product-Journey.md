# Product Journey

## Product Roadmap & Evolution

### Phase 1: Personal MVP (Sept - Mid-Oct 2025)

**Initial Build**

Development began in early Sept 2025 with a clear, focused objective: build a tool to answer one critical question—"Can I afford to move from Raleigh, NC to Washington, DC?"

**Technical Implementation:**
- **Backend Infrastructure**: AWS Lambda functions, API Gateway, CloudWatch for monitoring
- **Infrastructure as Code**: Terraform for resource management and repeatability
- **Data Storage**: Initially used static, hardcoded data
- **Development Workflow**: Postman for API testing and validation

**What Was Working:**

By mid-October, the application could successfully compare cost of living data between two cities: Raleigh, NC (my current location) and Washington, DC (my target destination). The data was hardcoded but functional which is a classic MVP approach to validate the concept before investing in data integration.

**User Flow at Pause:**
1. User triggers API request via Postman
2. Lambda function retrieves static cost of living data for both cities
3. API returns comparative data
4. User can see cost differences across categories (housing, transportation, groceries, taxes)

This was a working proof of concept that demonstrated technical feasibility. The infrastructure was sound. The approach was solid, but something more important was about to shift.

---

## The Strategic Pivot: 3-4 Week Hiatus (Mid-Oct- Mid-Nov 2025)

### The Decision to Pause

In mid-Oct 2025, I made a strategic decision that would fundamentally change how I approach this project: **I stopped coding and started learning how to be a Product Owner.**

This wasn't a sudden impulse. I'd been contemplating the CSPO certification for some time, but fear and self-doubt kept pushing it to "someday." Then I reached a moment of clarity: continuing to grow as a Cloud Engineer wasn't feeding my aspirations anymore. Honestly, I'm burnt out. I wanted to bridge the gap between technical execution and strategic product thinking. I researched what hiring managers look for in Technical Product Owners and Product Managers, mapped my existing skills, and identified the gap: **formal product ownership training and certification**.

So I paused development and enrolled in the Scrum Alliance CSPO course in Nov 25.

### The Fear of Losing Momentum

"Not gonna lie", I worried about this decision. The app was gaining traction in my mind. I was building momentum and then I voluntarily hit pause for nearly a month.

The fear was real: *What if I lose interest? What if I can't get back into the code? What if this becomes another unfinished side project?*

But the bigger fear was this: *What if I keep building without understanding whether anyone actually needs this?*

I was building for myself and just for myself. Its a valid starting point, but I needed to understand if this was a **passion project** destined to live on my GitHub as a portfolio piece, or a **viable product** that could genuinely help others.

### The Transformation

The CSPO course changed everything.

On Day 2 of training, the instructor (shout out to Bernie!) asked me to describe my project. "I'm building a serverless app for cloud professionals to compare cost of living between cities and determine salary requirements for relocation."

Bernie's response was pointed: "So, how could you use discovery and validation to see if that's a viable product to build, or if it's just a passion product?"

That moment crystallized what the hiatus had been building toward. I wasn't just learning Scrum ceremonies and backlog management. I was learning to **think like a consumer**:
- Stop thinking like a producer; think like a consumer
- Focus on outcomes, not just outputs
- Validate assumptions before building features
- Understand that technical debt is a product decision, not just an engineering problem

As I sat in that training, while my instructor explained Discovery vs. Delivery, I was simultaneously watching my LinkedIn feed fill with posts about Oct 2025's surge in tech layoffs. People I knew. People in my network. People who were now facing the exact problem I had chosen to solve for myself, except for them, it wasn't a choice. It was necessity.

**My want had become their need.**

### The Cost: Technical Debt Accumulates

While I was learning product thinking, my codebase was aging:

**Identified Technical Debt:**
- **Data Integrity Issues**: Improper data formats in DynamoDB tables after using AI assistance to batch seed data from Zyla Labs API
- **Frontend-Backend Disconnect**: Inconsistent DynamoDB table structures preventing successful connection between React and Lambdas 
- **Incomplete Features**: Functions that were started but not finished, leaving the codebase in a partially-implemented state
- **Documentation Gaps**: No user stories, no acceptance criteria, no clear definition of what "done" meant for any feature
- **Dependency Drift**: Packages and dependencies aging without updates over the 3-4 week hiatus

Perhaps most critically: **I had no systematic way to track or prioritize this debt.** I was treating it like something to "clean up later" rather than what it actually was: **work that needed to be in my Product Backlog, prioritized, and intentionally addressed**

In class, I learned that *"Technical debt is like a car payment or a mortgage. You've got to have a plan to pay it down."* I had taken out a loan, and now it was time to create the payment plan.

---

## Product Strategy (Post-CSPO)

### Addressing Technical Debt as Product Work

My strategy for addressing technical debt has fundamentally shifted. This is no longer "cleanup" or "refactoring" that happens when I feel like it. It's **product backlog work** that competes for priority alongside new features.

**The Process:**
1. **Write user stories for technical debt items** using proper acceptance criteria
2. **Add them to the Product Backlog** alongside feature requests
3. **Prioritize through backlog refinement** based on impact, urgency, and dependencies
4. **Pull highest priority items into Sprint Backlogs** during sprint planning
5. **Track and deliver incrementally**, balancing technical health with user value

**Current Priority Technical Debt Items:**
- Fix DynamoDB table structure inconsistencies (blocks frontend integration)
- Clean and validate seeded data from Zyla Labs API
- Establish connection between React frontend and Lambda backend
- Document current infrastructure and development environment setup
- Update dependencies and address security vulnerabilities

These aren't just tasks—they're **enabling work that unlocks user value**. A user can't compare cities if the frontend can't talk to the backend. That's not technical debt; that's a broken user journey.

### From Producer to Consumer Thinking

**Before CSPO:** I was building what I thought would be cool. "It would be so cool for users to see a map with cost comparisons?" Output-driven.

**After CSPO:** I'm building what users need to make confident decisions. "What information does a user need to say 'yes, I can afford this move'?" Outcome-driven.

The shift is subtle but profound:
- I'm not asking "What features should I build?"
- I'm asking "What outcomes do users need to achieve?"

**Instead of seeing this as an output for myself, I'm seeing this as an outcome for others**

### Balancing Two Hats: Engineer & Product Owner

I've learned that these roles aren't in conflict—they're complementary, and they operate at different moments in the workflow:

**Product Owner Hat (Discovery & Strategy):**
- prioritizing what to build next
- writing user stories and defining acceptance criteria
- deciding whether technical debt blocks user value
- reminding myself: "Others can really benefit from this—stay focused on outcomes"
- making trade-off decisions between technical perfection and getting value to users (lo-fi now, high-fi later)

**Cloud Engineer Hat (Delivery & Execution):**
- implementing features and fixing bugs
- ensuring work meets Definition of Done
- architecting infrastructure that's scalable and maintainable
- writing code that has intrinsic value and solves real problems
- validating that what I built actually works for users

The magic happens when these hats inform each other. My engineering background makes me a better product owner (I understand technical constraints and opportunities). My product thinking makes me a better engineer (I build with purpose, not just for technical elegance).

### Definition of Success: Next 3-6 Months

Success isn't about feature count or lines of code. Success is about **validated outcomes**.

**My Success Criteria:**
1. **Personal Validation**: I use the app myself to make my actual relocation decision to the DMV area
2. **User Validation**: At least 5 other people (not friends doing me a favor) use the app to inform their relocation decisions
3. **Outcome Evidence**: Someone tells me, "I got a job in [city] and used your app to negotiate my salary" or "I decided not to move to [city] because your app showed me I couldn't afford it"
4. **Technical Milestone**: The app is deployed to prod with a working frontend-backend connection and real, dynamic data (not hardcoded)

**What This Looks Like:**

In 3-6 months, I want to see evidence that this app helps people make **informed decisions** that lead to **gainful employment** or **avoided mistakes**. When someone messages me saying, "I used your app, realized I could afford to move to Atlanta if I got a $X salary, negotiated for that amount, and got the job, and have decided to make it my home"....that's success.

That's not an output metric (downloads, users, sessions). That's an outcome: **people's lives are tangibly better because this tool exists.**

### Discovery & Validation: The Path Forward

I was introduced to AI-assisted discovery prompts from David Bland for generating assumptions and designing experiments. While I haven't yet run through these exercises formally, they represent my next strategic step:

**Planned Validation Activities:**
- Use AI prompts to generate assumptions about my target users (cloud professionals facing relocation)
- Design low-cost experiments to validate whether this need is as widespread as LinkedIn posts suggest
- Conduct customer interviews with people in my network who've recently relocated for work
- Test whether my solution actually addresses their pain points or if I'm solving the wrong problem

This is the difference between a passion project and a viable product: **I'm willing to discover I'm wrong.** If validation shows that people don't actually need this tool, or that existing solutions are good enough, or that my approach is flawed, it's all valuable information. Better to learn that now through discovery than after months of building the wrong thing.

### The Balancing Act: Technical Debt vs. New Features

One of the most valuable lessons from CSPO training was this: **You don't eliminate technical debt; you manage it strategically.**

Every sprint, I'll balance:
- **Technical Debt**: Work that improves system health and unblocks future value
- **Feature Development**: Work that delivers new user value
- **Discovery**: Work that validates assumptions and reduces risk

Some sprints will be heavily weighted toward technical debt (especially early sprints addressing the hiatus damage). Other sprints will focus on delivering new capabilities. The key is intentionality; every item in the sprint backlog should be there because it's the highest-priority work at that moment, whether it's fixing DynamoDB tables or adding a new city comparison feature.

---

## Looking Back, Moving Forward

The 3-4 week hiatus wasn't a setback. It was an investment.

Yes, technical debt accumulated & I lost some development momentum, but I gained something far more valuable: **a framework for building the right thing, not just building things right.**

I'm no longer just a Cloud Engineer who can deploy serverless applications. I'm a Technical Product Owner who understands how to discover user needs, validate assumptions, prioritize work, and balance technical excellence with delivering outcomes.

The app I'm building now is fundamentally different from the app I paused in Oct, not in its technical architecture, but in its purpose and approach. It's no longer just for me. It's for the person who got laid off in October and doesn't know if they can afford to take that job in Seattle. It's for the person who's been stuck in their hometown their whole career and wonders if they could make it in New York City.

**This hiatus taught me that the best products aren't built from code alone. They're built from understanding, empathy, and strategy—executed with technical excellence.**

And that's exactly what I'm bringing to this project moving forward.