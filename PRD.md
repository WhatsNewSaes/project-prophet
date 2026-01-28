# Project Prophet - Product Requirements Document

## Document Info
- **Product Name:** Project Prophet
- **Domain:** projectprophet.io
- **Version:** 1.0
- **Last Updated:** January 2026

---

## Executive Summary

Project Prophet is a lightweight SaaS application for digital service agencies that combines resource planning with financial forecasting. Unlike existing tools that treat these as separate concerns, Project Prophet surfaces the financial impact of staffing decisions in real-time, enabling agency leaders to make informed decisions about projects, pipeline, and people.

### The Problem
Agency leaders constantly juggle two disconnected views: who's working on what (resource planning) and whether projects are profitable (financial tracking). This disconnect leads to:
- Staffing decisions made without understanding margin impact
- Spreadsheet gymnastics to reconcile hours with dollars
- Delayed discovery of unprofitable projects
- Inability to quickly model new opportunities
- Wasted time answering basic questions about availability and project status

### The Solution
A single tool that shows the intersection of people, projects, and profit. Dead simple to set up, flexible enough for uncertain pipeline, and focused on the weekly/monthly view that actually matters for agency planning.

---

## Product Positioning

### What Project Prophet IS
- A flexible forecasting tool for project profitability and team cost
- A visual resource planning tool with financial intelligence baked in
- A "what-if" scenario planner for evaluating opportunities
- A high-level view of weeks and months (not days and tasks)
- Purpose-built for agencies where margin and hourly cost matter

### What Project Prophet IS NOT
- A bookkeeping/accounting application (not for reconciliation)
- A task management tool (not competing with Asana/Jira/Trello)
- Only a resource planner (we add financial context)
- Only a financial tool (we add resource visibility)
- An enterprise solution with complex workflows

### Target Market
- Digital service agencies (design, development, marketing)
- Small consultancies and professional services firms
- Freelancer collectives and boutique studios
- Company size: 5-75 employees
- Geography: Initially English-speaking markets (US, UK, Canada, Australia)

### Competitive Landscape

| Tool | Resource Planning | Financial Forecasting | Simplicity |
|------|------------------|----------------------|------------|
| Harvest Forecast | ✓ Good | ✗ None | ✓ Good |
| Float | ✓ Good | ✗ Limited | ○ Medium |
| Resource Guru | ✓ Good | ✗ None | ○ Medium |
| Productive.io | ✓ Good | ✓ Good | ✗ Complex |
| Runn | ✓ Good | ○ Some | ○ Medium |
| Excel/Sheets | ✗ Poor UX | ✓ Flexible | ✗ Manual |
| **Project Prophet** | ✓ Good | ✓ Good | ✓ Simple |

### Unique Value Proposition
> "See the money behind every staffing decision. Plan projects, allocate resources, and understand profit impact—all in one simple view."

---

## User Personas Summary

1. **Resource Manager Rachel** (Primary) - Allocates team members to projects, needs visibility into availability and project health
2. **Finance Professional Fiona** (Secondary) - Monitors project profitability, needs real-time margin tracking
3. **Agency Owner Alex** (Tertiary) - Makes strategic decisions, needs high-level dashboard and opportunity modeling

*See PERSONAS.md for detailed persona documentation.*

---

## Core Questions Project Prophet Answers

These are the questions users ask daily that the product must answer instantly:

1. "When is Project X ending?"
2. "How many hours is Team Member X working right now? When are they available again?"
3. "If we get a $100/hr project for 6 months requiring 2 full-time people, what's the revenue and profit margin?"
4. "What current projects are using less time than anticipated? Are we leaving billable hours on the table?"
5. "What can we fill Team Member X's plate with while we wait on billable work?"
6. "Can we take on this new project without overloading the team?"
7. "What's the profit margin on Project Y given who's assigned?"
8. "Who's on the bench next month?"

---

## Feature Requirements

### F1: Team Member Management

#### F1.1 Team Member Profiles
**Priority:** P0 (Must Have)

Create and manage team member records with minimal required fields.

**Required Fields:**
- Name
- Role/Title (dropdown or free text)
- Cost Rate ($/hr) - what we pay them
- Bill Rate ($/hr) - what we charge for them
- Weekly Capacity (default: 40 hrs)

**Optional Fields:**
- Skills/Tags
- Start Date
- Department
- Avatar/Photo
- Notes

