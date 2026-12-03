<a id="top"></a>
# Entrepreneurial WIL GitHub Portfolio

## D6 Food Bulk

A portfolio of project evidence and reflections for **Project Presentation 3 (PRP372S)**.

<a id="table-of-contents"></a>
## Table of Contents

- [1. Portfolio Overview](#portfolio-overview)
- [2. Student Details](#student-details)
- [3. Project Links and Technology Stack](#project-links-and-technology-stack)
- [4. Agile Team Charter](#agile-team-charter)
- [5. User Stories and Tasks](#user-stories-and-tasks)
- [6. Product Backlog](#product-backlog)
- [7. Sprint Backlog](#sprint-backlog)
  - [7.1.1 Sprint 1: User Registration & Authentication](#sprint-1-user-registration-authentication)
  - [7.1.2 Sprint 2: Product Catalogue](#sprint-2-product-catalogue)
  - [7.1.3 Sprint 3: Shopping Cart](#sprint-3-shopping-cart)
  - [7.1.4 Sprint 4: Bulk Ordering](#sprint-4-bulk-ordering)
  - [7.1.5 Sprint 5: Payment System](#sprint-5-payment-system)
- [8. Agile Logbook](#agile-logbook)
  - [8.1.1 Logbook Period: 14–17 July 2026](#logbook-14-17-july-2026)
  - [8.1.2 Logbook Period: 21–24 July 2026](#logbook-21-24-july-2026)
  - [8.1.3 Logbook Period: 28–31 July 2026](#logbook-28-31-july-2026)
  - [8.1.4 Logbook Period: 4–7 August 2026](#logbook-4-7-august-2026)
- [9. Evidence Limits and Original Documents](#evidence-limits-original-documents)

---

<a id="portfolio-overview"></a>
## 1. Portfolio Overview

This portfolio documents the Entrepreneurial Work-Integrated Learning project completed between 14 July and 30 October. The project involved developing a business concept, organising the work into manageable backlog items and sprints, and presenting progress throughout the development process.

Our team developed **D6 Food Bulk**, a platform designed to help NSFAS students access affordable groceries from wholesalers. Students can create customised food bulks according to their needs and budgets. The initial service area focuses on CPUT residences at the Cape Town Campus.

<p align="left">
  <a href="assets/project-overview/d6_food_bulk_homepage.png"><img src="assets/project-overview/d6_food_bulk_homepage.png" alt="D6 Food Bulk application homepage" width="100%"></a>
</p>

<p align="left"><sub>D6 Food Bulk homepage — affordable bulk groceries, student savings and residence delivery</sub></p>

<p align="right"><strong>End of Section 1 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="student-details"></a>
## 2. Student Details

- **Name and Surname:** Tiyani Ngwana
- **Student Number:** 231266731
- **Institution:** Cape Peninsula University of Technology
- **Course:** Diploma in ICT Applications Development
- **Module:** Project Presentation 3
- **Module Code:** PRP372S

<p align="right"><strong>End of Section 2 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="project-links-and-technology-stack"></a>
## 3. Project Links and Technology Stack

### 3.1 Project Links

- **Live Application:** [D6 Food Bulk](https://cptdfb.vercel.app/)
- **Project Board:** [D6 Food Bulk on Trello](https://trello.com/invite/b/69f78ec09a27fa85efb7a81d/ATTI6dfcd3ac97b1d0ff578fd4b64024e3f2A65F99B8/d6-food-bulk)
- **Direct Trello Board:** [D6 Food Bulk board](https://trello.com/b/b3Akuvef/d6-food-bulk)

### 3.2 Application Development

- <img src="assets/icons/technology/java.svg" width="24" height="24" alt="Java logo"> **Java** — Implements the backend business logic and application services.
- <img src="assets/icons/technology/springboot.svg" width="24" height="24" alt="Spring Boot logo"> **Spring Boot** — Provides the backend framework used to build the application's REST services.
- <img src="assets/icons/technology/react.svg" width="24" height="24" alt="React logo"> **React** — Builds the component-based frontend and interactive user interface.
- <img src="assets/icons/technology/springsecurity.svg" width="24" height="24" alt="Spring Security logo"> **Spring Security** — Supports authentication, authorisation and protected application access.

### 3.3 Data and Deployment

- <img src="assets/icons/technology/tidb.svg" width="24" height="24" alt="TiDB logo"> **TiDB** — Stores structured application and Product Catalogue data in a MySQL-compatible distributed SQL database.
- <img src="assets/icons/technology/vercel.svg" width="24" height="24" alt="Vercel logo"> **Vercel** — Deploys and serves the React frontend.
- <img src="assets/icons/technology/render.svg" width="24" height="24" alt="Render logo"> **Render** — Hosts and deploys the backend application services.

<sub>Technology logos sourced from [Simple Icons](https://simpleicons.org/) and [Devicon](https://devicon.dev/).</sub>

> The technology descriptions record the intended or documented role of each technology. They do not, on their own, prove that every service was deployed or that every feature was fully tested.

<p align="right"><strong>End of Section 3 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="agile-team-charter"></a>
## 4. <img src="assets/icons/agile-team-charter.svg" width="24" height="24" alt="Agile Team Charter icon"> Agile Team Charter

### 4.1 Evidence

This section presents the completed **D6 Food Bulk Agile Team Charter** and supporting communication evidence. Screenshots are displayed at a compact size and can be selected to open at full resolution.

#### 4.1.1 Completed Team Charter and Original Document

The charter defines the team's purpose, roles, Kanban workflow, communication channels, working agreements, decision-making process, Definition of Done, risks and commitments.

- [View the original Word document in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Fagile-team-charter%2Fagile_team_charter.docx)
- [Download the original Word document](assets/agile-team-charter/agile_team_charter.docx)

<details>
<summary><strong>Open the complete source charter: D6 Food Bulk Agile Team Charter</strong></summary>

<a id="complete-agile-team-charter"></a>
### D6 Food Bulk Agile Team Charter

#### 1. Team Purpose and Vision

##### Why do we exist as a team?

We exist to design and develop an affordable, student-focused grocery platform that makes it easier for NSFAS students living in CPUT residences to buy groceries from wholesalers and arrange safe residence delivery or collection.

##### Team mission

Our mission is to work collaboratively and incrementally to build **D6 Food Bulk**, beginning with students in CPUT Cape Town Campus residences. We will organise work transparently, validate important business assumptions and deliver useful features that respond to students' needs and budgets.

##### Success definition

The team will consider the project successful when:

- Students can use the agreed core journey, from account registration and product browsing to cart, bulk ordering and payment.
- The solution clearly supports affordable grocery bundles, student savings and residence delivery or collection.
- Work is linked to user stories, assigned to a team member and tracked on Trello.
- Completed work meets its acceptance criteria and is reviewed and tested.
- Supplier prices, delivery costs and other business assumptions are clearly identified and validated before being presented as confirmed facts.
- The team completes the agreed project evidence and presentation requirements by the required deadlines.

##### Product or service

**D6 Food Bulk** is a digital platform that allows NSFAS students to access wholesaler groceries and create customised food bulks according to their needs and budgets. Its planned service includes student registration and authentication, a product catalogue, a shopping cart, bulk ordering, payment, and safe residence delivery or collection. The initial service area is CPUT residences at the Cape Town Campus.

#### 2. Team Members and Roles

The team works cross-functionally. All members contribute to planning, task delivery, reviews, presentations and continuous improvement.

| Team member | Role and contribution |
|---|---|
| **Sinazo Ntsimbi** | Team member. Contributes to product-backlog coordination, planning, research and validation, assigned Trello tasks, team discussions, reviews and presentations. |
| **Sibulele Sanda Pama** | Team member. Contributes to planning, website development, assigned Trello tasks, team discussions, reviews and presentations. |
| **Tiyani Ngwana** | Developer and portfolio contributor. Contributes to frontend and backend implementation, database integration, testing, bug fixing, technical evidence, Trello updates and sprint reviews. |

Task ownership may change between sprints according to the user story, workload and skills required. Every Trello card must have a clear owner and deadline.

#### 3. Ways of Working

##### 3.1 Agile framework

The team uses a **Kanban-style workflow in Trello** to manage user stories and tasks.

The agreed workflow is:

1. Add agreed user stories and tasks to the Product Backlog.
2. Define acceptance criteria and split large activities into manageable tasks.
3. Assign each task to an owner and add a deadline.
4. Move active tasks to **In Progress**.
5. Raise blockers early and record decisions or assumptions on the relevant card.
6. Review and test completed work.
7. Move work to **Completed** only when it meets the Definition of Done.

Trello is the shared source of truth for task ownership and status. Team members update cards when work starts, changes or finishes.

##### 3.2 Ceremonies

| Ceremony | Purpose | Timing |
|---|---|---|
| **Sprint planning** | Agree on the sprint goal, prioritise user stories, assign tasks and confirm acceptance criteria. | At the start of each sprint. |
| **Daily stand-up** | Share completed work, planned work and blockers. Keep the discussion short and focused. | Each working day, through an agreed meeting or WhatsApp update. |
| **Taskboard walkthrough** | Check work in the backlog, in progress and completed columns; identify missing tasks and bottlenecks. | During the sprint and whenever the board is unclear. |
| **Sprint review** | Demonstrate progress, compare completed work with user needs and gather team feedback. | At the end of each sprint. |
| **Retrospective** | Discuss what worked, what did not work and what the team will improve in the next sprint. | After each sprint review. |

#### 4. Working Agreements

We agree to:

- Show up prepared and on time for agreed meetings.
- Respect meeting timeboxes and keep stand-ups focused.
- Treat each other respectfully and listen to every team member's input.
- Give specific and constructive feedback about the work.
- Take ownership of assigned tasks and communicate progress clearly.
- Raise blockers, risks and missed deadlines as early as possible.
- Update Trello immediately when work begins, changes or is completed.
- Record important decisions and action items in writing.
- Separate confirmed decisions from assumptions that still need validation.
- Complete agreed sprint work before adding unplanned features.
- Ask for support when a task is unclear or cannot be completed on time.
- Review our working methods and commit to continuous improvement.

#### 5. Communication

##### Primary channels

- **WhatsApp:** Daily coordination, short stand-up updates, reminders, quick questions and urgent blockers.
- **Outlook email:** Formal communication, meeting invitations, document sharing, submission information and decisions that need a lasting record.
- **Trello:** User stories, task assignments, deadlines, status updates, acceptance criteria and links to evidence.
- **Microsoft Teams:** Online meetings, presentations or demonstrations when required.

##### Response-time expectations

- Urgent blockers sent through WhatsApp should be acknowledged as soon as possible during normal working hours and, where possible, within **two hours**.
- Non-urgent WhatsApp messages should receive a response within the **same working day**.
- Outlook emails should receive a response within **24 hours on weekdays**.
- A team member who is unavailable or expects a delay must notify the group and update affected tasks.

##### Remote or hybrid norms

- Join agreed online meetings on time and from a suitable environment where possible.
- Keep a microphone muted when not speaking and use a camera when a presentation or discussion benefits from it.
- Share files through Outlook or an agreed shared location instead of relying only on chat history.
- Post missed updates and action items in writing so absent members can catch up.
- Respect members' study schedules and agree on meeting times in advance.

#### 6. Decision-Making

- [x] **Consensus**
- [ ] Product Owner final decision
- [ ] Team vote as the first option
- [ ] Agile Lead decides after input

The team first discusses decisions openly and aims for consensus. Decisions should be guided by student needs, the agreed project scope, available evidence, technical feasibility and deadlines. Important decisions must be recorded in Trello or Outlook email.

If consensus cannot be reached within the available time, the team will:

1. Clearly state the options, evidence, risks and deadline.
2. Use a majority team vote.
3. Record the outcome and any unresolved concern.
4. Escalate academic requirements to the lecturer or project supervisor when the team still cannot proceed.

Technical decisions may be led by the member doing the implementation, but the impact must be explained to the team before the decision is finalised.

#### 7. Definition of Done

A user story or task is **Done** only when:

- Its agreed acceptance criteria have been met.
- The required design, code, research or documentation has been completed.
- Relevant code has been reviewed and the feature has been tested at the appropriate level.
- Known critical defects have been fixed; non-critical issues are recorded and prioritised.
- Security, authentication and data-handling requirements have been checked where relevant.
- Supporting documentation and portfolio evidence have been updated.
- The Trello card contains an accurate status, links and notes.
- The work has been reviewed by at least one other team member.
- The result supports the agreed student-focused product outcome.
- The work has been demonstrated or deployed to the agreed environment when required.

Moving a card to **Completed** without meeting these conditions does not make the work Done.

#### 8. Core Values and Behaviours

| Value | Expected behaviour |
|---|---|
| **Respect** | We listen, communicate professionally and value each person's contribution. |
| **Transparency** | We keep task status, blockers, decisions and assumptions visible. |
| **Accountability** | We own assigned work, meet commitments and communicate delays early. |
| **Trust** | We act reliably, ask for help when needed and support one another. |
| **Learning mindset** | We accept feedback, test assumptions and improve after each sprint. |
| **Student focus** | We assess features and business decisions against real student needs, affordability and safety. |

#### 9. Risks and Constraints

##### Known risks

- Supplier prices, grocery availability and student demand may not be confirmed.
- Delivery costs, transport partners and delivery times may remain uncertain.
- Adding new ideas before committed sprint work is complete may cause scope creep.
- Incomplete Trello updates may reduce visibility and create duplicated or missed work.
- Delayed communication may block dependent tasks.
- Limited testing time may allow defects to remain in the application.
- Unverified assumptions may be presented incorrectly as final business decisions.

##### Dependencies

- Supplier and wholesaler information.
- Student feedback and validation of customer needs.
- Delivery or collection arrangements, including Block Agent responsibilities.
- Availability of team members and timely completion of dependent tasks.
- Trello, WhatsApp, Outlook email and Microsoft Teams access.
- The application stack and hosting services: React, Java, Spring Boot, Spring Security, TiDB, Vercel and Render.

##### Constraints

- The project runs within fixed academic deadlines and short sprint periods.
- Team members must balance project work with other academic responsibilities.
- The initial target area is limited to CPUT Cape Town Campus residences.
- Budget, supplier pricing, delivery costs and partner arrangements require validation.
- The team has limited time for research, development, testing and presentation preparation.

##### Risk response

The team will prioritise high-value work, divide large tasks, assign clear owners, record assumptions, validate business information before final decisions and escalate blockers early.

#### 10. Review and Improvement

The charter will be reviewed:

- [ ] Quarterly
- [ ] Release
- [x] **At each retrospective**

The team may update this charter when responsibilities, tools, project constraints or ways of working change. Changes require team agreement and must be communicated in writing.

**Last updated:** 24 October 2026

#### 11. Team Commitment

By working on this team, we commit to the purpose, values, responsibilities and agreements outlined in this charter. The initials below record each member's agreement.

| Name | Signature or agreement | Date |
|---|---|---|
| Sinazo Ntsimbi | **SN** | 17 July 2026 |
| Sibulele Sanda Pama | **SP** | 17 July 2026 |
| Tiyani Ngwana | **TN** | 17 July 2026 |

#### 12. Evidence Alignment

This charter reflects the project's recorded practices and findings:

- The project purpose, target users, initial service area and technology stack are documented in the [Portfolio Overview](#portfolio-overview) and [Project Links and Technology Stack](#project-links-and-technology-stack).
- Trello task ownership, visible workflow, blocker reporting, team feedback and the student-focused outcome are documented in the [Agile Team Charter STAR reflection](#agile-team-charter-star-reflection).
- The Product Backlog, In Progress and Completed workflow, daily stand-up questions, taskboard walkthrough, sprint review, risks and improvement actions are documented in the [14–17 July Agile Logbook](#logbook-14-17-july-2026).
- Tiyani's implementation, testing, bug-fixing and review responsibilities are documented in the [Sprint Backlog STAR reflection](#sprint-backlog-star-reflection).
- The [Outlook communication screenshots](#charter-communication-evidence) document product-backlog preparation, Trello updates, Figma review, website planning and GitHub collaboration involving all three team members.
- WhatsApp and Outlook email were confirmed by the team as its primary communication channels.

Supplier pricing, delivery costs and delivery arrangements remain assumptions until validated.

</details>

<a id="charter-communication-evidence"></a>
#### 4.1.2 Communication and Collaboration Evidence

The Outlook email records document how the team coordinated work between July and August 2026. They support the charter agreements on communication, transparency, feedback, shared planning and task ownership.

##### 4.1.2.1 Product Backlog Preparation and Updates

<p align="left">
  <a href="assets/agile-team-charter/outlook_product_backlog_messages.png"><img src="assets/agile-team-charter/outlook_product_backlog_messages.png" alt="Outlook email discussion between Sinazo Ntsimbi and Tiyani Ngwana about the Product Backlog presentation and updates" width="480"></a>
</p>

<p align="left"><sub><strong>Figure 1.</strong> Sinazo Ntsimbi and Tiyani Ngwana coordinate preparation and updates for the Product Backlog presentation, 22–23 July 2026. Select the image to view it at full size.</sub></p>

**Evidence shown:** The messages record advance preparation, review of shared work and follow-up after the team session.

##### 4.1.2.2 Trello and Figma Review

<p align="left">
  <a href="assets/agile-team-charter/outlook_trello_figma_updates.png"><img src="assets/agile-team-charter/outlook_trello_figma_updates.png" alt="Outlook email discussion between Tiyani Ngwana and Sinazo Ntsimbi about Trello backlog updates and Figma design feedback" width="480"></a>
</p>

<p align="left"><sub><strong>Figure 2.</strong> Tiyani Ngwana and Sinazo Ntsimbi exchange updates about the Trello backlogs and Figma design, 24–28 July 2026. Select the image to view it at full size.</sub></p>

**Evidence shown:** The messages document visible Trello updates, a request for design feedback and acknowledgement of reviewed work.

##### 4.1.2.3 Website and GitHub Collaboration

<p align="left">
  <a href="assets/agile-team-charter/outlook_github_collaboration.png"><img src="assets/agile-team-charter/outlook_github_collaboration.png" alt="Outlook email discussion between Sibulele Sanda Pama and Tiyani Ngwana about website work and GitHub collaboration" width="480"></a>
</p>

<p align="left"><sub><strong>Figure 3.</strong> Sibulele Sanda Pama and Tiyani Ngwana discuss website work, repository sharing and contributor coordination, 3–10 August 2026. Select the image to view it at full size.</sub></p>

**Evidence shown:** The messages record website planning, repository access and coordination of team contributions through GitHub.

#### 4.1.3 Evidence Alignment

The communication records support the following charter commitments:

- **Communication:** Outlook email was used for project updates, feedback and formal coordination.
- **Transparency:** Trello updates made backlog work and progress visible to the team.
- **Collaboration:** Team members reviewed work, exchanged feedback and coordinated website contributions.
- **Accountability:** Messages recorded follow-ups, acknowledgements and requests for specific action.
- **Shared tools:** The team used Outlook, Trello, Figma and GitHub to coordinate project work.

<a id="agile-team-charter-star-reflection"></a>
### 4.2 STAR Reflection

#### 4.2.1 Situation

At the beginning of the D6 Food Bulk project, our team had to turn a shared business idea into a focused digital product. The platform needed to serve NSFAS students in CPUT residences while also presenting wholesaler products and student rates clearly. Because team members had different responsibilities, we needed a shared understanding of the project scope, expected quality and way of working.

#### 4.2.2 Task

My responsibility was to understand how my contribution supported the product vision and to work according to the team's agreed standards. I also needed to communicate my progress clearly, take ownership of assigned work and raise any issue that could delay the team.

#### 4.2.3 Action

I contributed to clarifying the purpose and initial scope of the platform, with the Cape Town Campus residences as the first service area. I used the shared Trello board to follow assigned work and make progress visible. I communicated blockers, considered feedback from other team members and checked that completed work supported the agreed student-focused outcome before treating it as finished.

#### 4.2.4 Result

The charter gave the team a common point of reference and made individual responsibilities easier to connect to the final product. It reduced uncertainty about our priorities and encouraged accountability. I learned that a team charter is useful only when its agreements guide daily communication, decision-making and quality throughout the project.

<p align="right"><strong>End of Section 4 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="user-stories-and-tasks"></a>
## 5. <img src="assets/icons/user-stories-and-tasks.svg" width="24" height="24" alt="User Stories and Tasks icon"> User Stories and Tasks

### 5.1 Evidence

This section presents the documented user stories, task breakdowns, application screenshots and direct Trello evidence for **D6 Food Bulk**. Each image is displayed at a compact size and can be selected to open at full resolution.

#### 5.1.1 Registration and Authentication

##### 5.1.1.1 User Story

> **As a student, I want to create an account and log in securely so that I can access the D6 Food Bulk platform and place grocery orders.**

##### 5.1.1.2 Task Breakdown

- Design the student registration page.
- Capture and validate the required student account information.
- Implement student and administrator login options.
- Provide password-recovery navigation and a reset process.
- Create a student profile page for account information.

##### 5.1.1.3 Application Evidence

<p align="left">
  <a href="assets/user-stories/create_account.png"><img src="assets/user-stories/create_account.png" alt="D6 Food Bulk student registration page" width="30%"></a>
  <a href="assets/user-stories/login_account.png"><img src="assets/user-stories/login_account.png" alt="D6 Food Bulk student and administrator login page" width="30%"></a>
  <a href="assets/user-stories/forgot_password.png"><img src="assets/user-stories/forgot_password.png" alt="D6 Food Bulk password recovery page" width="30%"></a>
</p>

<p align="left"><sub><strong>Figure 1.</strong> Student account registration, student and administrator login, and password-recovery interfaces. Select an image to view it at full size.</sub></p>

**Evidence shown:** The interfaces document the account-creation, login and password-recovery steps associated with the user story.

##### 5.1.1.4 Trello Evidence

- [View the Registration and Authentication user story and tasks on Trello](https://trello.com/c/4a8lOFZi/183-user-registration-authentication)

#### 5.1.2 Shopping Cart Management

##### 5.1.2.1 User Story

> **As a student, I want to add, update and remove items from my shopping cart so that I can review my order before making payment.**

##### 5.1.2.2 Task Breakdown

- Add selected grocery items and food bulks to the cart.
- Increase or decrease item quantities.
- Remove unwanted items from the cart.
- Recalculate the subtotal, delivery charge and order total.
- Provide navigation from the cart to the delivery step.

##### 5.1.2.3 Application Evidence

<p align="left">
  <a href="assets/user-stories/shopping_cart_application.png"><img src="assets/user-stories/shopping_cart_application.png" alt="D6 Food Bulk shopping cart with editable quantity, removal and order summary" width="420"></a>
</p>

<p align="left"><sub><strong>Figure 2.</strong> Shopping Cart interface showing quantity controls, item removal and the order summary. Select the image to view it at full size.</sub></p>

**Evidence shown:** The interface documents cart-item controls, calculated order information and navigation to the next ordering step.

##### 5.1.2.4 Trello Evidence

- [View the Shopping Cart user story and tasks on Trello](https://trello.com/c/ogbcGSsu/193-shopping-cart)

#### 5.1.3 Bulk Ordering

##### 5.1.3.1 User Story

> **As a student, I want to join or create a bulk order so that I can save money by buying groceries with other students.**

##### 5.1.3.2 Task Breakdown

- Allow a student to create or customise a food bulk.
- Add ready-made and customised bulks to the same cart.
- Display the products included in a customised bulk.
- Update quantities or remove a bulk before checkout.
- Recalculate the combined bulk total and delivery charge.

##### 5.1.3.3 Application Evidence

<p align="left">
  <a href="assets/user-stories/bulk_ordering_application.png"><img src="assets/user-stories/bulk_ordering_application.png" alt="D6 Food Bulk cart containing ready-made and customised student food bulks" width="420"></a>
</p>

<p align="left"><sub><strong>Figure 3.</strong> Ready-made and customised student food bulks displayed together for review. Select the image to view it at full size.</sub></p>

**Evidence shown:** The interface documents how ready-made and customised food bulks appear together before checkout.

##### 5.1.3.4 Trello Evidence

- [View the Bulk Ordering user story and tasks on Trello](https://trello.com/c/jePzJ9YR/197-bulk-ordering)

#### 5.1.4 Secure Checkout and Payment

##### 5.1.4.1 User Story

> **As a student, I want to pay for my groceries securely so that my order can be processed immediately.**

##### 5.1.4.2 Task Breakdown

- Capture the recipient and residence-delivery details.
- Provide D6 Food Bulk Wallet and cash-on-delivery options.
- Display the available wallet balance and amount due.
- Present the grocery lines, delivery charge and final total for review.
- Process the selected payment method and submit the order.

##### 5.1.4.3 Application Evidence

<p align="left">
  <a href="assets/user-stories/checkout_payment_application.png"><img src="assets/user-stories/checkout_payment_application.png" alt="D6 Food Bulk checkout with delivery details, wallet payment and order review" width="420"></a>
</p>

<p align="left"><sub><strong>Figure 4.</strong> Checkout interface showing delivery details, payment options, wallet information and the final order review. Select the image to view it at full size.</sub></p>

**Evidence shown:** The interface documents the information and payment options presented during checkout.

##### 5.1.4.4 Trello Evidence

- [View the Secure Checkout and Payment user story and tasks on Trello](https://trello.com/c/xrggHiG3/201-payment-system)

<a id="user-stories-and-tasks-star-reflection"></a>
### 5.2 STAR Reflection

#### 5.2.1 Situation

D6 Food Bulk needed clear user stories that translated student needs into manageable features. The main journeys covered account access, shopping-cart management, bulk ordering, and checkout and payment. Without this structure, the team could lose sight of what each feature needed to achieve for a student.

#### 5.2.2 Task

My task was to document the four student-centred user stories, divide each story into focused tasks and connect the requirements to the available Trello and interface evidence. I also needed to keep the stories separate from sprint planning so that each section had a clear purpose.

#### 5.2.3 Action

I used the **“As a student, I want … so that …”** format for every story and documented five supporting tasks beneath each one. I linked the registration, login, password-recovery, shopping-cart, bulk-ordering and checkout screenshots to the relevant stories. I also added a direct Trello card link under each evidence block so that the requirement, task breakdown and visual evidence could be traced together.

#### 5.2.4 Result

The section now provides a clear record of four user needs, their task breakdowns, six interface screenshots and their related Trello cards. The evidence shows how the planned journeys are represented in the application interface, but it does not by itself prove that every feature passed functional or acceptance testing. I learnt that a strong user story should remain focused on the user's goal and should be supported by traceable tasks and appropriate evidence.

<p align="right"><strong>End of Section 5 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="product-backlog"></a>
## 6. <img src="assets/icons/product-backlog.svg" width="24" height="24" alt="Product Backlog icon"> Product Backlog

### 6.1 Evidence

This section presents the documented Product Catalogue backlog for **D6 Food Bulk**, including its user story, task categories, Tiyani Ngwana's assigned contributions, Trello records, and supporting database and interface evidence. Each screenshot can be selected to open at full resolution.

#### 6.1.1 Product Catalogue Backlog

##### 6.1.1.1 User Story

> **As a student, I want to browse and search for grocery products so that I can easily find the items I need.**

##### 6.1.1.2 Backlog Objective

Provide a clear, searchable catalogue that displays grocery information, categories, availability and discounted student prices.

##### 6.1.1.3 Backlog Items

###### 6.1.1.3.1 Catalogue Design

- Design the Product Catalogue page.
- Design the Product Details page.
- Design the Product Catalogue interface.
- Create grocery categories.

###### 6.1.1.3.2 Product Data and Integration

- Design the product database.
- Add grocery products and categories to the database.
- Connect the catalogue to the database.
- Display product images and descriptions.

###### 6.1.1.3.3 Search and Discovery

- Implement product search.
- Implement category filtering.
- Allow students to browse products efficiently.

###### 6.1.1.3.4 Student Pricing and Availability

- Display student discount prices.
- Display product availability.
- Keep catalogue information clear enough to support purchasing decisions.

###### 6.1.1.3.5 Testing and Review

- Test product browsing.
- Test search and filter functionality.
- Test catalogue loading performance.
- Fix identified bugs and review the completed work.

##### 6.1.1.4 My Assigned Contribution

The Trello checklists assign the following Product Catalogue tasks to **Tiyani Ngwana**:

- Design the product database.
- Connect the catalogue to the database.
- Display student discount prices.
- Display product availability.
- Test catalogue loading performance.
- Fix bugs and support the final review.

#### 6.1.2 Screenshot Evidence

The screenshots document the Product Catalogue user story and checklist items organised across four working days.

<p align="left">
  <a href="assets/product-backlog/product_catalogue_day_1.png"><img src="assets/product-backlog/product_catalogue_day_1.png" alt="Product Catalogue Day 1 design and database checklist" width="46%"></a>
  <a href="assets/product-backlog/product_catalogue_day_2.png"><img src="assets/product-backlog/product_catalogue_day_2.png" alt="Product Catalogue Day 2 development and database connection checklist" width="46%"></a>
</p>

<p align="left"><sub><strong>Figures 1–2.</strong> Day 1 documents catalogue, Product Details and database design. Day 2 documents catalogue development, product data and database connection.</sub></p>

<p align="left">
  <a href="assets/product-backlog/product_catalogue_day_3.png"><img src="assets/product-backlog/product_catalogue_day_3.png" alt="Product Catalogue Day 3 search filtering availability and discounts checklist" width="46%"></a>
  <a href="assets/product-backlog/product_catalogue_day_4.png"><img src="assets/product-backlog/product_catalogue_day_4.png" alt="Product Catalogue Day 4 testing bug fixing and review checklist" width="46%"></a>
</p>

<p align="left"><sub><strong>Figures 3–4.</strong> Day 3 documents search, filtering, availability and student discounts. Day 4 documents browsing tests, search and filter tests, bug fixing and review. Select any image to view it at full size.</sub></p>

**Evidence shown:** The four records connect the Product Catalogue user story to design, data, search, pricing, testing and review activities.

#### 6.1.3 Trello Evidence

The following links open the specific Product Catalogue cards and consolidated backlog record:

- [Design and database tasks](https://trello.com/c/CbJwEqPR/190-product-catalogue)
- [Development and integration tasks](https://trello.com/c/SUCMkBHx/189-product-catalogue)
- [Search, filtering and pricing tasks](https://trello.com/c/9RbyDtWp/188-product-catalogue)
- [Testing and review tasks](https://trello.com/c/iidvc3Wi/187-product-catalogue)
- [Consolidated Product Catalogue backlog checklist](https://trello.com/c/U1xUQd76/186-product-catalogue)
- [View the complete D6 Food Bulk Product Backlog](https://trello.com/invite/b/69f78ec09a27fa85efb7a81d/ATTI6dfcd3ac97b1d0ff578fd4b64024e3f2A65F99B8/d6-food-bulk)

#### 6.1.4 Technical Implementation Evidence

##### 6.1.4.1 TiDB Overview

[TiDB](https://docs.pingcap.com/tidbcloud/tidb-cloud-intro/) is an open-source distributed SQL database. TiDB Cloud provides it as a managed database service that handles infrastructure, scaling and availability while applications use standard SQL.

TiDB is [compatible with the MySQL protocol](https://docs.pingcap.com/tidbcloud/mysql-compatibility/), allowing the application to connect through common MySQL drivers and familiar SQL syntax.

##### 6.1.4.2 D6 Food Bulk Product Data

D6 Food Bulk uses TiDB as the central data source for the Product Catalogue:

- Product records are stored in the `dfb.products` table.
- Each record contains fields such as `id`, `category`, `contents`, `description`, `food_info` and `image`.
- The application retrieves these records for the website instead of storing catalogue content directly in the page.
- Categories and product data support catalogue organisation and filtering.
- Image paths connect database records to the corresponding product images shown by the interface.

This structure keeps Product Catalogue information in one place and allows product records to be updated without rewriting the interface.

##### 6.1.4.3 TiDB Product Records

The screenshot shows the query `SELECT * FROM dfb.products LIMIT 100;` and the available Product Catalogue records in the `dfb.products` table.

<p align="left">
  <a href="assets/product-backlog/tidb_products.png"><img src="assets/product-backlog/tidb_products.png" alt="TiDB query results showing D6 Food Bulk Product Catalogue records" width="720"></a>
</p>

<p align="left"><sub><strong>Figure 5.</strong> Product records shown in the <code>dfb.products</code> table. Select the image to view it at full size.</sub></p>

**Evidence shown:** The query result documents the Product Catalogue table structure and the product records available from TiDB.

##### 6.1.4.4 TiDB-Powered Frontend Catalogue

The following interface screenshots show catalogue price filters for students browsing within selected budgets.

###### 6.1.4.4.1 Products Under R100

<p align="left">
  <a href="assets/product-backlog/frontend_under_100.png"><img src="assets/product-backlog/frontend_under_100.png" alt="D6 Food Bulk catalogue filtered to products under R100" width="320"></a>
</p>

<p align="left"><sub><strong>Figure 6.</strong> Product Catalogue interface displaying products priced below R100. Select the image to view it at full size.</sub></p>

###### 6.1.4.4.2 Products Under R200

<p align="left">
  <a href="assets/product-backlog/frontend_under_200.png"><img src="assets/product-backlog/frontend_under_200.png" alt="D6 Food Bulk catalogue filtered to products under R200" width="320"></a>
</p>

<p align="left"><sub><strong>Figure 7.</strong> Product Catalogue interface displaying products priced below R200. Select the image to view it at full size.</sub></p>

**Evidence shown:** The two interfaces document Product Catalogue views using the R100 and R200 price filters.

<a id="product-backlog-star-reflection"></a>
### 6.2 STAR Reflection

#### 6.2.1 Situation

Students needed a clear Product Catalogue before they could select groceries, build bulk orders or continue to checkout. The catalogue therefore required structured product data, search and filtering support, product availability and prices suitable for student budgets.

#### 6.2.2 Task

The Trello checklists assigned me responsibility for designing the product database, connecting the catalogue to the database, displaying student discounts and availability, testing catalogue loading performance, and supporting bug fixing and the final review.

#### 6.2.3 Action

I organised my contribution around the dependency between the database and the frontend catalogue. The portfolio documents the `dfb.products` table in TiDB, the catalogue's database connection and the product fields used by the application. I linked my assigned work to four daily checklist screenshots and direct Trello cards. I also included frontend evidence showing products filtered below R100 and below R200 to demonstrate how structured catalogue data supports budget-based browsing.

#### 6.2.4 Result

The Product Backlog evidence now connects my assigned contribution to the Trello records, a populated TiDB product query and two frontend price-filter views. This creates clear traceability from planned catalogue work to the available database and interface evidence. Loading-time measurements, formal acceptance-test results and a detailed bug report are not included, so I cannot use these screenshots alone to claim that every catalogue requirement passed testing. I learnt to link backlog items to objective evidence while distinguishing demonstrated progress from unverified outcomes.

<p align="right"><strong>End of Section 6 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="sprint-backlog"></a>
## 7. <img src="assets/icons/sprint-backlog.svg" width="24" height="24" alt="Sprint Backlog icon"> Sprint Backlog

### 7.1 Evidence

This Sprint Backlog records the work assigned to **Tiyani Ngwana** across Sprints 1–5 on the [D6 Food Bulk Trello board](https://trello.com/b/b3Akuvef/d6-food-bulk). Each task links directly to its Trello card.

<a id="sprint-1-user-registration-authentication"></a>
#### 7.1.1 Sprint 1: User Registration & Authentication

**Sprint focus:** Establish secure student access through registration, login, profile management and password recovery.

> **User Story:** As a student, I want to create an account and log in securely so that I can access the D6 Food Bulk platform and place grocery orders.

##### 7.1.1.1 Trello Screenshot

<p align="left">
  <a href="assets/sprint-backlog/sprint_1_registration_authentication.png"><img src="assets/sprint-backlog/sprint_1_registration_authentication.png" alt="Sprint 1 Trello card for registration page design" width="480"></a>
</p>

<p align="left"><sub>Sprint 1 evidence — Registration page UI assigned to Tiyani Ngwana</sub></p>

**Direct Trello access:** [Open Sprint 1 on Trello](https://trello.com/c/cTQGadd8/219-design-the-registration-page-ui)

##### 7.1.1.2 My Assigned Tasks

- [Design the registration page UI](https://trello.com/c/cTQGadd8/219-design-the-registration-page-ui)
- [Develop the user registration functionality](https://trello.com/c/le7n5XRN/221-develop-the-user-registration-functionality)
- [Validate student email addresses during registration](https://trello.com/c/ss9yKc6Z/237-validate-student-email-addresses-during-registration)
- [Test product browsing](https://trello.com/c/hEUHQ9mp/224-test-product-browsing)

##### 7.1.1.3 Explanation and Evidence

My assigned work focused on student-registration design and development, student-email validation and a testing task. The product-browsing test is listed because Trello currently assigns that card to me within Sprint 1. The available registration interfaces are documented in the [Registration and Authentication user-story evidence](#user-stories-and-tasks); the screenshots do not independently verify the functionality or test outcome.

<a id="sprint-2-product-catalogue"></a>
#### 7.1.2 Sprint 2: Product Catalogue

**Sprint focus:** Build a database-driven catalogue where students can browse, search and filter groceries and view student pricing.

> **User Story:** As a student, I want to browse and search for grocery products so that I can easily find the items I need.

##### 7.1.2.1 Trello Screenshot

<p align="left">
  <a href="assets/sprint-backlog/sprint_2_product_catalogue.png"><img src="assets/sprint-backlog/sprint_2_product_catalogue.png" alt="Sprint 2 Trello card for product database design" width="480"></a>
</p>

<p align="left"><sub>Sprint 2 evidence — Product database design assigned to Tiyani Ngwana</sub></p>

**Direct Trello access:** [Open Sprint 2 on Trello](https://trello.com/c/lrVjlW6S/232-design-the-product-database)

##### 7.1.2.2 My Assigned Tasks

- [Design the product database](https://trello.com/c/lrVjlW6S/232-design-the-product-database)
- [Connect the catalogue to the database](https://trello.com/c/fEs3nyI1/234-connect-the-catalogue-to-the-database)
- [Display product availability and student discounts](https://trello.com/c/FZeR2ykU/236-display-product-availability-and-student-discounts)
- [Fix bugs and review the sprint](https://trello.com/c/qvnt6gaJ/241-fix-bugs-and-review-the-sprint)

##### 7.1.2.3 Explanation and Evidence

My assigned work covered the Product Catalogue database foundation, catalogue-to-database connection, availability and student-discount information, bug fixing and sprint review. The available database and catalogue screenshots are documented in the [Product Backlog evidence](#product-backlog); they show the recorded data and interfaces rather than independently proving every assigned task was completed.

<a id="sprint-3-shopping-cart"></a>
#### 7.1.3 Sprint 3: Shopping Cart

**Sprint focus:** Allow students to add, remove and update items, preserve their carts and review accurate totals before checkout.

> **User Story:** As a student, I want to add, update and remove items from my shopping cart so that I can review my order before making payment.

##### 7.1.3.1 Trello Screenshot

<p align="left">
  <a href="assets/sprint-backlog/sprint_3_shopping_cart.png"><img src="assets/sprint-backlog/sprint_3_shopping_cart.png" alt="Sprint 3 Trello card for Shopping Cart page design" width="480"></a>
</p>

<p align="left"><sub>Sprint 3 evidence — Shopping Cart page design shared with Tiyani Ngwana</sub></p>

**Direct Trello access:** [Open Sprint 3 on Trello](https://trello.com/c/UUlCUr1e/242-design-the-shopping-cart-page)

##### 7.1.3.2 My Assigned Tasks

- [Design the Shopping Cart page](https://trello.com/c/UUlCUr1e/242-design-the-shopping-cart-page) — Shared team task
- [Design the Checkout Summary page](https://trello.com/c/bVP3vmhm/246-design-the-checkout-summary-page)
- [Connect the shopping cart to the database](https://trello.com/c/ZVI74XVm/249-connect-the-shopping-cart-to-the-database)
- [Save cart items before checkout](https://trello.com/c/IBFitOgb/251-save-cart-items-before-checkout)
- [Test total calculations](https://trello.com/c/C59ZUGiF/254-test-total-calculations)

##### 7.1.3.3 Explanation and Evidence

My assigned work covered the shared Shopping Cart page design, Checkout Summary design, database connection, cart persistence and total-calculation testing. These tasks were intended to support the student's journey from selecting items to reviewing the order before payment. The available interface is shown in the [Shopping Cart user-story evidence](#user-stories-and-tasks); it does not independently prove persistence or calculation-test results.

<a id="sprint-4-bulk-ordering"></a>
#### 7.1.4 Sprint 4: Bulk Ordering

**Sprint focus:** Allow students to create or join shared grocery orders while tracking progress, contributions and deadlines.

> **User Story:** As a student, I want to join or create a bulk order so that I can save money by buying groceries with other students.

##### 7.1.4.1 Trello Screenshot

<p align="left">
  <a href="assets/sprint-backlog/sprint_4_bulk_ordering.png"><img src="assets/sprint-backlog/sprint_4_bulk_ordering.png" alt="Sprint 4 Trello card for bulk order database design" width="480"></a>
</p>

<p align="left"><sub>Sprint 4 evidence — Bulk order database design assigned to Tiyani Ngwana</sub></p>

**Direct Trello access:** [Open Sprint 4 on Trello](https://trello.com/c/TlpHRFWM/261-design-the-bulk-order-database)

##### 7.1.4.2 My Assigned Tasks

- [Design the bulk order database](https://trello.com/c/TlpHRFWM/261-design-the-bulk-order-database)
- [Connect bulk orders to the database](https://trello.com/c/rh0bxo3H/263-connect-bulk-orders-to-the-database)
- [Display bulk order deadlines](https://trello.com/c/50FrasEG/265-display-bulk-order-deadlines)
- [Fix bugs and conduct sprint review](https://trello.com/c/wX425S6z/267-fix-bugs-and-conduct-sprint-review)

##### 7.1.4.3 Explanation and Evidence

My assigned work covered bulk-order database design, an application connection, deadline visibility, bug fixing and sprint review. These tasks were intended to support time-sensitive shared grocery orders. The current interface is shown in the [Bulk Ordering user-story evidence](#user-stories-and-tasks); it does not independently prove the database connection, deadline behaviour or review outcome.

<a id="sprint-5-payment-system"></a>
#### 7.1.5 Sprint 5: Payment System

**Sprint focus:** Provide checkout, payment processing, transaction testing and payment-history support.

> **User Story:** As a student, I want to pay for my groceries securely so that my order can be processed immediately.

##### 7.1.5.1 Trello Screenshot

<p align="left">
  <a href="assets/sprint-backlog/sprint_5_payment_system.png"><img src="assets/sprint-backlog/sprint_5_payment_system.png" alt="Sprint 5 Trello card for Payment page design" width="480"></a>
</p>

<p align="left"><sub>Sprint 5 evidence — Payment page design assigned to Tiyani Ngwana</sub></p>

**Direct Trello access:** [Open Sprint 5 on Trello](https://trello.com/c/bv55KrwT/272-design-the-payment-page)

##### 7.1.5.2 My Assigned Tasks

- [Design the Payment page](https://trello.com/c/bv55KrwT/272-design-the-payment-page)
- [Integrate the payment gateway](https://trello.com/c/v8vGPifW/274-integrate-the-payment-gateway)
- [Display payment history](https://trello.com/c/rWhPxna6/277-display-payment-history)
- [Test payment transactions](https://trello.com/c/TxeeRaih/278-test-payment-transactions)

##### 7.1.5.3 Explanation and Evidence

My assigned work covered the Payment page design, payment-gateway integration, payment-history display and transaction testing. These tasks were intended to support order payment and access to payment records. The current checkout interface is shown in the [Secure Checkout and Payment user-story evidence](#user-stories-and-tasks); it does not independently prove secure payment processing, gateway integration or successful transaction tests.

#### 7.1.6 Supporting Links

- [View the D6 Food Bulk application](https://cptdfb.vercel.app/)
- [View the complete Trello board](https://trello.com/b/b3Akuvef/d6-food-bulk)
- [View the User Stories evidence](#user-stories-and-tasks)
- [View the Product Backlog evidence](#product-backlog)
- [View the Agile Logbooks](#agile-logbook)

<a id="sprint-backlog-star-reflection"></a>
### 7.2 STAR Reflection

#### 7.2.1 Situation

D6 Food Bulk was organised into five feature sprints that moved from student account access to the Product Catalogue, Shopping Cart, Bulk Ordering and Payment System. Each sprint contained a focused user story and Trello cards assigned to individual team members.

#### 7.2.2 Task

My responsibility was to work on and track the items assigned to me across Sprints 1–5. This included registration design and development, database design and integration, catalogue pricing and availability, cart design and persistence, bulk-order data and deadlines, payment-page work, gateway integration, payment history, testing, bug fixing and sprint reviews. The Shopping Cart page design was a shared team task.

#### 7.2.3 Action

I used the Trello sprint lists to keep my work linked to the relevant user story and sprint focus. For each sprint, I documented only the cards assigned to me and linked every item directly to Trello. I added one representative Trello screenshot per sprint and cross-referenced the related interface or database evidence. I retained the product-browsing test under Sprint 1 because that is where the current Trello board assigns it, rather than changing the sprint record in the portfolio.

#### 7.2.4 Result

The Sprint Backlog now provides traceability across five sprints through 21 assigned task links, five representative Trello screenshots and related portfolio evidence. It shows how my responsibilities progressed from account registration through data integration, cart and bulk-order support, and payment work. The records demonstrate task assignment and available evidence, but they do not independently confirm that every feature passed end-to-end testing or met a formal Definition of Done. I learnt that sprint reporting must accurately reflect the board while clearly separating assigned work, shared work and verified results.

<p align="right"><strong>End of Section 7 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="agile-logbook"></a>
## 8. <img src="assets/icons/agile-logbook.svg" width="24" height="24" alt="Agile Logbook icon"> Agile Logbook

### 8.1 Evidence

Each reporting period is preserved below as a complete dated record and remains available as its original Word document. The full records are collapsed to keep the portfolio readable. Select a period to expand it.

<a id="logbook-14-17-july-2026"></a>
#### 8.1.1 Logbook Period: 14–17 July 2026

- [View the original Word document in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_14-17_July_2026.docx)
- [Download the original Word document](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_14-17_July_2026.docx)

<details>
<summary><strong>Open the complete source logbook record (14–17 July)</strong></summary>

#### Agile Logbook Submission (14 - 17 July)

##### Taskboard

| Product Backlog | In Progress | Completed |
|---|---|---|
| User Story 1<br>As a student, I want affordable grocery bundles. | Validate grocery and supplier prices. | Defined student discounts and the Bulk Wallet. |
| User Story 2<br>As a student, I want to place and pay for an order easily. | Refine the ordering and payment steps. | Mapped the Place and Pay process. |
| User Story 3<br>As a student, I want same-day residence delivery. | Confirm delivery costs and partners. | Proposed a R45 fee and same-day delivery window. |
| User Story 4<br>As a student, I want safe and traceable collection. | Clarify the Block Agent responsibilities. | Defined verified orders and safe handovers. |

##### Walkthrough

| No. | Question | Response |
|---:|---|---|
| 1 | What do we need to do to advance this piece of<br>work? | Validate prices, delivery costs and student demand. |
| 2 | Is anyone working on anything that is not on<br>the board? | No. All team activities were added to the board. |
| 3 | What do we need to finish as a team? | Finalise the slides and allocate presentation sections. |
| 4 | Are there any bottlenecks or blockers to the flow of work? | Limited time and unconfirmed supplier and delivery costs. |

##### Logbook

###### Date: 13 July 2026 - outside reporting period

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Monday | 1 | What did I complete since the last standup? | Updated the user stories on Trello. |
|  | 2 | What am I planning to complete between now and the next standup? | Add days on the sprint logs. |
|  | 3 | What are my impediments (or risks or problems)? | Not applicable. |

###### Date: 14 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Tuesday | 1 | What did I complete since the last standup? | Reviewed the student problem, target market and value proposition. |
|  | 2 | What am I planning to complete between now and the next standup? | Prepare the business idea and Microsoft Teams presentation. |
|  | 3 | What are my impediments (or risks or problems)? | Supplier prices and delivery costs were not confirmed. |

###### Date: 15 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Wednesday | 1 | What did I complete since the last standup? | Presented the D6 Food Bulk business idea as a team on Microsoft Teams. |
|  | 2 | What am I planning to complete between now and the next standup? | Use the presentation discussion to improve the ordering and delivery process. |
|  | 3 | What are my impediments (or risks or problems)? | No problems so far. |

###### Date: 16 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Thursday | 1 | What did I complete since the last standup? | Mapped Place and Pay, Pool and Fulfil, and Deliver and Collect. |
|  | 2 | What am I planning to complete between now and the next standup? | Review the slides and improve the Block Agent section. |
|  | 3 | What are my impediments (or risks or problems)? | No risks. |

###### Date: 17 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Friday | 1 | What did I complete since the last standup? | Not Applicable |
|  | 2 | What am I planning to complete between now and the next standup? | Not Applicable |
|  | 3 | What are my impediments (or risks or problems)? | Not Applicable |

##### Sprint Review

###### Progress made

Between 14 and 17 July, the project progressed from a general grocery delivery idea into a more structured business concept. The team identified the primary users, clarified the problems being addressed and developed a proposed process for placing, combining, fulfilling and delivering orders.

The sprint also produced clear features such as student discounts, same-day delivery, the Bulk Wallet, residence collection points, Block Agents and traceable order handovers.

###### Challenges experienced

One of the main challenges was limiting the scope of the project. The team generated several ideas, but not all of them could be researched or developed during one sprint. Another challenge was making decisions without confirmed supplier and transport information. The team had to distinguish between confirmed project decisions and assumptions that still require validation.

Coordinating tasks and ensuring that every activity appeared on the taskboard was also an area that required improvement.

###### Areas for improvement

In future sprints, the team should:

- Break large activities into smaller tasks.
- Assign an owner and deadline to every task.
- Update the task board immediately when work begins or ends.
- Define clear acceptance criteria for each user story.
- Validate prices and customer needs before finalising business decisions.
- Conduct shorter and more focused stand-up meetings.
- Record important decisions immediately.
- Avoid adding new features before completing the agreed sprint tasks.

###### What I learnt

I learnt that Agile working is not only about completing tasks quickly. It also requires visibility, regular communication, prioritisation and continuous improvement.

The taskboard helped the team understand what was planned, what was being worked on and what had been completed. The stand-up questions made it easier to identify blockers before they caused major delays. I also learnt the importance of developing a solution from the user’s perspective. Writing user stories helped us connect each proposed feature to a real student need. The sprint demonstrated that a business concept becomes clearer when it is developed incrementally, reviewed regularly and adjusted using team feedback.

</details>

<a id="logbook-21-24-july-2026"></a>
#### 8.1.2 Logbook Period: 21–24 July 2026

- [View the original Word document in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_21-24_July_2026.docx)
- [Download the original Word document](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_21-24_July_2026.docx)

<details>
<summary><strong>Open the complete source logbook record (21–24 July)</strong></summary>

#### Agile Logbook Submission (21 July - 24 July)

##### Taskboard

| Product Backlog | In Progress | Completed |
|---|---|---|
| User Story 1<br>As a student, I want to customize my order. | Bulk bundles identified on the feature. | Defined student discounts and the Bulk Wallet. |
| User Story 2<br>As a student, I want to place and pay for an order easily. | Refine the ordering and payment steps. | Mapped the Place and Pay process. |
| User Story 3<br>As a student, I want same-day residence delivery. | Confirm delivery costs and partners. | Proposed a R45 fee and same-day delivery window. |
| User Story 4<br>As a student, I want to ask for refund if items are not in good conditions. | Clarify the Block Agent responsibilities. | Defined verified orders and safe handovers. |

##### Walkthrough

| No. | Question | Response |
|---:|---|---|
| 1 | What do we need to do to advance this piece of<br>work? | Validate prices, delivery costs and student demand. |
| 2 | Is anyone working on anything that is not on<br>the board? | No. All team activities were added to the board. |
| 3 | What do we need to finish as a team? | Finalise the slides and allocate presentation sections. |
| 4 | Are there any bottlenecks or blockers to the flow of work? | Limited time and unconfirmed supplier and delivery costs. |

##### Logbook

###### Date: 20 July 2026 - outside reporting period

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Monday | 1 | What did I complete since the last standup? | Not applicable. |
|  | 2 | What am I planning to complete between now and the next standup? | Not applicable. |
|  | 3 | What are my impediments (or risks or problems)? | Not applicable. |

###### Date: 21 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Tuesday | 1 | What did I complete since the last standup? | Reviewed the student problem, target market and value proposition. |
|  | 2 | What am I planning to complete between now and the next standup? | Prepare the business idea and Microsoft Teams presentation. |
|  | 3 | What are my impediments (or risks or problems)? | Supplier prices and delivery costs were not confirmed. |

###### Date: 22 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Wednesday | 1 | What did I complete since the last standup? | Presented the D6 Food Bulk business idea as a team on Microsoft Teams. |
|  | 2 | What am I planning to complete between now and the next standup? | Use the presentation discussion to improve the ordering and delivery process. |
|  | 3 | What are my impediments (or risks or problems)? | No problems so far. |

###### Date: 23 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Thursday | 1 | What did I complete since the last standup? | Mapped Place and Pay, Pool and Fulfil, and Deliver and Collect. |
|  | 2 | What am I planning to complete between now and the next standup? | Review the slides and improve the Block Agent section. |
|  | 3 | What are my impediments (or risks or problems)? | No risks. |

###### Date: 24 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Friday | 1 | What did I complete since the last standup? | Comparing design tools to use for our presentation |
|  | 2 | What am I planning to complete between now and the next standup? | Complete the presentation |
|  | 3 | What are my impediments (or risks or problems)? | Not Applicable |

##### Sprint Review

###### Challenges experienced

One of the main challenges was limiting the scope of the project. The team generated several ideas, but not all of them could be researched or developed during one sprint. Another challenge was making decisions without confirmed supplier and transport information. The team had to distinguish between confirmed project decisions and assumptions that still require validation.

Coordinating tasks and ensuring that every activity appeared on the taskboard was also an area that required improvement.

###### Areas for improvement

In future sprints, the team should:

- Break large activities into smaller tasks.
- Assign an owner and deadline to every task.
- Update the task board immediately when work begins or ends.
- Define clear acceptance criteria for each user story.
- Validate prices and customer needs before finalising business decisions.
- Conduct shorter and more focused stand-up meetings.
- Record important decisions immediately.
- Avoid adding new features before completing the agreed sprint tasks.

###### What I learnt

I learnt that Agile working is not only about completing tasks quickly. It also requires visibility, regular communication, prioritisation and continuous improvement.

The taskboard helped the team understand what was planned, what was being worked on and what had been completed. The stand-up questions made it easier to identify blockers before they caused major delays. I also learnt the importance of developing a solution from the user’s perspective. Writing user stories helped us connect each proposed feature to a real student need. The sprint demonstrated that a business concept becomes clearer when it is developed incrementally, reviewed regularly and adjusted using team feedback.

</details>

<a id="logbook-28-31-july-2026"></a>
#### 8.1.3 Logbook Period: 28–31 July 2026

- [View the original Word document in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_28-31_July_2026.docx)
- [Download the original Word document](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_28-31_July_2026.docx)

<details>
<summary><strong>Open the complete source logbook record (28–31 July)</strong></summary>

#### Agile Logbook Submission (28 - 31 July)

##### Taskboard

| Product Backlog | In Progress | Completed |
|---|---|---|
| User Story 1<br>As a student, I want to customize my order. | Bulk bundles identified on the feature. | Defined student discounts and the Bulk Wallet. |
| User Story 2<br>As a student, I want to place and pay for an order easily. | Refine the ordering and payment steps. | Mapped the Place and Pay process. |
| User Story 3<br>As a student, I want same-day residence delivery. | Confirm delivery costs and partners. | Proposed a R45 fee and same-day delivery window. |
| User Story 4<br>As a student, I want to ask for refund if items are not in good conditions. | Clarify the Block Agent responsibilities. | Defined verified orders and safe handovers. |

##### Walkthrough

| No. | Question | Response |
|---:|---|---|
| 1 | What do we need to do to advance this piece of<br>work? | Validate prices, delivery costs and student demand. |
| 2 | Is anyone working on anything that is not on<br>the board? | No. All team activities were added to the board. |
| 3 | What do we need to finish as a team? | Finalise the slides and allocate presentation sections. |
| 4 | Are there any bottlenecks or blockers to the flow of work? | Limited time and unconfirmed supplier and delivery costs. |

##### Logbook

###### Date: 27 July 2026 - outside reporting period

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Monday | 1 | What did I complete since the last standup? | Not applicable. |
|  | 2 | What am I planning to complete between now and the next standup? | Not applicable. |
|  | 3 | What are my impediments (or risks or problems)? | Not applicable. |

###### Date: 28 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Tuesday | 1 | What did I complete since the last standup? | Reviewed the student problem, target market and value proposition. |
|  | 2 | What am I planning to complete between now and the next standup? | Prepare the business model and Microsoft Teams presentation. |
|  | 3 | What are my impediments (or risks or problems)? | No risks. |

###### Date: 29 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Wednesday | 1 | What did I complete since the last standup? | Presented the D6 Food Bulk business idea as a team on Microsoft Teams. |
|  | 2 | What am I planning to complete between now and the next standup? | Use the presentation discussion to improve the ordering and delivery process. |
|  | 3 | What are my impediments (or risks or problems)? | No problems so far. |

###### Date: 30 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Thursday | 1 | What did I complete since the last standup? | Started coding using html. |
|  | 2 | What am I planning to complete between now and the next standup? | Code the frontend of our website |
|  | 3 | What are my impediments (or risks or problems)? | No risks. |

###### Date: 31 July 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Friday | 1 | What did I complete since the last standup? | Researched about hosting platforms |
|  | 2 | What am I planning to complete between now and the next standup? | Deploy our platform on a hosting platform |
|  | 3 | What are my impediments (or risks or problems)? | Not Applicable |

##### Sprint Review

###### Progress made

Between 28 and 31 July, the project progressed from a general grocery delivery idea into a more structured business concept. The team identified the primary users, clarified the problems being addressed and developed a proposed process for placing, combining, fulfilling and delivering orders.

The sprint also produced clear features such as student discounts, same-day delivery, the Bulk Wallet, residence collection points, Block Agents and traceable order handovers.

###### Challenges experienced

One of the main challenges was limiting the scope of the project. The team generated several ideas, but not all of them could be researched or developed during one sprint. Another challenge was making decisions without confirmed supplier and transport information. The team had to distinguish between confirmed project decisions and assumptions that still require validation.

Coordinating tasks and ensuring that every activity appeared on the taskboard was also an area that required improvement.

###### Areas for improvement

In future sprints, the team should:

- Break large activities into smaller tasks.
- Assign an owner and deadline to every task.
- Update the task board immediately when work begins or ends.
- Define clear acceptance criteria for each user story.
- Validate prices and customer needs before finalising business decisions.
- Conduct shorter and more focused stand-up meetings.
- Record important decisions immediately.
- Avoid adding new features before completing the agreed sprint tasks.

###### What I learnt

I learnt that Agile working is not only about completing tasks quickly. It also requires visibility, regular communication, prioritisation and continuous improvement.

The taskboard helped the team understand what was planned, what was being worked on and what had been completed. The stand-up questions made it easier to identify blockers before they caused major delays. I also learnt the importance of developing a solution from the user’s perspective. Writing user stories helped us connect each proposed feature to a real student need. The sprint demonstrated that a business concept becomes clearer when it is developed incrementally, reviewed regularly and adjusted using team feedback.

</details>

<a id="logbook-4-7-august-2026"></a>
#### 8.1.4 Logbook Period: 4–7 August 2026

- [View the original Word document in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_04-07_August_2026.docx)
- [Download the original Word document](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_04-07_August_2026.docx)

<details>
<summary><strong>Open the complete source logbook record (4–7 August)</strong></summary>

#### Agile Logbook Submission (4 - 7 August)

##### Taskboard

| Product Backlog | In Progress | Completed |
|---|---|---|
| User Story 1<br>As a student, I want to customize my order. | Bulk bundles identified on the feature. | Defined student discounts and the Bulk Wallet. |
| User Story 2<br>As a student, I want to place and pay for an order easily. | Refine the ordering and payment steps. | Mapped the Place and Pay process. |
| User Story 3<br>As a student, I want same-day residence delivery. | Confirm delivery costs and partners. | Proposed a R45 fee and same-day delivery window. |
| User Story 4<br>As a student, I want to ask for refund if items are not in good conditions. | Clarify the Block Agent responsibilities. | Defined verified orders and safe handovers. |

##### Walkthrough

| No. | Question | Response |
|---:|---|---|
| 1 | What do we need to do to advance this piece of<br>work? | Validate prices, delivery costs and student demand. |
| 2 | Is anyone working on anything that is not on<br>the board? | No. All team activities were added to the board. |
| 3 | What do we need to finish as a team? | Finalise the slides and allocate presentation sections. |
| 4 | Are there any bottlenecks or blockers to the flow of work? | Limited time and unconfirmed supplier and delivery costs. |

##### Logbook

###### Date: 3 August 2026 - outside reporting period

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Monday | 1 | What did I complete since the last standup? | Not applicable. |
|  | 2 | What am I planning to complete between now and the next standup? | Not applicable. |
|  | 3 | What are my impediments (or risks or problems)? | Not applicable. |

###### Date: 04 August 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Tuesday | 1 | What did I complete since the last standup? | Reviewed the student problem, target market and value proposition. |
|  | 2 | What am I planning to complete between now and the next standup? | Prepare the business model and Microsoft Teams presentation. |
|  | 3 | What are my impediments (or risks or problems)? | No risks. |

###### Date: 05 August 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Wednesday | 1 | What did I complete since the last standup? | Presented the D6 Food Bulk business idea as a team on Microsoft Teams. |
|  | 2 | What am I planning to complete between now and the next standup? | Use the presentation discussion to improve the ordering and delivery process. |
|  | 3 | What are my impediments (or risks or problems)? | No problems so far. |

###### Date: 06 August 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Thursday | 1 | What did I complete since the last standup? | Started coding using html. |
|  | 2 | What am I planning to complete between now and the next standup? | Code the frontend of our website |
|  | 3 | What are my impediments (or risks or problems)? | No risks. |

###### Date: 07 August 2026

| Day | No. | Stand-up question | Response |
|---|---:|---|---|
| Friday | 1 | What did I complete since the last standup? | Researched about hosting platforms |
|  | 2 | What am I planning to complete between now and the next standup? | Deploy our platform on a hosting platform |
|  | 3 | What are my impediments (or risks or problems)? | Not Applicable |

##### Sprint Review

###### Progress made

Between 04 and 07 August, the project progressed from a general grocery delivery idea into a more structured business concept. The team identified the primary users, clarified the problems being addressed and developed a proposed process for placing, combining, fulfilling and delivering orders.

The sprint also produced clear features such as student discounts, same-day delivery, the Bulk Wallet, residence collection points, Block Agents and traceable order handovers.

###### Challenges experienced

One of the main challenges was limiting the scope of the project. The team generated several ideas, but not all of them could be researched or developed during one sprint. Another challenge was making decisions without confirmed supplier and transport information. The team had to distinguish between confirmed project decisions and assumptions that still require validation.

Coordinating tasks and ensuring that every activity appeared on the taskboard was also an area that required improvement.

###### Areas for improvement

In future sprints, the team should:

- Break large activities into smaller tasks.
- Assign an owner and deadline to every task.
- Update the task board immediately when work begins or ends.
- Define clear acceptance criteria for each user story.
- Validate prices and customer needs before finalising business decisions.
- Conduct shorter and more focused stand-up meetings.
- Record important decisions immediately.
- Avoid adding new features before completing the agreed sprint tasks.

###### What I learnt

I learnt that Agile working is not only about completing tasks quickly. It also requires visibility, regular communication, prioritisation and continuous improvement.

The taskboard helped the team understand what was planned, what was being worked on and what had been completed. The stand-up questions made it easier to identify blockers before they caused major delays. I also learnt the importance of developing a solution from the user’s perspective. Writing user stories helped us connect each proposed feature to a real student need. The sprint demonstrated that a business concept becomes clearer when it is developed incrementally, reviewed regularly and adjusted using team feedback.

</details>

<a id="agile-logbook-star-reflection"></a>
### 8.2 STAR Reflection

#### 8.2.1 Situation

Between 14 July and 7 August 2026, the D6 Food Bulk concept developed through four recorded reporting periods. The team refined the student grocery problem, business idea and service process while managing limited sprint time and uncertainty about supplier prices, transport costs and delivery partners.

#### 8.2.2 Task

My responsibility was to record my daily progress, planned work and impediments while contributing to concept refinement, Trello updates, presentations, service-process mapping, initial frontend work and hosting research. The logbook needed to make both progress and unresolved risks visible.

#### 8.2.3 Action

I recorded updating user stories on Trello on 13 July before the first reporting period. Across the July entries, I reviewed the student problem, target market and value proposition, prepared and presented the business idea with the team on Microsoft Teams, and mapped the **Place and Pay**, **Pool and Fulfil**, and **Deliver and Collect** processes. The later July and August entries record that I started coding in HTML and researched hosting platforms. I also documented blockers, including scope pressure, limited time and unconfirmed supplier and transport costs, rather than presenting those assumptions as final decisions.

#### 8.2.4 Result

The four online logbooks and their original Word documents provide a traceable record from concept refinement and process mapping to initial frontend work and deployment research. They also identify improvements for future work, including smaller tasks, clearer owners and deadlines, earlier acceptance criteria, focused stand-ups and immediate taskboard updates. The records do not show a completed deployment or confirm the proposed pricing and delivery assumptions. I learnt that an Agile logbook is most useful when it records evidence, uncertainty and lessons honestly instead of only presenting positive progress.

<p align="right"><strong>End of Section 8 · <a href="#top">⬆ Back to top</a></strong></p>

---

<a id="evidence-limits-original-documents"></a>
## 9. Evidence Limits and Original Documents

### 9.1 Evidence Limits

This portfolio distinguishes documented activity from verified outcomes:

- Interface screenshots show the pages and controls that were presented; they do not prove that every feature passed functional, security, integration or acceptance testing.
- Trello cards and screenshots show planning, assignment and recorded status; they do not independently prove that each task met the charter's Definition of Done.
- The TiDB query screenshot shows available product records and table fields; it does not provide catalogue loading-time measurements, formal acceptance-test results or a detailed bug report.
- The sprint records include tasks for testing, bug fixing, payment-gateway integration and reviews, but the available evidence does not independently confirm successful end-to-end tests, secure payment processing or completion of every assigned feature.
- The live-application link and technology descriptions do not prove that every frontend, backend or supporting service was deployed successfully.
- The logbooks record plans to research and use hosting. They do not show a completed deployment.
- Supplier prices, grocery availability, student demand, the proposed R45 delivery fee, same-day delivery, transport partners, Block Agent responsibilities and other delivery or collection arrangements remain proposals or assumptions unless separately validated.
- The dated logbook taskboards and sprint reviews are preserved as recorded. Labels such as “Completed,” “No risks,” or “No problems” describe those dated entries and should not be read as independent verification of later outcomes.

### 9.2 Original Documents

- **Agile Team Charter:** [Open in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Fagile-team-charter%2Fagile_team_charter.docx) · [Download DOCX](assets/agile-team-charter/agile_team_charter.docx)
- **Agile Logbook, 14–17 July 2026:** [Open in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_14-17_July_2026.docx) · [Download DOCX](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_14-17_July_2026.docx)
- **Agile Logbook, 21–24 July 2026:** [Open in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_21-24_July_2026.docx) · [Download DOCX](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_21-24_July_2026.docx)
- **Agile Logbook, 28–31 July 2026:** [Open in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_28-31_July_2026.docx) · [Download DOCX](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_28-31_July_2026.docx)
- **Agile Logbook, 4–7 August 2026:** [Open in Microsoft Office for the web](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fngwanatiyani%2Fngwanatiyani%2Fmain%2Fassets%2Flogbooks%2F231266731_Tiyani_Ngwana_Agile_Logbook_04-07_August_2026.docx) · [Download DOCX](assets/logbooks/231266731_Tiyani_Ngwana_Agile_Logbook_04-07_August_2026.docx)

<p align="right"><strong>End of Section 9 · <a href="#top">⬆ Back to top</a></strong></p>
