# Share-k Product and Business Guide

> Status: strategic analysis, not an approved product contract. Recommendations in
> this document should be validated with paying customers before they are promoted
> into canonical product policy.

Date: 2026-08-09
Workspace reviewed: frontend, backend, AI service, shared product documentation

Companion evidence report:
[Share-k market and monetization research](./sharek-market-research-2026-08-09.md)

## Executive decision

Share-k should not launch as a broad marketplace and should not try to earn its
first revenue from individual contributors.

The best initial business is a service-assisted B2B2C product for organizations
that run structured developer contribution programs: universities, bootcamps,
developer communities, corporate developer-relations teams, open-source program
offices, and funded foundations.

The buyer pays Share-k to run a program that ends in completed, reviewed,
evidence-backed contributions. Maintainers and contributors use the product. The
initial promise is:

> Run a real open-source contribution program and produce credible completion
> records without managing the process in spreadsheets, chat groups, and manual
> GitHub checks.

This wedge is better than a public marketplace at the current stage because:

1. A program customer can bring projects, maintainers, and contributors at the
   same time, reducing the cold-start problem.
2. Organizations have a clearer budget and stronger willingness to pay than
   students, junior contributors, or volunteer maintainers.
3. Share-k's existing workflows already cover much of the program journey:
   profiles, selected GitHub evidence, projects, Contribution Requests,
   Applications, owner decisions, advisory fit, materials, Proposals, and
   Notifications.
4. The resulting completed-contribution record is a concrete program outcome,
   not an engagement metric.
5. The Arabic/English experience can provide a defensible regional entry point,
   while the evidence model remains useful internationally.

The immediate business objective is not scale. It is to close and successfully
deliver three paid pilots, renew at least two, and learn which workflow creates
enough value to support a repeatable subscription.

## 1. What the product really is

### 1.1 Current product thesis

Share-k turns real repository evidence and completed contribution work into
human-reviewed, evidence-backed records, then uses those records to help people
find and complete suitable open-source work.

The current product direction correctly defines Share-k as trusted growth
infrastructure rather than a job board. AI is advisory. Project owners retain
selection and review authority. The unit of value is a completed contribution,
not an Application, click, Message, badge, or ranking.

Relevant product sources:

- [Product direction](../product/product-direction.md)
- [Decision log](../product/governance/decision-log.md)
- [Current domain language](../CONTEXT.md)
- [Contributor and owner journeys](../product/user-journeys.md)

### 1.2 Jobs to be done

#### Contributor

When I want credible experience, help me find a suitable piece of real work,
complete it with clear expectations, and preserve evidence that another person
reviewed the result.

#### Project owner or maintainer

When I need help on an open-source project, help me define scoped work, understand
applicants without relying on unsupported claims, choose a contributor, and move
the work to a reviewed outcome without adding excessive screening effort.

#### Program manager

When I run a cohort or contribution initiative, help me coordinate projects,
maintainers, participants, decisions, completion evidence, and outcome reporting
without manually reconciling GitHub, spreadsheets, forms, email, and chat.

#### Employer or sponsor, later

When I evaluate the outcome of a program or a contributor's record, let me inspect
who reviewed the work, what evidence supports it, and what remains uncertain.

### 1.3 Strongest value propositions

| User | Current pain | Share-k outcome | Economic value |
|---|---|---|---|
| Program manager | Fragmented cohort operations and weak outcome proof | One contribution workflow and auditable outcome report | Fewer administration hours; stronger program reporting |
| Maintainer | Unclear contributor fit and review overload | Structured requirements, evidence context, and explicit decisions | Less screening and coordination time |
| Contributor | Hard entry into open source and weak proof of work | Suitable work plus durable reviewed evidence | Credible experience and clearer next steps |
| Sponsor | Unclear impact of funded programs | Verified completed-contribution reporting | Defensible impact reporting |

### 1.4 The long-term category

The long-term category is a **contribution trust network**. The near-term product
category should be easier to buy: **open-source contribution program software**.

Do not initially sell “AI matching,” “a developer marketplace,” or “verified
skills” as isolated products. Those phrases either sound generic, imply risky AI
authority, or place Share-k in direct competition with much larger marketplaces.
Sell an operational outcome: more scoped contributions reach reviewed completion,
and each result becomes credible evidence.

## 2. Market evidence and what it does not prove

The market is large enough to investigate. GitHub reported more than 180 million
developers, 395 million public/open-source repositories, and 1.12 billion public
contributions in 2025. It also reported a record 255,000 first-time contributors
in March 2025. These figures show a large and growing ecosystem, not a Share-k
revenue forecast. [GitHub Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)

Onboarding and maintainer capacity are real problems. GitHub reported that only
5.5% of public repositories had contributor guides and only 2% had Codes of
Conduct, while GitHub separately describes growing contribution volume without a
corresponding reduction in maintainer review cost. [GitHub Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/),
[GitHub maintainer discussion](https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/)

