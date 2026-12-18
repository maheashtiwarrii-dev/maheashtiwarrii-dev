# AI Strategy — Talent Marketplace Solution

The data analytics and AI strategy of the **Talent Marketplace Solution**, an AI-powered talent marketplace for a professional community of members, partner companies, mentors and trainers, with a Contingent Worker Solution (hire to pay). It is one tab of the project plan (CPMAI), rebuilt every morning from what has been built; status as of 18 Dec 2026.

It follows a nine-step framework: data analytics strategy, its four pillars, AI strategy, key technologies, use cases, initiatives, business cases, prioritising and delivering the projects, and change management. Every part is filled for the solution.

[← Back to the profile](README.md)

## Strategy map

**I. Data Analytics Strategy:** Summary of the Corporate & Business Strategy · Current & Target Data Analytics Maturity Levels · Data Analytics Vision, Mission & Values · Strategic Objectives and KPIs to reach our Vision · Team & Budget · Guiding Principles

**II. 4 Pillars to reach our Strategic Objectives**

| Data Management & Infrastructure | Data Governance & Compliance | Analytics Tools & Techniques | Data-driven Organization |
|---|---|---|---|
| 1. Data sources and acquisition | 1. How data governance enables an organization to become data-driven | 1. Data visualization tools and techniques | 1. Characteristics of a data-driven organization |
| 2. Data storage and processing solutions | 2. Data governance framework | 2. Statistical analysis tools and techniques | 2. Building a data-driven culture |
| 3. Data integration, transformation & ETL processes | 3. Data privacy and security | 3. Machine learning tools and techniques | 3. Developing data skills and capabilities |
| 4. Data quality & cleansing | 4. Data compliance management | 4. Big data tools and techniques | 4. Creating a user-friendly data infrastructure |
| 5. Data infrastructure scalability & performance | 5. Data ethics and responsible use | 5. Data preparation tools and techniques | 5. Fostering experimentation and innovation |
| 6. Emerging technologies in data management and infrastructure | 6. Implementing data governance and compliance | 6. Analytics tools selection matrix | 6. Case study |
| 7. Successful implementations | 7. Emerging trends and innovations |  |  |
|  | 8. Charter template |  |  |

**I. AI Strategy:** Summary of the Corporate & Business Strategy · AI Essentials · Current & Target AI Maturity Levels · AI Vision, Mission & Values · Strategic Objectives and KPIs to reach our Vision · AI Team & Budget · AI Guiding Principles

**II. Key Technologies to enable our AI Strategy:** AI data center · Machine Learning · Deep Learning · Generative AI, Chatbots, NLP & Prompt Engineering · Artificial General Intelligence (AGI) · Cloud Computing

## A. DATA ANALYTICS STRATEGY

### A1. Summary of the Corporate & Business Strategy

Vision: "To be the trusted home of a professional community, where members reconnect, re-engage, return to work through a Talent Marketplace of verified partners, and serve themselves."

Business strategy — Two products on one platform: the Talent Marketplace (members, partners, jobs, learning, mentoring, events) and the Contingent Worker Solution (hire to pay for members who take contract and gig work); built on free services; replicable for another customer. — Kick off

| Goal | What it means | Measure | Target | What data and AI give it |
|---|---|---|---|---|
| Reconnect | Members find and reach former colleagues quickly | Searches to find a colleague; average profile completion | <= 2 searches; >= 90% complete | Faceted search, profile completeness, skills taxonomy |
| Re-engage | Members return regularly because the network gives them something | Monthly return visits; event registrations per event | Target set at the S14 pilot | Recommendations, companions, event and return-visit analytics |
| Re-hire (Talent Marketplace) | Verified partners hire experienced members through the solution | Jobs posted by verified partners; applications per job | Every partner posts within 2 weeks | Matching, ranking, skills advisor, job-board agent |
| Self-serve | Members and partners help themselves without e-mail back-and-forth | Self-serve resolution rate | >= 70% resolved without staff | Ask assistant, helpdesk analytics, self-service dashboards |

### A2. Current & Target Data Analytics Maturity Levels