**Calculated Fields:**
- Margin per hour (Bill Rate - Cost Rate)
- Margin percentage
- Current utilization
- Availability status

**User Stories:**
- As Rachel, I can add a new team member in under 30 seconds
- As Fiona, I can see the margin impact of each team member at a glance
- As Rachel, I can create placeholder team members for roles we haven't filled yet

#### F1.2 Availability & Utilization View
**Priority:** P0 (Must Have)

Visual timeline showing each team member's allocation across projects.

**Requirements:**
- Weekly view (default) and monthly view
- Color-coded by project
- Show utilization percentage per period
- Visual indicator for overbooked (>100%)
- Visual indicator for underutilized (<70%)
- Ability to see "bench" time (unallocated hours)
- Filter by team, role, skill, department

**User Stories:**
- As Rachel, I can see who's overbooked this month at a glance
- As Alex, I can identify bench time and plan internal projects
- As Rachel, I can filter to see only developers' availability

#### F1.3 Team Financial Summary
**Priority:** P1 (Should Have)

Aggregate view of team costs and capacity.

**Requirements:**
- Total monthly team cost (fully loaded)
- Total monthly billing capacity
- Blended cost rate and bill rate
- Team utilization percentage
- Projected vs. actual hours

---

### F2: Project Management

#### F2.1 Project Profiles
**Priority:** P0 (Must Have)

Create and manage project records with flexible detail levels.

**Required Fields:**
- Project Name
- Client (can be placeholder like "Potential Client")
- Project Type (Fixed Bid / Retainer / Time & Materials)
- Status (Pipeline / Active / Complete / On Hold)
- Start Date
- End Date

**Conditional Fields by Project Type:**

*Fixed Bid:*
- Total Budget
- Estimated Hours

*Retainer:*
- Monthly Budget
- Monthly Hours

*Time & Materials:*
- Estimated Hours (optional)
- Rate (or use team member rates)

**Optional Fields:**
- SOW/Contract Value
- Probability (for pipeline projects)
- Tags
- Notes
- External Links

**Calculated Fields:**
- Total Revenue (actual + projected)
- Total Cost (based on assigned team members)
- Profit Margin ($ and %)
- Hours Used / Hours Remaining
- Project Health Score

**User Stories:**
- As Rachel, I can create a potential project in 60 seconds to model it
- As Fiona, I can see project margin without opening a spreadsheet
- As Alex, I can track pipeline probability for forecasting

#### F2.2 Project Health Dashboard
**Priority:** P0 (Must Have)

At-a-glance view of project status and financial health.

**Health Indicators:**
- Timeline status (On Track / At Risk / Behind / Ahead)
- Budget status (On Track / Over Budget / Under Budget)
- Margin status (Healthy >20% / Warning 10-20% / Critical <10%)
- Hours status (On Pace / Burning Fast / Running Slow)

**Visual Elements:**
- Progress bar (timeline)
- Budget burn gauge
- Margin indicator
- Days/weeks remaining

**User Stories:**
- As Rachel, I can instantly see which projects need attention
- As Fiona, I can identify margin problems before they escalate
- As Alex, I get a snapshot of business health in 10 seconds

#### F2.3 Project Timeline View
**Priority:** P0 (Must Have)

Gantt-style visualization of all projects across time.

**Requirements:**
- Horizontal timeline (weeks/months)
- Projects as bars with start/end dates
- Color coding by status or health
- Milestone markers (optional)
- Filter by status, client, type
- See team assignments within project bar
- Drag to adjust dates
- Quick-add projects directly on timeline

**User Stories:**
- As Rachel, I can see when multiple projects end at once
- As Alex, I can visualize our pipeline alongside active work
- As Rachel, I can quickly extend a project by dragging

---

### F3: Resource Allocation

#### F3.1 Assignment Management
**Priority:** P0 (Must Have)

Assign team members to projects with flexible allocation.

**Assignment Properties:**
- Team Member
- Project
- Start Date / End Date
- Hours per Week (or percentage)
- Role on Project (optional)

**Requirements:**
- Drag-and-drop assignment on timeline
- Visual conflict detection (overallocation)
- Bulk assignment (multiple people to one project)
- Assignment templates for common project types
- Easy date adjustment

**Financial Impact (Real-time):**
- Show cost impact when assigning
- Show margin impact when assigning
- Warning if assignment pushes project negative