Linux Foundation research reported insufficient time, lack of compensation, and
difficulty understanding contribution processes among major participation
barriers. That supports Share-k's problem framing, but it still does not prove
that volunteer maintainers will pay for a SaaS subscription.
[Linux Foundation 2024 Global Spotlight](https://www.linuxfoundation.org/hubfs/Reports/2024GlobalSpotlight_120624.pdf?hsLang=en)

There is a plausible regional wedge. GitHub reported 3.4 million new developer
accounts across Africa and the Middle East during 2024–2025; earlier country data
showed strong account growth in Egypt, Morocco, and the UAE. Egypt's ITIDA also
reported that software-development roles represented more than 58% of roughly
3,200 technology vacancies it analyzed. These are demand and ecosystem signals,
not proof that Arabic localization alone is a moat.
[GitHub Octoverse 2024](https://github.blog/news-insights/octoverse/octoverse-2024/),
[ITIDA](https://itida.gov.eg/English/PressReleases/Pages/ITIDA-Highlights-Software-Development-as-Most-In-Demand-in-Egypt-ICT-Job-Market.aspx)

Organizations already fund structured open-source participation, although those
budgets do not automatically belong to Share-k. Outreachy currently describes an
$8,000–$10,000 sustainable community requirement per intern, while LFX uses
PPP-adjusted stipends from a $6,000 base with a $3,000 minimum and $6,600
maximum. These are useful buyer-budget anchors for sponsored programs, not a
Share-k pricing entitlement.
[Outreachy community guide](https://www.outreachy.org/docs/community/),
[LFX mentorship stipends](https://docs.linuxfoundation.org/lfx/mentorship/mentee-stipends)

### Evidence versus inference

| Statement | Status |
|---|---|
| Open-source participation and first-time contribution activity are large | Supported by primary ecosystem data |
| Maintainer time and contribution-process clarity are meaningful problems | Supported by primary research |
| The Middle East and Africa developer ecosystem is growing | Supported by GitHub account-growth data |
| Institutions will pay Share-k to manage contribution programs | Unproven business hypothesis |
| Verified contribution records improve hiring or career outcomes | Unproven outcome hypothesis |
| AI assessment reduces owner review time without reducing trust | Unproven product hypothesis |
| Arabic-first delivery materially improves activation and completion | Unproven regional hypothesis |

The next phase must prove the last four with customer behavior and payment, not
additional documentation.

## 3. Competitive position

### 3.1 Competitive map

| Alternative | What it does well | Gap Share-k can target | Strategic response |
|---|---|---|---|
| GitHub Issues, Pull Requests, Discussions, Sponsors | Repository workflow, code review, identity, funding | No opinionated cross-project contribution program or portable owner-reviewed contribution record | Integrate deeply; never recreate repository hosting or PR review |
| Algora | GitHub bounties, contributor payments, contracts, compliance, OSS-informed talent matching | Focuses on paid work and hiring rather than a learning/program journey and human-reviewed evidence record | Treat as a possible reward/payment partner; do not race to rebuild payouts |
| Open Collective | Community funding, fiscal hosting, transparent budgets and expenses | Does not manage applicant fit, assignment, completion, or contributor evidence | Complement rather than compete |
| Upwork | Mature discovery, contracting, payments, protection, dispute handling, and reputation | Freelance-marketplace incentives and generic work history rather than open-source growth infrastructure | Avoid bidding, ranking, and generic hiring-marketplace behavior |
| Good-first-issue directories and community spreadsheets | Cheap discovery and simple onboarding | No selection, collaboration, delivery review, or durable evidence | Use as acquisition channels and substitute baseline |
| Manual cohort operations | Flexible, familiar, and effectively free software | High coordination cost, weak auditability, fragmented outcome reporting | The primary competitor for the first sale |

Official pricing/business-model benchmarks show why payments should not be the
first wedge. GitHub Sponsors charges up to 6% on organization sponsorships;
Open Collective fiscal hosts commonly charge 4–10%; Upwork may charge clients up
to 7.99% and freelancers 0–15% per contract; Algora advertises GitHub bounties,
payments in 120 countries, compliance, and 100% receipt by contributors while
selling payment and hiring services to companies. These providers already carry
significant payment, compliance, and marketplace infrastructure.
[GitHub Sponsors fees](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes),
[Open Collective pricing](https://documentation.opencollective.com/why-open-collective/pricing),
[Upwork client fee](https://support.upwork.com/hc/en-us/articles/4660220468499-What-is-the-Client-Marketplace-Fee),
[Upwork freelancer fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee),
[Algora pricing](https://algora.io/pricing/)

### 3.2 Differentiation that can become defensible

Share-k's moat is not the LLM. Models, prompts, matching, and generated summaries
can be copied.

Potential defensibility comes from:

1. A structured evidence graph connecting Requirement, authorized source,
   Application, Owner Decision, Assignment, Delivery, review, and final record.
2. Repeated verified outcomes that improve task definition and future fit context.
3. Trustworthy privacy controls for selected public and private repository
   evidence.
4. Institutional and community distribution relationships.
5. A high-quality Arabic/English contribution workflow and regional operating
   knowledge.
6. Reliable operational benchmarks: what kinds of requests get accepted,
   completed, and reviewed without turning people into global rankings.

No meaningful moat exists until Share-k has trusted completed outcomes and
repeat distribution. Code volume and feature breadth are not a moat.

### 3.3 Brand risk

“Sharek” is a common transliteration of “participate” and is already used by an
Egyptian government participation application, Sharek 2030. This does not prove a
trademark conflict, but it creates searchability and confusion risk in the
initial market. Complete a formal trademark, company-name, domain, social-handle,
and app-store screen before investing heavily in the brand. Consider retaining
Share-k with a distinctive descriptor or choosing a more protectable name.
[Egyptian government reference](https://sis.gov.eg/en/media-center/news/planning-ministry-to-launch-sharek-application-on-egypts-development-projects/)

## 4. Product assessment from the current workspace

### 4.1 What is already strong

- The product has unusually clear trust and privacy principles.
- AI fit is explicitly advisory, evidence-citing, uncertainty-aware, and
  decision-neutral.
- GitHub identity is separated from explicit repository-evidence authorization.
- Project and Contribution Request workflows are structured rather than generic.
- Applications now go directly to human owner review.
- Material analysis produces private drafts and requires explicit adoption.
- Contribution Proposals preserve authorship and attribution.
- The backend implements a substantial core: auth, GitHub App installation,
  selected-repository skill generation, admin skill review, Projects,
  Contribution Requests, Applications, owner decisions, Assignments, advisory
  fit, Materials, Proposals, and a growing durable Notification system.
- The Arabic landing experience communicates the evidence-first position well.

### 4.2 The largest product gap

The product promises “complete meaningful work and build a credible record,” but
the delivery-review and reputation loop is not implemented end to end. The
database contains planned entities and the frontend contains presentation states,
but the backend delivery-review module remains a placeholder and reputation is
only partial.

This is not one missing feature among many. It is the proof of the main value
proposition. Until the loop works, Share-k can create projects, applications,
decisions, and Assignments but cannot reliably create the durable outcome it
sells.

Relevant implementation sources:

- [Backend module tracker](../../server/docs/module-development-tracker.md)
- [Delivery review module](../../server/src/modules/delivery-reviews/README.md)
- [Reputation module](../../server/src/modules/reputation/README.md)
- [Delivery and reputation product scope](../product/sprints/sprint-5-delivery-reputation-guidance.md)

### 4.3 Commercially important inconsistencies

1. The contributor subscription UI still displays a daily quota, even though
   DEC-031 removed contributor Application limits. This will confuse pricing
   research and should be corrected before user testing.
   [Current subscription UI](../../client/src/modules/settings/components/subscription-settings-section.tsx)
2. Optional rewards are entered and publicly displayed, but Share-k does not
   process, escrow, verify, or settle payment. The UI needs an explicit statement
   that a displayed reward is owner-declared and not held or guaranteed by
   Share-k. Paid pilots should use separate written agreements and invoicing.
3. The existing Bronze/Silver/Gold owner limits were inherited from an early PRD
   and have not been validated as willingness-to-pay drivers.
4. No product analytics implementation was found. The team cannot learn whether
   users activate, where they drop, or what creates a completed contribution.
5. Production file handling is not ready for commercial private-data promises:
   the development configuration uses local material storage and a stub malware
   scanner. Production object storage, real scanning, backups, incident handling,
   deletion verification, and operational monitoring are required before a paid
   private-material pilot.
6. The active roadmap is expanding into chat, attachments, calls, presence, Web
   Push, and retention rules before the core contribution-completion loop has
   proven demand. Basic Assignment communication is useful; an internal calling
   product is not yet a revenue prerequisite.
7. Discussion surfaces exist in the frontend even though the canonical product
   contract defers general discussions. Hide non-contractual surfaces from the
   commercial beta to avoid looking like an unfinished project-management suite.

### 4.4 Product maturity judgment

| Area | Judgment | Commercial implication |
|---|---|---|
| Problem framing | Strong | Ready for customer discovery |
| Contributor onboarding and evidence | Substantial beta foundation | Testable with controlled cohorts |
| Owner project/request/application flow | Substantial beta foundation | Testable with curated maintainers |
| Completed-contribution record | Incomplete | Blocks delivery of the central promise |
| Organization/cohort administration | Missing | Can be handled manually for the first pilots |
| Analytics | Missing | Blocks disciplined learning |
| Payments | Deliberately absent | Use manual invoicing; do not promise escrow |
| Production security/operations | Not commercially complete | Use low-risk public repositories first |
| Marketplace liquidity | Unproven | Do not launch an open marketplace yet |
| Pricing and willingness to pay | Unproven | Sell paid pilots before building billing |

## 5. Recommended beachhead

### 5.1 Primary ideal customer profile

Start with one of these organizations, preferably one where the founders have a
warm path to the decision-maker:

- A university computing department running a capstone or employability program.
- A software bootcamp that needs credible project outcomes.
- A developer community running a time-boxed open-source cohort.
- A company developer-relations team running an external contribution program.
- A foundation or nonprofit funding a small group of open-source projects.

The first buyer should have:

- 25–100 participants in a defined cohort;
- at least three maintainers or mentors;
- five or more real projects or enough scoped work for 15–30 Contribution
  Requests;
- a program owner who currently reconciles outcomes manually;
- an obligation to report completion or employability outcomes;
- authority to spend at least $750–$3,000 on a pilot;
- a willingness to provide weekly feedback and a case study if successful.

### 5.2 Buyer and champion

| Role | Likely concern | Message |
|---|---|---|
| Economic buyer | Program outcome, reporting, reputation, cost | “Produce auditable contribution outcomes with less administration.” |
| Operational champion | Spreadsheets, reminders, GitHub checks | “One workflow for scope, selection, completion, and evidence.” |
| Maintainer | Low-quality Applications and time pressure | “Structured requirements and evidence context; you retain every decision.” |
| Contributor | Fairness, privacy, and useful experience | “Free access to real work and a reviewed record; no pay-to-apply.” |

### 5.3 Bad first customers

Avoid these as the initial focus:

- Individual junior developers as subscription buyers.
- Unfunded volunteer maintainers with no operating budget.
- Large enterprises requiring SSO, procurement, security audits, data residency,
  and custom integrations before they will pilot.
- Customers whose main goal is cheap freelance labor.
- Programs that cannot supply maintainers with a response/review commitment.
- Projects that expect contributors to work for a vague promise of future
  employment or an unguaranteed reward.

### 5.4 Marketplace cold-start strategy

Do not open the doors and hope both sides arrive. Launch one controlled program at
a time.

For each pilot:

1. Recruit or import 3–5 committed projects.
2. Help maintainers create 15–25 genuinely scoped Contribution Requests.
3. Require a 48-hour Application decision target and a 72-hour Delivery review
   target.
4. Bring a 25–50 person contributor cohort.
5. Run onboarding at a fixed time.
6. Manually intervene when scope, response, or evidence is unclear.
7. Finish the cohort with verified records and a program impact report.

This creates local liquidity inside the cohort before attempting network-wide
liquidity.

## 6. How Share-k should earn money

### 6.1 Revenue ladder

#### Stage 1: paid founding pilots

Sell a fixed-scope, 6–8 week pilot. Invoice outside the product. Do not wait for
in-product billing.

Suggested founding offer:

- 25–50 contributors;
- up to five projects;
- up to 25 published Contribution Requests;
- owner/maintainer onboarding;
- contributor onboarding;
- weekly program-health report;
- final verified-completion and evidence export;
- one retrospective and roadmap session;
- no custom feature development included.

Price-test three levels rather than assuming one answer:

- $750 for a very early design partner with strong access and feedback terms;
- $1,500–$3,000 for a standard founding pilot;
- $3,000–$8,000 for a sponsored company/foundation cohort with onboarding,
  operations, and reporting. Contributor stipends remain separate.

Require payment or at least a non-refundable deposit. A free pilot proves usage,
not willingness to pay.

#### Stage 2: Program subscription

After at least three pilots and two renewals, convert repeatable operations into a
subscription.

Illustrative hypothesis:

| Plan | Price hypothesis | Intended user | Included value |
|---|---:|---|---|
| Community | Free | Small public OSS maintainer | One active program/project, core Requests, Applications, delivery, and public records |
| Project Pro | $49–$99/project/month | Funded maintainer or open-core team | Multiple active Requests, structured intake, exports, bounded Advisory Fit/material-analysis allowance |
| Program | $750–$1,500/month or $7,500–$15,000/year | Bootcamp, university team, funded community | Multiple projects, roster/cohort view, mentor seats, program analytics, exports, matching/invites, bounded analysis credits |
| Organization | $15,000–$50,000/year | DevRel, OSPO, foundation | Multiple programs, organization roles, audit export, private evidence controls, priority support, SSO only when justified |

Prices are hypotheses. The value metric should be active program participants or
verified completions, with generous limits on ordinary Projects and Contribution
Requests. Charging by AI tokens or by every Application makes the product feel
extractive and disconnects price from the customer outcome.

#### Stage 3: sponsored contribution programs

For a sponsor-funded cohort, charge a program-management fee rather than taking
money from contributors.

Possible structure:

- fixed program software fee;
- fixed setup/reporting fee;
- optional 5–10% administration fee on funds only if Share-k or a regulated
  partner actually handles the corresponding compliance and payout work.

Use an established payout/fiscal-host partner before building escrow, KYC, tax
reporting, cross-border payout, refund, and dispute infrastructure. Algora, GitHub
Sponsors, or an Open Collective fiscal host may be complementary depending on
the program. Partner fit and API availability must be verified before committing
to an integration.

#### Stage 4: verification and reporting products

After Share-k has enough trusted completed records:

- branded and signed program outcome exports;
- organization impact dashboards;
- an evidence-verification API for authorized third parties;
- portable contributor records controlled by the contributor;
- benchmark reporting using aggregated, privacy-safe program data.

Do not sell raw contributor data, private repository evidence, or access to rank
people globally.

### 6.2 What not to monetize

- Do not charge contributors to apply.
- Do not restore daily Application limits.
- Do not sell priority placement of Applications.
- Do not hide basic AI explanations or uncertainty behind a paywall.
- Do not sell “verified” status without the same evidence and review standard.
- Do not run ads against contributor profiles.
- Do not sell private source data or use it for model training.
- Do not take a reward commission before Share-k provides payment protection or
  a clearly disclosed partner provides it.

### 6.3 What premium value should mean

Premium value should save the paying organization time or improve its reporting:

- cohort and program dashboards;
- bulk participant invites and roster state;
- maintainer response-SLA visibility;
- program-level completion and drop-off analysis;
- branded, auditable reports;
- bounded AI material analysis and request drafting;
- contributor discovery and invitations with evidence and uncertainty;
- organization roles and access control;
- private project/evidence support with stronger security;
- integrations and exports.

The current Bronze/Silver/Gold distinction based mainly on 10/20/30 monthly
Requests and top-5/top-10 matching is easy to copy and weakly connected to value.
Retain it only as temporary entitlement infrastructure; do not treat it as
validated pricing architecture.

## 7. Unit economics and the 70% gross-margin rule

### 7.1 Core formulas

```text
Gross profit = Revenue - direct cost of service
Gross margin = Gross profit / Revenue

Maximum direct cost at 70% gross margin = Revenue × 30%

Contribution margin = Revenue - variable direct costs
Break-even customers = Monthly fixed operating cost / contribution margin per customer

Simple SaaS LTV = Monthly ARPA × gross margin / monthly logo churn
CAC payback months = CAC / monthly gross profit per new customer
```

Do not use LTV until there is enough renewal/churn history. Before that, track
pilot acquisition cost, direct delivery hours, conversion, and renewal.

### 7.2 Cost categories to measure

- model inference for skill profiles, Advisory Fit, and material analysis;
- document extraction and embedding;
- storage, database, Redis, bandwidth, and backups;
- email and browser notification delivery;
- malware scanning;
- human skill review and trust operations;
- customer onboarding and support time;
- payment-processing cost when billing is integrated;
- direct pilot reporting labor.

Founder sales, general product development, and general administration are
operating expenses rather than per-customer COGS, but they still determine cash
break-even.

### 7.3 Illustrative Program-plan economics

This example is a planning model, not observed Share-k data.

| Item | Monthly amount |
|---|---:|
| Program revenue | $999 |
| Billing/collection allowance | $30 |
| AI and document processing | $35 |
| Allocated hosting, storage, scanning, email | $35 |
| Human verification operations | $55 |
| Direct customer support | $75 |
| Risk/overage reserve | $60 |
| Total direct cost | $290 |
| Gross profit | $709 |
| Gross margin | 71.0% |

At $999/month, total direct cost must remain below $299.70 to preserve a 70%
gross margin. If a customer regularly needs five hours of human support, the plan
is underpriced or the onboarding process is not productized.

### 7.4 Illustrative pilot economics

| Item | Amount |
|---|---:|
| Pilot price | $3,000 |
| 30 delivery/onboarding hours at $15 loaded cost | $450 |
| AI, hosting, storage, and reporting | $150 |
| Collection allowance | $90 |
| Total direct cost | $690 |
| Gross profit | $2,310 |
| Gross margin | 77% |

At a $3,000 pilot price, direct cost must stay below $900 for a 70% gross margin.
If the pilot requires custom development or substantially more concierge work, treat
that separately as paid professional services or reduce the scope.

### 7.5 Cost controls built into the product

- Trigger AI only when it changes a user decision or saves measurable time.
- Preserve the current explicit owner-request model for Advisory Fit.
- Use deterministic extraction and validation before model calls.
- Cache immutable evidence snapshots and versioned analysis results.
- Put document/page/token limits into paid entitlements.
- Batch non-urgent analysis when provider pricing makes that economical.
- Track model cost per analysis and per verified completed contribution.
- Use risk-based human review rather than repeating full review of unchanged
  evidence.
- Productize cohort onboarding with templates and group sessions.
- Keep calls and video out of the direct cost base until customers demonstrate
  that they improve completion.

### 7.6 Early financial scenarios

These are sensitivity examples, not forecasts.

| Scenario | Assumptions | First-year recognized revenue |
|---|---|---:|
| Validation | 6 pilots × $1,500; 2 customers then pay $750 for 6 months | $18,000 |
| Base | 10 pilots × $3,000; 6 customers pay $1,000 for 6 months; one $15k organization contract | $81,000 |
| Strong | 15 pilots × $5,000; 15 customers pay $1,250 for 6 months; three $30k organization contracts | $277,500 |

The useful question is not which number looks exciting. It is which assumptions
the team can prove in the next 90 days: paid-pilot close rate, pilot delivery
cost, renewal rate, average recurring price, and time to close.

## 8. Go-to-market plan

### 8.1 Founder-led sales first

Do not start with paid ads. Build a list of 30 named target programs and contact
people with responsibility for outcomes:

- ITI and similar training initiatives;
- university computing departments and career centers;
- bootcamp program directors;
- GDSC and large developer-community organizers where a sponsor exists;
- Egyptian and regional software companies with DevRel/community programs;
- foundations sponsoring public-interest software;
- maintainers already working with student cohorts.

Warm introductions are more valuable than follower counts. Ask each interviewee
for two referrals.

### 8.2 Discovery interview

Do not start by demonstrating the product. Ask about the last real program.

1. Tell me about the last contribution, capstone, or open-source cohort you ran.
2. How did projects and work get selected?
3. How did you know a participant was ready for a piece of work?
4. Where did participants get stuck or disappear?
5. How long did maintainers take to respond and review?
6. How did you prove a contribution was completed and reviewed?
7. Which tools and spreadsheets did you reconcile?
8. How many staff or mentor hours did that take?
9. What happens when completion evidence is weak?
10. Who owns the budget for improving this process?
11. What did the last program cost?
12. If a pilot removed the identified work and produced the required report,
    what budget would be realistic?
13. What must be true for you to pay a deposit this month?

Record the existing process, hours, failure rate, buyer, budget, timeline, and
exact words used. A compliment is not validation. A deposit, signed pilot, or
scheduled procurement step is validation.

### 8.3 Outreach message

> Subject: A more credible outcome for your next developer cohort
>
> We are building Share-k for programs that currently coordinate open-source
> projects through GitHub, spreadsheets, forms, and chat. It structures the path
> from scoped contribution work to owner review and a verifiable completion
> record. We are selecting three founding programs for a paid 6–8 week pilot. I
> would like to understand how your last cohort handled project scope, maintainer
> response, completion evidence, and reporting. Would you have 25 minutes next
> week?

### 8.4 Pilot proposal

The proposal should contain:

- the customer's current problem in its own language;
- participant, project, Request, and maintainer scope;
- start/end dates;
- customer responsibilities;
- Share-k responsibilities;
- data and privacy boundaries;
- success metrics;
- price and payment schedule;
- no-custom-development clause;
- support hours and channels;
- case-study permission conditional on satisfaction;
- cancellation and data-export terms.

Customer responsibilities should include a named program manager, committed
maintainers, scoped work, response targets, lawful rights to project materials,
and timely decisions. Share-k cannot manufacture program success when maintainers
do not review Applications or Deliveries.

### 8.5 Landing-page structure

Keep the contributor landing page, but add a separate program-buyer path.

1. Hero: “Run an open-source contribution program that ends in verified work.”
2. Pain: show the spreadsheet/chat/GitHub reconciliation problem.
3. Workflow: scope → apply → human decision → deliver → review → evidence.
4. Sample program report and sample contribution record.
5. Privacy and AI decision boundary.
6. Founding pilot scope and starting price or “from” price.
7. Customer proof once available.
8. Primary CTA: book a pilot call.

The current Arabic contributor message is strong, but “Add your project” is too
weak for a budget owner. It describes an action, not the economic outcome.

### 8.6 Acquisition flywheel

```text
Paid program brings projects and contributors
  -> scoped Requests create real work
  -> completed Deliveries create trusted records
  -> program publishes credible outcome report
  -> contributors share records and maintainers reuse the workflow
  -> case study wins the next program
  -> more completed evidence improves future fit context
```

The flywheel is completed contributions, not sign-ups.

## 9. Revenue-first product roadmap

### Phase 0: protect the current work

The repositories contain substantial uncommitted work, especially around durable
Notifications. Do not discard or broadly rewrite it. Finish the current coherent
Notification slice if it is close to its release gate, but gate later chat/call
slices behind commercial evidence.

### Phase 1: make the central promise real (weeks 1–4)

1. Implement Delivery submission, owner review/revision/approval, and the final
   evidence-backed contribution record.
2. Implement the minimum reputation update needed to show reviewed history;
   avoid global scores or rankings until gaming and sample-size rules are sound.
3. Add product analytics for the complete funnel.
4. Remove the stale contributor daily-quota subscription copy.
5. Add explicit reward disclosure or hide rewards in the pilot if no safe
   agreement/process exists.
6. Create a program outcome export manually or with a narrow admin report.
7. Deploy a production-like environment with backups, secrets, logging,
   monitoring, rate limits, and recovery procedures.
8. For the first pilot, use public repositories and low-sensitivity materials.

### Phase 2: run the first paid pilot (weeks 5–8)

1. Use existing Projects as program containers where possible; do not build a
   complete organization model first.
2. Add only the smallest roster/program label needed to produce the pilot report,
   or manage the mapping manually outside the product.
3. Add owner response-age and Delivery review-age visibility.
4. Instrument every transition and the reason for every failure.
5. Hold weekly office hours instead of building complex communication features.
6. Interview participants and maintainers during the workflow, not only after.

### Phase 3: productize repeated pain (weeks 9–12)

Build only patterns observed in at least two pilots:

- organization/program membership;
- bulk invitations;
- cohort dashboard;
- role-based mentor access;
- scheduled progress and impact reports;
- program templates;
- subscription billing or invoicing workflow;
- bounded material-analysis credits;
- matching and contributor invitations if they demonstrably reduce time to fill.

### Phase 4: expand after renewal evidence

- organization SSO and private-repository commitments;
- payment/fiscal-host integrations;
- signed credential exports/API;
- enterprise security and audit features;
- assignment chat if pilots need durable in-product coordination;
- calls only if customers show that external meeting tools materially block
  completion.

### Explicit stop list

Until three paid pilots are complete and two renew:

- no generic social feed;
- no global leaderboards;
- no general project-management workspace;
- no built-in video platform beyond already-finished low-cost work;
- no complex marketplace payments or escrow;
- no contributor premium subscription;
- no global AI ranking;
- no native mobile app;
- no broad employer recruiting marketplace;
- no feature justified only by “competitors have it.”

## 10. Metrics and decision gates

### 10.1 North-star metric

**Verified completed contributions per active paying program per month.**

A verified completion requires a real Assignment, submitted Delivery evidence,
owner review, final outcome, and a durable record. This metric aligns contributor,
maintainer, program, and revenue value.

### 10.2 Funnel metrics

| Stage | Metric |
|---|---|
| Program activation | Time to first Project and first three published Requests |
| Contributor activation | Percent who complete profile/evidence consent and open a suitable Request |
| Liquidity | Percent of Requests receiving at least two relevant Applications within seven days |
| Owner responsiveness | Median time from Application to Owner Decision |
| Assignment | Acceptance rate and time to accepted Assignment |
| Completion | Percent of Assignments reaching an approved Delivery |
| Review | Median Delivery review time and revision rate |
| Evidence value | Percent of completed records viewed, exported, or shared |
| Retention | Contributor second-completion rate; maintainer second-program rate |
| Commercial | Pilot close rate, pilot-to-subscription conversion, renewal, MRR/ARR |
| Economics | COGS per program, cost per verified completion, gross margin, support hours |
| Trust | disputes, reward complaints, evidence corrections, privacy incidents |

### 10.3 Initial operating thresholds

These are decision thresholds to test, not industry benchmarks:

- 70% of onboarded contributors reach an evidence-ready profile.
- 60% of published Requests receive at least two relevant Applications in seven
  days.
- median Owner Decision time is under 48 hours.
- 60% of Assignments reach approved Delivery in the pilot window.
- fewer than 10% of completed records require a material evidence correction.
- direct cost remains under 30% of pilot revenue.
- at least two of the first three paid pilots renew or expand.
- at least one buyer agrees to the standard offer without custom development.

If owner response or Assignment completion fails, do not compensate by adding
more contributors. Fix scope quality, maintainer commitment, and operating design.

### 10.4 Instrumentation events

At minimum, record:

- program_invited and program_joined;
- github_app_started, repository_selected, and evidence_ready;
- project_created and project_published;
- contribution_request_drafted and contribution_request_published;
- request_viewed and application_started/submitted;
- owner_decision_recorded;
- assignment_created;
- delivery_started/submitted/revision_requested/approved;
- contribution_record_viewed/exported/shared;
- assessment_requested/completed/unavailable/presented;
- material_analysis_started/suggestion_adopted;
- support_requested;
- subscription_proposal_sent/accepted/renewed/churned.

Never send private repository names, filenames, code, evidence excerpts, Message
content, or secret material content to a general analytics provider.

## 11. Validation experiments

| Hypothesis | Cheapest credible test | Pass signal |
|---|---|---|
| Program managers feel painful operational fragmentation | 15 interviews using last-program evidence | 10 describe recurring manual reconciliation; 5 name budget owner |
| Buyers will pay for an outcome pilot | Send a standard proposal at three price points | 3 signed pilots or paid deposits from 15 qualified opportunities |
| Maintainers will provide supply and respond | Recruit 10 maintainers before public launch | 5 publish 3+ scoped Requests and commit to response targets |
| Contributors activate around real work | Controlled 25–50 person cohort | 70% evidence-ready; 50% submit a valid Application |
| The core loop produces real outcomes | Run one 6–8 week cohort | 60% of Assignments reach approved Delivery |
| Verified records are valuable outside Share-k | Observe 15 completed contributors | 50% export/share; 5 can explain a concrete use |
| Advisory Fit saves owner time | Compare owner review with/without assessment | Lower median review time without lower owner trust rating |
| Material analysis is premium value | Concierge test with five owners | Three adopt useful suggestions; two accept a paid limit/credit |
| The program is repeatable | Deliver three pilots with the same playbook | Two renew and direct delivery hours stay within margin budget |

Kill or change a hypothesis when behavior contradicts it. Do not rescue weak
demand with more features.

## 12. Trust, legal, and operational checklist

This section is a business risk checklist, not legal advice. Obtain Egyptian and
target-market legal/accounting advice before processing money or contracting at
scale.

### Before the first paid pilot

- Incorporate or use an appropriate legal entity capable of invoicing.
- Put founder/team IP assignment and ownership in writing.
- Use a pilot agreement, privacy policy, terms, acceptable-use policy, and data
  processing terms appropriate to the customer.
- State whether work is voluntary, rewarded by the Project owner, or sponsored.
- Explain that repository licenses and Project-owner rules govern contributions.
- Do not claim ownership of contributor work or Contribution Proposals.
- State whether Share-k processes or guarantees any reward; initially it should
  clearly state that it does not.
- Define cancellation, export, retention, and deletion behavior.
- Complete a data map for GitHub identity, selected evidence, private evidence,
  materials, AI processors, analytics, and backups.
- Maintain an incident-response contact and procedure.
- Use a real malware scanner and managed storage before accepting sensitive
  documents.
- Verify AI providers do not use private content for training under the selected
  commercial terms.
- Screen the Share-k name, domains, and marks.

### Before handling contributor rewards

- Decide whether Share-k is the merchant, marketplace, agent, or only a workflow
  tool.
- Obtain advice on KYC/AML, sanctions, tax reporting, withholding, VAT, refunds,
  chargebacks, escrow, employment classification, minors, and cross-border
  payouts.
- Use segregated funds and regulated partners where required.
- Define payment milestones and dispute evidence.
- Show the gross reward, fees, expected net amount, payer, currency, and payout
  timing before an Application.
- Never display “guaranteed” unless funds and rules make that statement true.

## 13. Team and operating cadence

### Minimum early roles

- Founder/GM: customer interviews, sales, pricing, pilot delivery, partnerships.
- Product/engineering lead: complete core loop, analytics, reliability, cost
  measurement.
- Trust operations owner: evidence review, disputes, privacy, and review quality.
- Design/customer research owner: Arabic/English usability and workflow research.

One person may hold multiple roles. Do not hire a sales team before the founder
can repeatedly close the standard offer.

### Weekly cadence

| Day | Activity |
|---|---|
| Sunday | Review funnel, stuck Assignments, support, security, and direct costs |
| Monday–Tuesday | Customer interviews and pilot operations |
| Wednesday | Ship the smallest change tied to an observed blocker |
| Thursday | Sales follow-up, pricing proposals, case-study capture |
| End of week | Decide continue/change/stop for each experiment |

Every feature proposal should answer:

1. Which paying customer's observed problem does it solve?
2. Which metric should change?
3. What is the cheapest non-code test?
4. How much direct cost does it add?
5. Does it strengthen the completed-contribution loop?

## 14. Ninety-day execution plan

### Days 1–14: sell the problem before more scope

- Choose “contribution program software” as the working beachhead.
- Prepare a one-page pilot offer and a program-buyer landing page.
- Build a list of 30 named accounts and 60 contacts.
- Conduct 15 buyer interviews, 10 maintainer interviews, and 15 contributor
  interviews.
- Ask for deposits at $750, $1,500, and $3,000 pilot variants.
- Define the smallest delivery/review/evidence completion contract.
- Add privacy-safe funnel instrumentation.
- Remove or hide stale quota, unsupported reward, discussion, and nonessential
  premium surfaces from the pilot environment.

### Days 15–30: become pilot-ready

- Complete the Delivery → review → record loop.
- Create five example Projects and at least 15 high-quality Contribution
  Requests.
- Create the manual program report template.
- Set up production-like deployment, backups, logging, alerting, and support.
- Run an internal dogfood cohort from Application through approved record.
- Sign two paid design partners; collect a deposit before custom requests.

### Days 31–60: deliver the first cohort

- Onboard maintainers before contributors.
- Run one group contributor onboarding.
- Monitor response and review aging daily.
- Hold weekly office hours.
- Interview at least five contributors and three maintainers during the cohort.
- Measure direct support and verification minutes.
- Send the buyer a weekly outcome report, not a feature report.

### Days 61–90: prove repeatability

- Finish and export verified completion records.
- Deliver the final buyer impact report.
- Ask for renewal before the retrospective ends.
- Publish one permissioned case study with concrete before/after metrics.
- Close three additional pilots using the same scope.
- Decide whether organization/roster functionality is repeated enough to build.
- Set the first recurring price from observed value and delivery cost.
- Stop or postpone features that did not affect activation, completion, renewal,
  trust, or gross margin.

## 15. Decisions the founders should make now

1. Approve or reject the initial ICP: structured developer contribution
   programs.
2. Name the first 30 target customers and identify the warmest five paths.
3. Set the founding pilot scope, support limit, and three price tests.
4. Decide that contributors remain free through the validation phase.
5. Make the completed-contribution record the P0 product milestone.
6. Decide whether to hide rewards or add explicit no-guarantee disclosure for the
   pilot.
7. Gate post-notification chat/call work behind pilot evidence.
8. Choose a privacy-safe analytics approach.
9. Complete brand/name screening.
10. Define the numerical conditions for continuing, changing, or stopping the
    current business thesis after 90 days.

## Final recommendation

Share-k has a thoughtful product contract and a credible differentiated idea,
but it is at risk of becoming too broad before proving a buyer. The strongest
commercial move is to narrow the first market, complete the one workflow that
creates the promised evidence, and sell a time-boxed paid program before adding
more platform breadth.

The first proof of business quality is not a polished pricing page. It is this:

- a buyer paid;
- committed maintainers published clear work;
- contributors reached approved Deliveries;
- the program received credible evidence and saved measurable effort;
- the buyer renewed;
- Share-k delivered it with more than 70% gross margin.

Everything else should serve that result.