| Dimension | Now | Target | Evidence now | How the gap closes |
|---|---|---|---|---|
| Data management & infrastructure | 3 | 4 | One database per environment, schema under Liquibase, the plan loaded every morning. | Nightly data-quality checks on profiles and skills; a catalogue of the data schema. |
| Data governance & compliance | 3 | 4 | Admin-only views, member privacy choices, a DPIA gate per AI option, decision records. | Named owners and stewards per subject (the charter); a yearly privacy review. |
| Analytics tools & techniques | 3 | 4 | KPI Dashboard and the interactive project dashboard with EVM, PERT and EMV; skills dashboard; vector matching. | Forecasts from pilot data: member return, partner hiring, skills demand. |
| Data-driven organization | 2 | 4 | The Steering Committee reads the MSR monthly; goal KPIs wait for the S14 pilot baseline. | Decide from the dashboards each month; goal KPIs month on month after the pilot. |
| Data skills and literacy | 2 | 3 | Admins and Engagement Directors use the dashboards; UAT by role. | Dashboard guides and Touchpoints sessions for admins, partners and coaches. |

*Levels: 1 Ad hoc  •  2 Reporting  •  3 Dashboards and KPIs  •  4 Predictive  •  5 Prescriptive and automated.  Now 2.6 on average, target 3.8.*

### A3. Data Analytics Vision, Mission & Values

Vision — Every decision - for members, partners, workers and the project - is made from trusted, current data.

Mission — Collect only the data the solution needs, keep it right and private, and turn it into dashboards, recommendations and KPIs that members, partners and the Steering Committee use every week.

Values — Privacy first  •  One source of truth  •  Traceable  •  Frugal  •  Useful before clever

### A4. Strategic Objectives and KPIs to reach our Vision

| Objective |   | KPI | Target | Now | Status | Project objective |
|---|---|---|---|---|---|---|
| DA-1 | Every plan and dashboard figure regenerated from the build | Days the plan is rebuilt | Every day at 07:30 | Daily plan update running | Delivered | PO-3: Build the full scope as a tested, working application |
| DA-2 | The four goal KPIs measured month on month | Goal KPIs with a baseline | 4 of 4 after the S14 pilot | Baseline at the S14 pilot | Pilot | PO-4: Members find and reconnect with colleagues |
| DA-3 | Profiles complete enough to match well | Average profile completion | >= 90% | Measured in the pilot | Pilot | PO-4: Members find and reconnect with colleagues |
| DA-4 | A dashboard for each audience | Members, partners, admins, Steering Committee | 4 of 4 | Skills dashboard, KPI Dashboard, the interactive project dashboard, MSR | Delivered | PO-3: Build the full scope as a tested, working application |
| DA-5 | Data kept right and private | Privacy incidents; automated tests on every deployment | 0 incidents; all tests pass | 0 incidents; 262 tests | Delivered | PO-6: Trust: privacy, accessibility and brand gates pass first time |

### A5. Team & Budget

| Role | Data and analytics responsibility | In the plan |
|---|---|---|
| Executive Sponsor | Sets the vision; decides funding and any paid service. | CXO Governance |
| Product Owner | Data owner: KPI definitions, dashboard priorities, the pilot measures. | RACI Matrix |
| Forward-deployed engineer (Solution Architect) | Data and AI architect: schema, packages, pipelines, matching. | Project Roles |
| DBA | Custodian: database, backups, access, performance. | Environment Plan |
| Platform Admins | Data stewards for membership, partners and content; supervise the agents. | HR Operating Model |
| Privacy & Compliance Board | Privacy, DPIA annexes, retention. | Gate Checklist |
| APEX AI delivery agent | Writes the SQL, PL/SQL and generators with the engineer; keeps the plan in step. | Continuous Development |

| Budget line | Amount | Basis |
|---|---|---|
| Project budget (incl. 20% contingency) | 366.3 pd | Effort in person-days, no money rate (internal contract). |
| Estimate at completion | 123.1 pd | BAC / CPI (CPI 2.48). |
| Run cost of data and AI on production | 0 | Always Free database, APEX, ORDS and in-database AI. |
| Initiatives (section E) | 40 pd | Estimates; each approved on its own business case after the pilot. |
| Benefit-cost ratio (expected) | 1.4 over 3 years | Project Budget, expected scenario. |

### A6. Guiding Principles

| Principle | What it means |
|---|---|
| Members own their data | They choose what partners see; career status and job-search intent stay private. |
| One source of truth | One database per environment; every plan figure regenerated from the build, never typed. |
| Every figure traceable | Each number links to the tab or decision it comes from. |
| Collect only what is needed | No data without a use; no former-employer HR documents. |
| Free and frugal | Production on free services; a paid service only by a CXO decision. |
| Useful before clever | A dashboard or model stays only if people use it; measured in the pilot. |