**User Stories:**
- As Rachel, I can drag Sarah onto Project X and immediately see the cost impact
- As Rachel, I get a warning if I'm about to overbook someone
- As Fiona, I can see how different staffing options affect margin

#### F3.2 What-If Scenario Planning
**Priority:** P1 (Should Have)

Model potential opportunities without affecting live data.

**Requirements:**
- Create "scenarios" that don't impact active view
- Duplicate existing projects/assignments as starting point
- Compare scenarios side-by-side
- See financial impact of each scenario
- Convert scenario to active project when won

**User Stories:**
- As Alex, I can model "What if we win the Nike project?"
- As Rachel, I can compare two different staffing approaches
- As Fiona, I can see Q2 revenue with and without pipeline projects

#### F3.3 Availability Finder
**Priority:** P1 (Should Have)

Quickly find available team members for a given timeframe.

**Requirements:**
- Input: Date range, hours needed, skills (optional)
- Output: List of available team members with capacity
- Show cost/bill rate for comparison
- One-click to assign

**User Stories:**
- As Rachel, I need a senior developer with 20 hrs/week availability in March
- As Rachel, I can quickly see who has bench time to fill

---

### F4: Financial Forecasting

#### F4.1 Project Financials
**Priority:** P0 (Must Have)

Real-time financial tracking per project.

**Metrics:**
- Revenue (Contracted/Projected/Actual)
- Cost (Projected/Actual based on team assignments)
- Gross Margin ($)
- Gross Margin (%)
- Budget Remaining
- Projected Final Margin