## B. THE 4 PILLARS TO REACH OUR STRATEGIC OBJECTIVES

### Data Management & Infrastructure

| Item | How it is done | Where | Status |
|---|---|---|---|
| 1. Data sources and acquisition | Members enter their own data (sign-up, profile, LinkedIn PDF, CV); partners register and post jobs; the job-board agent reads employer career pages each month; events, time, absence and expenses come from the workers who use them. | My Profile; Company registrations; Jobs | Delivered |
| 2. Data storage and processing solutions | One Oracle Autonomous AI Database per environment on OCI Always Free; the the data schema schema owns the data and the app reads it through synonyms; PL/SQL packages do the processing next to the data. | Environment Plan | Live |
| 3. Data integration, transformation & ETL processes | Schema changes as Liquibase changeSets; packages transform in the database; the plan generators read the workbook, decision records and Kanban and load the dashboards on dev and production every morning; the HCM integration is a recorded decision. | CI-CD Pipeline; the integration tracker | Delivered |
| 4. Data quality & cleansing | Skills Nexus finds duplicate, stale and unused skills; the completeness meter and the Profile Completion Agent close profile gaps; membership approval checks the application is complete; automated tests on every deployment. | Skills Dashboard; My Profile | Delivered |
| 5. Data infrastructure scalability & performance | Sized for the community within Always Free limits; heavy page logic moved into packages; vector indexes for matching; a paid shape only by a CXO decision. | Environment Plan | Within free limits |
| 6. Emerging technologies in data management and infrastructure | Vector search in Oracle AI Database 26ai for skills, profiles and roles; APEXLang source (APEX 26.2 conversion when it is live); generative AI tried on dev only. | Scope | Delivered |
| 7. Successful implementations | Skills matching on production; the Project Plan rebuilt from the build every morning; the interactive Project Dashboard; the Contingent Worker Solution hire to pay. | Interactive project dashboard; Continuous Development | Delivered |

### Data Governance & Compliance

| Item | How it is done | Where | Status |
|---|---|---|---|
| 1. How data governance enables an organization to become data-driven | Members share more when they trust the solution with it, which makes matching better; every figure has an owner and a source tab, so the Steering Committee decides from it. | CXO Governance | Delivered |
| 2. Data governance framework | The Steering Committee owns data decisions; the Privacy & Compliance Board, Design Authority and Product / Content Council each govern their area; the Product Owner owns the KPIs, Platform Admins are the data stewards, the DBA the custodian (charter below). | CXO Governance; RACI Matrix | Delivered |
| 3. Data privacy and security | Career status and job-search intent stay private and members choose what partners see; admin views open only to admins; secrets never in the repository; personal e-mail set outside the public code. | My Profile > Privacy | Delivered |
| 4. Data compliance management | A DPIA annex per AI option before production; WCAG 2.2 AA; no brokering of former-employer HR documents; curated, never copied, articles; the brand check in CI. | Gate Checklist | Delivered |
| 5. Data ethics and responsible use | Responsible AI controls: opt-in, answers from the solution's data only, a daily cap per member, usage reported to admins; no member data sent to a free-tier AI service. | Administration > AI assistant | Delivered |
| 6. Implementing data governance and compliance | Gates G-AI and G-CF on the Gate Checklist; every change a decision record traced to its commit; the audit log records who did what. | Gate Checklist; Continuous Development | Delivered |
| 7. Emerging trends and innovations | The EU AI Act treats AI in hiring as high risk and India's DPDP Act 2023 asks for consent and purpose limits: the solution keeps a person on every hiring decision and asks members before using their data. | Risk Profile | Delivered |
| 8. Charter template | The data governance charter below: purpose, scope, owner, stewards, custodian, policies, decision rights, measures and review. | This tab, section B | Delivered |

### Analytics Tools & Techniques

| Item | How it is done | Where | Status |
|---|---|---|---|
| 1. Data visualization tools and techniques | APEX charts on the Project Dashboard (the interactive project dashboard), KPI Dashboard and skills dashboard; native charts in this workbook; the PMO views with action titles. | Interactive project dashboard; Project Dashboard | Delivered |
| 2. Statistical analysis tools and techniques | Earned value (SPI, CPI, EAC), PERT, expected monetary value of risks and the benefit-cost ratio, in SQL analytic functions and the Python plan generators. | Project Budget; MSR | Delivered |
| 3. Machine learning tools and techniques | Vector embeddings and similarity, ranking on four signals with the reason on each card, Intelligent Matching in the Skills Center. | My Profile > Skills Center | Delivered |
| 4. Big data tools and techniques | Not needed at this size: the Autonomous AI Database holds all of it. Revisit only if events or activity reach millions of rows a month. | - | Not needed |
| 5. Data preparation tools and techniques | SQL views (admin-only), PL/SQL packages, and the plan generators that read the workbook, decisions and Kanban. | ReadMe | Delivered |
| 6. Analytics tools selection matrix | The matrix below: cost, fit, skills and whether the data stays in the solution. | This tab, section B | Delivered |

### Data-driven Organization

| Item | How it is done | Where | Status |
|---|---|---|---|
| 1. Characteristics of a data-driven organization | Decisions taken from live figures: the MSR each month, the WSR each week, the Project Dashboard any day; every decision recorded with its reason. | MSR; WSR; the interactive project dashboard | Delivered |
| 2. Building a data-driven culture | The Steering Committee reads the dashboards before deciding; the Kanban is open to the team; Touchpoints bring members and partners in. | Kanban Board; Change & Adoption | Delivered |
| 3. Developing data skills and capabilities | Platform Admins and Engagement Directors learn the dashboards in UAT by role; short guides for partners and coaches. | UAT Plan | Delivered |
| 4. Creating a user-friendly data infrastructure | Ask assistant answers plain questions; dashboards inside the portal; every plan tab as a web page with an Excel download. | Project pages in the app | Delivered |
| 5. Fostering experimentation and innovation | Dev is the sandbox: generative AI, new agents and dashboards are tried there first and reach production only by a decision; the S14 pilot measures what works. | Environment Plan | Delivered |
| 6. Case study | The project plan as data: tasks, decisions, tests and UAT rebuilt every morning into this workbook and the interactive project dashboard, so status reports are never typed by hand. | Project Dashboard; the interactive project dashboard | Delivered |

| Data governance charter |   |
|---|---|
| Purpose | Trusted, private and current data so members, partners and the Steering Committee can act on it. |
| Scope | All data: members, partners, jobs, events, learning, contingent workers, the plan; dev and production. |
| Owner | Product Owner (accountable for the KPIs and data definitions); Executive Sponsor for escalations. |
| Stewards | Platform Admins (membership, partners, content); Engagement Directors (projects and contingent workers). |
| Custodian | The DBA and the forward-deployed engineer (database, backups, access, deployments). |
| Policies | Member privacy, responsible AI, no former-employer HR documents, curated content, free services on production. |
| Decision rights | New data use or AI option: Steering Committee after the Privacy & Compliance Board (DPIA). |
| Measures | 0 privacy incidents; profiles >= 90% complete; every figure regenerated daily; every AI option with a DPIA. |
| Review | Monthly at the Steering Committee with the MSR; the charter itself each year. |

| Analytics tools selection matrix | Used for | Cost | Data stays in the solution | Skills in the team | Decision |
|---|---|---|---|---|---|
| APEX charts and SQL | Dashboards inside the portal | Free | Yes | Yes | Chosen |
| Excel workbook with native charts | The Project Plan and its reports | Free | Yes (repository) | Yes | Chosen |
| Python plan generators | Rebuild the plan from the build | Free | Yes | Yes | Chosen |
| Vector search in the database | Matching and recommendations | Free | Yes | Yes | Chosen |
| Oracle Machine Learning in the database | Forecasts after the pilot (initiatives IN-2, IN-3) | Free with the database | Yes | To learn | Next |
| Paid BI services | Enterprise reporting | Paid | Copies data out | Partly | Not chosen |

## C. AI STRATEGY

### C1. Summary of the Corporate & Business Strategy

| Goal | What it means | AI that serves it | Status |
|---|---|---|---|
| Reconnect | Members find and reach former colleagues quickly | Faceted search; vector similarity of people and skills | Delivered |
| Re-engage | Members return regularly because the network gives them something | Day 1-5 companions; recommended learning, mentors and events | Delivered |
| Re-hire (Talent Marketplace) | Verified partners hire experienced members through the solution | Matching, Discover jobs, Skills Advisor, the job-board agent; Contingent Worker rules | Delivered |
| Self-serve | Members and partners help themselves without e-mail back-and-forth | Ask assistant on every page; Profile Completion Agent; HR Helpdesk Agent on dev | Delivered |