**Breakdowns:**
- By team member (who's costing what)
- By time period (monthly burn)
- By phase (if applicable)

**User Stories:**
- As Fiona, I can see true project margin at any time
- As Rachel, I can see which team members are affecting margin
- As Alex, I know if we should continue or cut losses

#### F4.2 Revenue Forecast
**Priority:** P1 (Should Have)

Forward-looking revenue projection.

**Requirements:**
- Monthly/Quarterly revenue forecast
- Based on active projects + weighted pipeline
- Factor in project probability
- Confidence ranges (best/expected/worst)
- Compare to targets/goals

**User Stories:**
- As Fiona, I can forecast next quarter's revenue
- As Alex, I can see if we'll hit our annual target
- As Fiona, I can plan cash flow based on projected revenue

#### F4.3 Profitability Dashboard
**Priority:** P1 (Should Have)

Agency-wide financial health view.

**Metrics:**
- Total Revenue (MTD/QTD/YTD)
- Total Cost
- Gross Profit
- Gross Margin %
- Utilization Rate
- Average Bill Rate
- Revenue per Employee

**Visualizations:**
- Margin trend over time
- Revenue by client
- Revenue by project type
- Profitability by team member

---

### F5: Reporting & Insights

#### F5.1 Standard Reports
**Priority:** P2 (Nice to Have)

Pre-built reports for common needs.

**Reports:**
- Team Utilization Report
- Project Profitability Report
- Pipeline Forecast Report
- Bench Time Report
- Client Revenue Report

#### F5.2 Export Capabilities
**Priority:** P1 (Should Have)

Get data out of the system.

**Requirements:**
- Export to CSV
- Export to PDF (formatted reports)
- Scheduled email reports (weekly/monthly)

---

### F6: Client Management

#### F6.1 Client Profiles
**Priority:** P1 (Should Have)

Basic client record keeping.

**Fields:**
- Client Name
- Contact Info (optional)
- Default Bill Rate (optional)
- Notes
- Tags

**Calculated:**
- Total Revenue (all time)
- Active Projects
- Lifetime Margin

---

### F7: System & Settings

#### F7.1 User Roles & Permissions
**Priority:** P1 (Should Have)

Control access to sensitive data.

**Roles:**
- Admin (full access)
- Manager (all features, no billing/settings)
- Viewer (read-only)
- Financial (financials only, limited resource view)

**Sensitive Data:**
- Team member cost rates (hide from non-admin)
- Project margins (configurable visibility)

#### F7.2 Integrations
**Priority:** P2 (Nice to Have - Future)

Connect with existing tools.

**Potential Integrations:**
- Harvest (time tracking)
- QuickBooks/Xero (actuals)
- Slack (notifications)
- Google Calendar
- Zapier (custom workflows)

---

## Non-Functional Requirements

### Performance
- Page load time < 2 seconds
- Timeline renders smoothly with 50+ projects
- Support 100+ team members without degradation

### Scalability
- Multi-tenant SaaS architecture
- Support agencies from 5 to 100+ employees

### Security
- SOC 2 Type II compliance (roadmap)
- Data encryption at rest and in transit
- SSO support (Google, Microsoft)
- Role-based access control

### Usability
- Mobile-responsive (view-focused, not full editing)
- Keyboard shortcuts for power users
- Onboarding flow < 10 minutes to first value
- Contextual help and tooltips

---

## Design Principles

1. **Speed Over Precision**
   - Allow incomplete data entry
   - Enable placeholder clients, projects, team members
   - Don't require every field to get value

2. **Visual First**
   - Timeline/calendar view is primary interface
   - Color-coded health indicators
   - Drag-and-drop interactions

3. **Financial Context Always Visible**
   - Every staffing action shows $ impact
   - Never separate people from profit

4. **Weeks and Months, Not Days**
   - Optimized for planning horizon
   - Not for daily task management

5. **Agency-Native Language**
   - Use terms agencies use (SOW, retainer, T&M, bench, utilization)
   - Understand project types that matter

---

## Success Metrics

### Activation
- Time to first project created: < 5 minutes
- Time to first team member assigned: < 10 minutes
- Completion of core setup: < 30 minutes

### Engagement
- Weekly active users: 80%+ of seats
- Average session length: 5-15 minutes
- Features used per session: 3+

### Value Delivery
- Time saved on resource planning: 50%+ reduction
- Spreadsheet elimination: 80%+ of users retire side spreadsheets
- Question response time: < 30 seconds for availability queries

### Business
- Trial to paid conversion: 25%+
- Monthly churn: < 5%
- NPS: 40+

---

## Monetization Strategy

### Pricing Model
Seat-based pricing with usage tiers.

**Proposed Tiers:**

| Plan | Price | Seats | Features |
|------|-------|-------|----------|
| Starter | $49/mo | Up to 5 | Core features, 1 admin |
| Growth | $99/mo | Up to 15 | All features, 3 admins |
| Scale | $199/mo | Up to 35 | All features, unlimited admins, priority support |
| Enterprise | Custom | 35+ | Custom integrations, dedicated support |

### Free Trial
- 14-day full-featured trial
- No credit card required
- Guided onboarding

---

## Roadmap Overview

### Phase 1: MVP (Months 1-3)
- Team member management (F1.1, F1.2)
- Project management (F2.1, F2.2, F2.3)
- Basic resource allocation (F3.1)
- Project financials (F4.1)
- Core UI/UX

### Phase 2: Financial Intelligence (Months 4-6)
- Revenue forecasting (F4.2)
- Profitability dashboard (F4.3)
- Scenario planning (F3.2)
- Client management (F6.1)
- Reporting (F5.1, F5.2)

### Phase 3: Scale & Integrate (Months 7-9)
- User roles & permissions (F7.1)
- Integrations (F7.2)
- Mobile optimization
- Advanced analytics
- API for custom integrations

---

## Open Questions

1. **Time Tracking Integration:** Do we build basic time entry or only integrate with existing tools?
2. **Actuals vs. Forecasts:** How prominently do we show actual hours/costs vs. projected?
3. **Multi-Currency:** Is this needed for initial launch?
4. **Collaboration Features:** Comments, notifications, @mentions—how robust?
5. **Historical Data:** How much history do we maintain? Archiving strategy?

---

## Appendix

### Glossary

- **Utilization:** Percentage of available hours that are allocated to billable work
- **Bench:** Team members with unallocated time
- **Blended Rate:** Average bill/cost rate across team
- **SOW:** Statement of Work
- **T&M:** Time and Materials (billing by actual hours)
- **Fixed Bid:** Project with set price regardless of hours
- **Retainer:** Ongoing monthly engagement with set hours/budget
- **Margin:** Revenue minus Cost
- **Burn Rate:** Rate at which budget/hours are being consumed

### Competitive Research Summary

| Competitor | Strength | Weakness |
|-----------|----------|----------|
| Harvest Forecast | Simple, visual | No financials |
| Float | Good UX, integrations | Limited financial view |
| Runn | Modern, scenario planning | Complex setup |
| Productive.io | Full-featured | Too complex, expensive |
| Resource Guru | Scheduling focus | No project financials |