### C2. AI Essentials

| Term | What it is | In the solution |
|---|---|---|
| Artificial intelligence | Software that does tasks that need judgement: understand, rank, recommend, answer. | Matching, recommendations, Ask assistant, the agents. |
| Machine learning | Models that learn patterns from data instead of fixed rules. | Ranking on four signals; forecasts next (IN-2, IN-3). |
| Deep learning and embeddings | Neural networks; an embedding turns text into numbers so similar meanings sit close together. | Skills, profiles and roles as vectors in the database. |
| Generative AI and prompts | Models that write text; the prompt is the instruction and context given to them. | Dev only (OCI Generative AI, Gemini); production words answers itself. |
| Retrieval (RAG) | The model answers only from documents retrieved for the question. | Ask assistant answers from the solution's data only. |
| AI agent | AI that takes steps towards a goal within limits, with a person supervising. | 12 agents and rule sets in the HR Operating Model. |
| Human in the loop | A person approves, changes or rejects what the AI proposes. | Every hiring, approval and AI-on-production decision. |
| DPIA | Data protection impact assessment done before personal data is used in a new way. | One annex per AI option (gate G-AI). |

### C3. Current & Target AI Maturity Levels

| Dimension | Now | Target | Evidence now | How the gap closes |
|---|---|---|---|---|
| AI strategy and leadership | 3 | 4 | The Steering Committee decides each AI option; this AI strategy sets vision and priorities. | Quarterly review of maturity and the ranked initiatives. |
| Data for AI | 3 | 4 | Skills taxonomy, profiles and roles embedded as vectors; members opt in. | Fuller profiles (>= 90%) and pilot outcomes to learn from. |
| Technology and platforms | 3 | 4 | In-database AI on Oracle AI Database 26ai; rules engines; scheduled agents; generative AI on dev. | A production AI option after its DPIA annex, on free services. |
| Use cases in production | 3 | 4 | Matching, recommendations, skills advisors, Ask assistant and the Day 1-5 companions are live. | The ranked initiatives (section E) delivered in waves after the pilot. |
| Governance and responsible AI | 3 | 4 | Responsible AI controls; every agent supervised with an autonomy level. | DPIA annex per option; yearly review against the EU AI Act and India's DPDP Act. |
| Skills and culture | 2 | 3 | The engineer builds with an AI delivery agent; admins supervise the agents. | Agent supervisors trained; members told how AI helps them and how to opt out. |

*Levels: 1 Aware  •  2 Active  •  3 Operational  •  4 Systemic  •  5 Transformational.  Now 2.8 on average, target 3.8.*

### C4. AI Vision, Mission & Values

Vision — AI that helps every member find the next right person, role or skill - with people always deciding.

Mission — Put useful, explainable AI in front of members, partners and workers on free services, each agent supervised by a named person and each AI option switched on only after its DPIA.

Values — People decide  •  Private by design  •  Explainable  •  Frugal  •  Measured by use

### C5. Strategic Objectives and KPIs to reach our Vision

| Objective |   | KPI | Target | Now | Status | Project objective |
|---|---|---|---|---|---|---|
| AI-1 | AI use cases live and in use | AI features and agents delivered | All 25 | 25 delivered; 22 on production | Delivered | PO-3: Build the full scope as a tested, working application |
| AI-2 | Every agent supervised | Agents with a named supervisor and escalation route | 100% | 12 of 12 | Delivered | PO-6: Trust: privacy, accessibility and brand gates pass first time |
| AI-3 | Responsible AI | AI options on production without a DPIA annex | 0 | 0; generative AI on dev only | Delivered | PO-6: Trust: privacy, accessibility and brand gates pass first time |
| AI-4 | Matching that leads to work | Applications from recommended roles | Target set at the S14 pilot | Measured in the pilot | Pilot | PO-5: Verified partners use the Talent Marketplace |
| AI-5 | Self-serve through Ask assistant | Questions answered without staff | >= 70% | Baseline at the S14 pilot | Pilot | PO-6: Trust: privacy, accessibility and brand gates pass first time |
| AI-6 | AI maturity up one level | Average of the six AI maturity dimensions | 3.8 | 2.8 | Delivered | - |

### C6. AI Team & Budget

| Role | AI responsibility | In the plan |
|---|---|---|
| Executive Sponsor and Steering Committee | Own the AI strategy; approve each initiative and each AI option on production. | CXO Governance |
| Product Owner | AI product owner: use cases, adoption and the pilot measures. | Success Plan |
| Forward-deployed engineer | AI architect: matching, embeddings, agents and their limits. | Project Roles |
| Platform Admins and Engagement Directors | Agent supervisors: review, override and escalate. | HR Operating Model |
| Privacy & Compliance Board | DPIA annex per AI option; responsible AI controls. | Gate Checklist |
| APEX AI delivery agent (Claude Code) | Builds with the engineer; never switches on an AI option. | Continuous Development |

| Budget line | Amount | Basis |
|---|---|---|
| AI on production | 0 | In-database AI and rules on free services; no paid AI service. |
| AI experiments on dev | 0 | Free tiers on dev only, never with member data. |
| AI build effort | Within the project budget | 366.3 pd in all; AI decisions delivered as part of the plan. |
| AI initiatives (section E) | 40 pd | Approved one by one on their business case (section F). |

### C7. AI Guiding Principles

| Principle | What it means |
|---|---|
| People decide | AI proposes or acts within limits; a person decides every hire, approval and escalation. |
| Opt-in and private | Members opt in; answers come from the solution's data only; no member data to a free-tier AI service. |
| Explainable | Each recommendation shows its reason; rule-based highlights say why. |
| DPIA before production | Each AI option passes its DPIA annex before it reaches production. |
| Supervised agents | Every agent has a named supervisor, an autonomy level and an escalation route. |
| Free services on production | No paid AI service on production; generative AI stays on dev until a decision. |
| No third-party brand or HR data | Its own words and look; no former-employer HR documents brokered. |

## D. KEY TECHNOLOGIES TO ENABLE OUR AI STRATEGY

| Technology | What it is | How it is used now | Next step | Limits | Status |
|---|---|---|---|---|---|
| AI data center | The compute and storage that run AI models. | The solution runs none of its own: Oracle Cloud regions host the Autonomous AI Database and its in-database AI. | No step: rent, never build. | Always Free limits. | Live (cloud) |
| Machine Learning | Models that learn from data. | Ranking on four signals, smart matching and similar opportunities. | Forecasts in the database after the pilot (IN-2, IN-3). | Needs pilot data and a DPIA for personal data. | Delivered |
| Deep Learning | Neural networks, including the models that make embeddings. | Embeddings of skills, profiles and roles drive vector similarity; no models are trained in-house. | An embedding model loaded into the database. | Members opt in. | Delivered |
| Generative AI, Chatbots, NLP & Prompt Engineering | Models that read and write language. | Ask assistant on every page (its own wording on production); OCI Generative AI agents and Gemini on dev; the AI delivery agent writes code from prompts. | Ask assistant with retrieval on production after its DPIA (IN-1). | Free services only; DPIA annex; no member data to free tiers. | Delivered |
| Artificial General Intelligence (AGI) | AI that matches people across most tasks; not available. | Not used. | The Steering Committee reviews developments once a year. | Agents stay within their autonomy levels whatever the model. | Watch only |
| Cloud Computing | Rented infrastructure and services. | OCI Always Free: Autonomous AI Database, APEX and ORDS for dev and production; GitHub for code and the plan. | APEX 26.2 when it is live. | Free services only on production. | Live |

## E. USE CASES IN DATA ANALYTICS AND AI (25 BUILT) AND POTENTIAL INITIATIVES (8)

| Use case | Area | Who it serves | Where | Runs on | Status |
|---|---|---|---|---|---|
| Skills Nexus, Skills Advisor and Skills Center | Skills intelligence | Members, partners, Platform Admins | My Profile > Skills Center; Skills Dashboard; Opportunity | Dev and production | Delivered |
| Job, competency and skill architecture | Skills intelligence | Members, Platform Admins | My Profile > Skills Center; Skills Dashboard | Dev and production | Delivered |
| Smart matching | AI talent matching | Members, partners | Talent Opportunity Marketplace | Dev and production | Delivered |
| Recommended opportunities | AI talent matching | Members | My Profile > Recommended opportunities | Dev and production | Delivered |
| Discover jobs | AI talent matching | Members | My Profile > Discover jobs | Dev and production | Delivered |
| Recommended learning | AI talent matching | Members | My Profile > Recommended learning | Dev and production | Delivered |
| Recommended mentors | AI talent matching | Members | My Profile > Mentors | Dev and production | Delivered |
| Similar opportunities | AI talent matching | Members | Opportunity page | Dev and production | Delivered |
| Suggested members | AI talent matching | Partners, role posters | Opportunity page (role managers) | Dev and production | Delivered |
| In-database AI (vector embeddings) | AI talent matching | Members, partners | Behind the matching features | Dev; production on free services | Delivered |
| Your skills vs this role | Skills advisor | Members | Every gig or role | Dev and production | Delivered |
| Skills advisor for members | Skills advisor | Members | My Profile > Skills Center | Dev and production | Delivered |
| Skills advisor for postings | Skills advisor | Partners, role posters | Post an opportunity; Company needs | Dev and production | Delivered |
| Skills advisor for learning | Skills advisor | Trainers, Platform Admins | Training form; Skills dashboard | Dev and production | Delivered |
| Skills dashboard | Skills advisor | Platform Admins, partners | Skills dashboard | Dev and production | Delivered |
| Responsible AI controls | Responsible AI | Platform Admins, members | Administration > AI assistant | Dev and production | Delivered |
| Ask assistant agent | AI agent | Members | Every page (Ask assistant button) | Dev and production | Delivered |
| Day 1: Welcome Buddy | AI agent | New members | Companion panel on every page | Dev and production | Delivered |
| Day 2: Success Coach | AI agent | New members | Companion panel | Dev and production | Delivered |
| Day 3: Community Connector | AI agent | New members | Companion panel | Dev and production | Delivered |
| Day 4: Profile Completion Agent | AI agent | New members | Companion panel; notifications | Dev and production | Delivered |
| Day 5: Coaching Prep Agent | AI agent | Members, coaches | Companion panel; coach 1:1 prep | Dev and production | Delivered |
| Monthly job-board agent | AI agent | Members, partners | Jobs; candidate ranking | Scheduled on the admin PC | Delivered |
| Agents on OCI Generative AI | AI agent | Members | Ask assistant | Dev only | Delivered |
| APEX AI delivery agent | AI agent | Delivery team | Repository, plan and deployments | Development | Delivered |

| Rank | Potential initiative | Goal | Value (1-5) | Feasibility (1-5) | Score | Technology | Wave |
|---|---|---|---|---|---|---|---|
| 1 | IN-3 Skills demand forecast from partner jobs and needs | Re-hire | 4 | 4 | 16 | Machine Learning | Wave 1 (after the pilot) |
| 2 | IN-8 Partner fit score on applications with its reasons | Re-hire | 4 | 4 | 16 | Machine Learning (vectors) | Wave 1 (after the pilot) |
| 3 | IN-1 Ask assistant answers with retrieval from the solution's knowledge on production | Self-serve | 5 | 3 | 15 | Generative AI | Wave 1 (after the pilot) |
| 4 | IN-5 Event and community recommendations | Re-engage | 3 | 5 | 15 | Machine Learning | Wave 1 (after the pilot) |
| 5 | IN-2 Member return forecast: who may lapse, with in-database machine learning | Re-engage | 4 | 3 | 12 | Machine Learning | Wave 2 |
| 6 | IN-4 CV and LinkedIn PDF reading into profile fields | Reconnect | 4 | 3 | 12 | Deep Learning / NLP | Wave 2 |
| 7 | IN-6 Mentor match score with its reasons | Re-engage | 3 | 4 | 12 | Machine Learning (vectors) | Wave 2 |
| 8 | IN-7 Expense and time anomalies beyond the rules | Re-hire (Contingent Worker) | 3 | 3 | 9 | Machine Learning | Backlog |

*Score = value x feasibility. Wave 1 from 15, wave 2 from 12. The Steering Committee confirms the ranking after the S14 pilot.*

## F. BUSINESS CASES AND FINANCIAL MODELS

The platform: 711 active members x 1 hour saved a year = 89 pd of benefit a year against 147 pd in year 1 (build and support); benefit-cost ratio 0.6 in year 1 and 1.4 over 3 years (Project Budget, expected scenario). Break-even at 0.73 hours a member a year.

| Scenario | Hours saved a member a year | Benefit a year (pd) | Cost year 1 (pd) | BCR year 1 | BCR 3 years |
|---|---|---|---|---|---|
| Conservative | 0.5 | 44.4 | 147.1 | 0.3 | 0.68 |
| Expected | 1.0 | 88.9 | 147.1 | 0.6 | 1.37 |
| Optimistic | 2.0 | 177.8 | 147.1 | 1.21 | 2.73 |

| Initiative | Effort (pd) | Support 3 years (pd) | Benefit a year (pd) | BCR 3 years | Before it starts |
|---|---|---|---|---|---|
| IN-1 Ask assistant answers with retrieval from the solution's knowledge on production | 8 | 6 | 20 | 4.3 | DPIA annex; a free service |
| IN-2 Member return forecast: who may lapse, with in-database machine learning | 6 | 6 | 8 | 2.0 | Pilot data; DPIA annex |
| IN-3 Skills demand forecast from partner jobs and needs | 5 | 6 | 6 | 1.6 | None (no personal data) |
| IN-4 CV and LinkedIn PDF reading into profile fields | 6 | 6 | 15 | 3.8 | DPIA annex; member consent |
| IN-5 Event and community recommendations | 3 | 6 | 4 | 1.3 | Opt-in exists |
| IN-6 Mentor match score with its reasons | 3 | 6 | 4 | 1.3 | Opt-in exists |
| IN-7 Expense and time anomalies beyond the rules | 5 | 6 | 5 | 1.4 | DPIA annex |
| IN-8 Partner fit score on applications with its reasons | 4 | 6 | 10 | 3.0 | Member consent exists |

*Initiative figures are estimates: effort from similar decisions already delivered; benefit as staff and member time saved. Each is confirmed with pilot data before its go decision.*

## G. PRIORITIZE, PLAN AND IMPLEMENT

| Part | How it is done | Plan tab |
|---|---|---|
| Project prioritization | Value x feasibility ranks the initiatives (section E); the Kanban orders work by MoSCoW priority. | Board Tasks |
| Business roadmap | The route to go-live (gate 8.0), the S14 pilot and handover; initiatives in waves after the pilot. | Lifecycle Roadmap |
| Governance | The Steering Committee decides each initiative; the Privacy & Compliance Board signs its DPIA annex (gate G-AI). | CXO Governance |
| Dashboards | The interactive Project Dashboard (the interactive project dashboard) with the PMO views; the KPI Dashboard for the goal KPIs. | Project Dashboard |
| Project implementation: agile, design thinking and traditional | Agile: Kanban in two-week sprints with continuous delivery; design thinking: journeys and UAT by role with real members; traditional: CPMAI phases and gates. | Sprint Roadmap |
| Continuous improvement | Quality gates and automated tests on every deployment; the plan rebuilt every morning. | CI-CD Pipeline |
| Post program / projects evaluation and lessons learnt | A review at handover (S15) and after each initiative: benefits against the business case, what to keep and what to change, recorded as decisions. | Best Practices |

## H. CHANGE MANAGEMENT, INTERNAL COMMUNICATION AND STAKEHOLDER ENGAGEMENT

| Part | How it is done | Plan tab |
|---|---|---|
| Change management strategy | Connect, Collaborate, Communicate and Celebrate, with ADKAR for each group: members, partners, coaches, admins and workers. | Change & Adoption |
| Change management plans | For each AI feature: who it affects, what changes for them, training, and how they opt out. | Change & Adoption |
| Implementation, tracking and progress management | ADKAR status, UAT by role and pilot measures tracked on the Kanban and in the WSR. | WSR |
| Effective communication | The WSR weekly and MSR monthly; Touchpoints sessions; notifications in the portal; each stakeholder group engaged by influence and interest. | Stakeholder Map |

## I. THE AI STRATEGY IN THE HR OPERATING MODEL

| Layer | What the AI strategy asks of the layer | Sections |
|---|---|---|
| 05 Strategic Layer | Sets the data and AI vision, funds the ranked initiatives and reviews AI maturity every quarter. | A, C, E, F |
| 04 Governance & Control | Applies the guiding principles: DPIA annex per option, responsible AI controls, the data governance charter, a person on every hiring decision. | A6, B, C7 |
| 03 Agentic Delivery CoE | Builds the agents and analytics on the six key technologies and keeps the data pillars running. | B, D |
| 02 Delivery & Operations | Leads adoption of each AI feature: change, communication and stakeholder engagement; measures use in the pilot. | G, H |
| 01 Execution Layer | Agents act within their autonomy levels; people supervise, escalate and improve. | C, HR Operating Model B |

**See:** HR Operating Model · CXO Governance · Gate Checklist · Risk Profile
