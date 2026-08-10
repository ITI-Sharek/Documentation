# Share-k market and monetization research

**Research date:** 2026-08-09
**Status:** generated research; not an authoritative product contract
**Scope:** bilingual Arabic/English contribution platform that turns explicitly selected GitHub repository activity and reviewed open-source work into evidence-backed skills. Share-k is collaboration infrastructure, not a job board, ranking contest, or automated hiring system.

## Executive recommendation

Share-k should keep contributors free and sell reduced screening/onboarding work to organizations that already have an open-source program budget. The strongest first revenue model is:

1. **B2B software subscriptions** for funded projects, foundations, OSPOs, and open-core companies.
2. **Sponsored contribution programs/cohorts** with setup and operational fees, while sponsor-funded stipends or rewards remain separate pass-through funds.
3. **Enterprise governance and evidence services** (private workspaces, audit exports, SSO, repository policy, and program reporting).
4. **A payment transaction fee only later**, after payment-provider coverage, licensing, tax, KYC, worker-classification, and dispute operations have been validated.

Do not charge contributors to apply, sell placement, sell bulk GitHub-derived profiles, introduce bidding/boosting, or make AI the selection authority. Those models damage Share-k's trust position and can create GitHub-platform, privacy, AI, and labour-platform risk.

This recommendation is a **business inference**, not a fact proven by the sources. The supporting facts are that the ecosystem and newcomer inflow are growing, maintainers report scarce time and rising review burden, and organizations already spend meaningful amounts on open-source labour, sponsorship, mentorship, and talent workflows.

## 1. Market evidence

### Size and growth: sourced facts

- GitHub reported more than **180 million accounts**, **630 million repositories**, **395 million public/open-source repositories**, and **1.12 billion contributions to public repositories** in its 2025 Octoverse period. Public contributions grew 13% year over year, and March 2025 set a record with **255,000 first-time open-source contributors**. GitHub uses “developer” to mean a GitHub account, and location data is self-reported, so these figures are ecosystem indicators rather than unique active professionals or paying customers. [GitHub Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)
- GitHub's Q1 2026 Innovation Graph update reported that cross-economy public-repository collaboration grew **16% quarter over quarter** from Q4 2025. [GitHub Innovation Graph](https://github.blog/news-insights/policy-news-and-insights/q1-2026-innovation-graph-update-open-source-collaboration-is-accelerating-worldwide/)
- A 2024 Linux Foundation/Harvard/GitHub study estimated that organizations invest **$7.7 billion per year** in open source, mostly through employee labour. The study warns that only a minority of respondents could provide labour-hour and OSS-budget figures; this is an estimate of organizational investment, not Share-k's TAM. [Linux Foundation, Open Source Software Funding 2024](https://www.linuxfoundation.org/research/open-source-funding-2024)

### Maintainer and newcomer pain: sourced facts

- Only about **63%** of public repositories in GitHub's 2025 analysis had a README, **5.5%** had a contributor guide, and **2%** had a Code of Conduct. [GitHub Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)
- In the Linux Foundation's 2024 global survey (challenge question, n=661), participants cited lack of time from personal commitments (63%), lack of funding or compensation (34%), and difficulty understanding project guidelines and contribution processes (33%). Half said most contributions were unpaid, while 25% said employers funded open-source hours. [Linux Foundation World of Open Source 2024, pp. 18–19](https://www.linuxfoundation.org/hubfs/Reports/2024GlobalSpotlight_120624.pdf?hsLang=en)
- GitHub says lower creation cost has not lowered review cost and that rapidly increasing low-quality contributions can overwhelm maintainers; it has responded with issue/PR controls and triage aids. [GitHub maintainer report](https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/)
- A Linux Foundation qualitative study of 32 maintainers found that a significant majority wanted better documentation and described incomplete documentation as both an adoption barrier and a source of avoidable support work. The sample is small and directional, not a prevalence estimate. [Linux Foundation maintainer report, pp. 14–15, 20–21, 25](https://www.linuxfoundation.org/hubfs/LF%20Research/Open%20Source%20Maintainers%202023%20-%20Report.pdf)

**Inference:** Share-k's wedge should not be another feed of “good first issues.” It should help owners publish contribution work clearly, qualify evidence without pretending certainty, onboard accepted contributors, and reduce low-quality review load. That solves both sides of the same bottleneck: novice uncertainty and maintainer scarcity.

### MENA evidence: sourced facts

- GitHub reported that Africa and the Middle East added **3.4 million accounts** from 2024 to 2025, with Egypt among the standouts. This combined region is broader than MENA and should not be presented as a MENA-only statistic. [GitHub Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)
- GitHub's 2024 country figures reported Egypt at more than **990,000 accounts** (+25% year over year), Morocco above **556,000** (+25%), Turkey above **1.7 million** (+19%), and the UAE at +32% year over year. [GitHub Octoverse 2024](https://github.blog/news-insights/octoverse/octoverse-2024/)
- Egypt's ITIDA analyzed about 3,200 openings from roughly 125 local and multinational technology companies and found software-development roles represented more than 58% of openings. This is demand for software roles, not direct demand for an open-source platform. [ITIDA](https://itida.gov.eg/English/PressReleases/Pages/ITIDA-Highlights-Software-Development-as-Most-In-Demand-in-Egypt-ICT-Job-Market.aspx)
- The UAE's National Program for Coders targets 100,000 coders and 1,000 digital companies in five years. These are policy targets, not achieved market size. [UAE Government](https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/strategies-plans-and-visions/government-services-and-digital-transformation/the-national-program-for-coders)

**Inference:** Arabic/English support is a defensible entry wedge because regional developer supply is expanding while global incumbents are English-first. It is not sufficient differentiation by itself; trusted evidence, structured collaboration, and owner time savings must carry the product.

## 2. Competitive landscape and official business models

| Product/program | Official model and current price signal | Relation to Share-k |
|---|---|---|
| **Algora** | GitHub issue bounties, tips, contracts, matching, and hiring. Its pricing page says contributors keep 100% of earnings, payouts cover 120 countries, and organization pricing is “contact us”; the public page does not disclose the buyer fee. [Algora pricing](https://algora.io/pricing) | Closest workflow competitor. Strong GitHub-native payment and evidence story, but it explicitly extends into top-talent hiring and bounties, unlike Share-k's non-competitive collaboration position. |
| **GitHub Sponsors** | Personal-account sponsorships have no fee; organization sponsorships cost up to 6% (3% card processing and 3% GitHub service), with the card portion avoided through invoicing. Invoices have a $5,000 minimum. Egypt and several MENA countries are supported for recipient payouts. [Fees](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes), [invoicing](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/paying-for-github-sponsors-by-invoice), [regions](https://docs.github.com/en/sponsors/getting-started-with-github-sponsors/about-github-sponsors) | Funding rail and buyer-budget benchmark, but no contribution-request, application, collaboration, review, or durable evidence workflow. |
| **Open Collective** | Collectives remain free; fiscal-host fees commonly take a share of incoming funds. New organization pricing from March 2026 is $0/month Discover, $60/month Basic, and $320/month Pro with usage allowances; optional platform tips can be replaced by a 5% crowdfunding fee. [Open Collective pricing](https://opencollective.com/pricing) | Fiscal hosting, transparent budgets, expenses, and compliance; complementary rather than a qualification/matching product. Potential partner instead of a payment system Share-k builds itself. |
| **Gitcoin Grants** | A seasonal Web3 grants program using multiple allocation mechanisms. Gitcoin's official page markets 3,715 funded projects, 3.8 million unique donations, and $50M+ toward public goods, and says Gitcoin keeps none of program funds. Its Grants Stack product was sunset in May 2025 while the Grants Program continued. [Program](https://gitcoin.co/program), [sunset notice](https://gitcoin.co/blog/grants-stack-winds-down--heres-whats-changing-and-what-to-expect) | Project/grant funding, primarily Web3; not contribution-level application, delivery, and reviewed skill evidence. |
| **LFX Mentorship** | Structured open-source mentorship. Stipends are PPP-adjusted from a $6,000 base, with a $3,000 minimum and $6,600 maximum; individual projects decide funding and program terms. [LFX stipends](https://docs.linuxfoundation.org/lfx/mentorship/mentee-stipends), [program model](https://docs.linuxfoundation.org/lfx/mentorship) | Direct substitute for formal cohorts, but Share-k can serve shorter, continuous contribution requests across independent projects. |
| **Outreachy** | Paid three-month open-source internships. Communities currently need at least $8,000 per intern; the program states a sustainable requirement of $8,000–$10,000, including a $7,000 stipend and $1,000–$3,000 program operations. [Community guide](https://www.outreachy.org/docs/community/), [sponsor tiers](https://www.outreachy.org/sponsor/) | Strong proof that sponsors fund structured newcomer programs. Outreachy's inclusion mission and internship structure are more intensive and should not be copied or framed as employment placement. |
| **Upwork** | A broad freelance work marketplace. Current marketed client pricing is 5% for Basic and 10% for Business Plus, while support documentation notes some accounts pay up to 7.99%; freelancers commonly pay 10%. [Client pricing](https://www.upwork.com/pricing/client), [client help](https://support.upwork.com/hc/en-us/articles/4660220468499-What-is-the-Client-Marketplace-Fee), [freelancer model](https://www.upwork.com/i/how-it-works/freelancer/) | Useful price and workflow benchmark for verified history, collaboration, payment protection, and AI shortlisting. It is an anti-reference for Share-k's positioning: no bidding, jobs, global rankings, or pay-to-compete. |

The competitive gap is the combination of **explicitly consented repository evidence + project-specific contribution requests + human owner acceptance/review + durable reviewed evidence + Arabic/English experience**. No cited competitor proves that this gap has willingness to pay; that must be validated.

## 3. Who is most likely to pay

### Priority buyers

1. **Open-source foundations and ecosystem program operators.** They have recurring program, grant, or mentorship budgets and need consistent intake, selection support, progress evidence, and reporting.
2. **Corporate OSPOs and engineering organizations.** Their economic case is reduced maintainer/reviewer time, healthier strategic dependencies, and documented program outcomes—not “access to cheap developers.” GitHub explicitly lists sustaining dependencies, investing in an ecosystem, and brand awareness as reasons organizations sponsor maintainers. [GitHub Sponsors](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes)
3. **Commercial open-source/open-core companies.** They benefit from more qualified community contributions and a repeat-contributor pipeline, provided public contribution work is not disguised proprietary labour.
4. **Universities, coding academies, NGOs, and public workforce programs in MENA.** They can sponsor guided cohorts that result in reviewed, portable evidence rather than decorative certificates.
5. **Funded maintainers using a fiscal host, sponsor, or grant.** Unfunded volunteer maintainers have the pain but usually not the budget; acquire them through sponsor-funded seats rather than direct sales.

### Willingness-to-pay benchmarks

- Organization sponsors accept a 3%–6% GitHub Sponsors fee and a $5,000 minimum for invoiced funding. [GitHub Sponsors invoicing](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/paying-for-github-sponsors-by-invoice)
- Outreachy requires $8,000–$10,000 of funding per intern, while LFX's stipend alone ranges from $3,000 to $6,600. These show real budgets for structured open-source newcomer development, not a price Share-k can assume. [Outreachy](https://www.outreachy.org/docs/community/), [LFX](https://docs.linuxfoundation.org/lfx/mentorship/mentee-stipends)
- Upwork monetizes buyer workflow at roughly 5%–10% of payments and contributors at a commonly advertised 10%. This is a ceiling/comparison for a work marketplace, not permission to impose the same model on a collaboration platform. [Upwork](https://www.upwork.com/pricing/client)
- Open Collective's $60 and $320 monthly organization plans demonstrate willingness to pay for open-source financial administration and compliance workflows. [Open Collective](https://opencollective.com/pricing)

## 4. Recommended price hypotheses (all are inferences to test)

| Offer | Initial price test | Buyer and included value |
|---|---:|---|
| **Community** | Free | Public project; one active Contribution Request; manual review; basic evidence record. Keeps useful supply free and creates adoption. |
| **Project Pro** | $49–$99 per project/month | Funded maintainer or open-core team; multiple active requests, structured intake, evidence filters, advisory AI quota, collaboration history, export. |
| **Program** | $750–$1,500/month or $7,500–$15,000/year | Foundation/OSPO/academy; multiple projects, cohort management, reviewer roles, outcome reporting, privacy controls, sponsor branding without rankings. |
| **Sponsored cohort service** | $3,000–$8,000 setup/operations, stipends separate | Partner wants a time-bounded Arabic/English contribution program and needs design, onboarding, office hours, and reporting. |
| **Enterprise** | $15,000–$50,000/year | Private workspaces, SSO, audit/export, security review, repository policy, data-processing terms, support, custom reporting. |
| **Payments, later** | 5% platform fee paid by funder/owner, capped for large awards | Only after legal and payments validation. Do not deduct from contributor awards and do not combine a high subscription with an uncapped take rate. |
| **Consented evidence API/export, later** | $250–$1,000/month | User-directed portability and program reporting only; never bulk developer prospecting or resale. |

### Why this mix

- Subscription and program revenue charges the party receiving the operational benefit.
- A free contributor experience prevents pay-to-compete dynamics and improves supply.
- Cohort services create early revenue before product automation is complete and reveal which workflow deserves software investment.
- A transaction fee is familiar but should be delayed: payment operations can overwhelm the core trust/evidence product, and unpaid contributions must remain supported.

## 5. Platform, payment, and AI costs

### GitHub

- Authenticated user/API requests normally receive 5,000 REST requests per hour; GitHub App installations start at 5,000 and can scale to 12,500, while qualifying Enterprise-owned apps receive 15,000. [GitHub rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
- GitHub Apps have no permissions by default, should request minimum permissions, and let installers select repository access. [GitHub App permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app), [authorization versus installation](https://docs.github.com/en/apps/using-github-apps/authorizing-github-apps)
- Paid GitHub Marketplace apps can use flat-rate or per-unit plans, but need a verified publisher and normally at least 100 installations; GitHub retains 5% of post-2021 Marketplace transactions. [Marketplace requirements](https://docs.github.com/en/apps/github-marketplace/creating-apps-for-github-marketplace/requirements-for-listing-an-app), [payment terms](https://docs.github.com/en/enterprise-cloud@latest/apps/github-marketplace/selling-your-app-on-github-marketplace/receiving-payment-for-app-purchases)
- GitHub's API terms prohibit downloading GitHub data for spam, including selling users' personal information to recruiters, headhunters, or job boards. [GitHub Terms, API section](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)

**Implication:** launch billing outside Marketplace first; later use Marketplace as distribution after organic adoption. Cache derived evidence, use webhooks, honor revocation, store provenance/freshness, and never sell bulk profiles.

### Payments

- Stripe's public US list price starts at 2.9% + $0.30 per card charge. If a platform controls Connect pricing, Connect adds $2 per active payout account per month and 0.25% + $0.25 per payout. Cross-border payout fees start at 0.25%. [Stripe pricing](https://stripe.com/pricing), [Connect pricing](https://stripe.com/connect/pricing)
- Egypt is not on Stripe's list of countries where an ordinary platform account can be established, although Stripe Connect documentation lists Egypt as a possible connected-account destination for qualifying cross-border platforms. Self-serve cross-border platform availability is limited and other cases require sales approval. [Stripe global availability](https://stripe.com/global), [Connect availability](https://docs.stripe.com/connect/how-connect-works), [cross-border payouts](https://docs.stripe.com/connect/cross-border-payouts)
- Connect performs KYC checks but warns that platforms still must prevent fraud and satisfy any independent verification duties. [Stripe identity verification](https://docs.stripe.com/connect/identity-verification)

**Illustrative inference:** at US list prices, a $500 card-funded award can incur about $14.80 card processing plus $3.50 of Connect active-account and payout charges, before FX, cross-border, refunds, disputes, tax, and Share-k support. Local pricing will differ. This makes small awards expensive and strengthens the case for batching payouts or keeping payments out of the MVP.

### AI

- As of the research date, GPT-5.6 Luna is listed at $1 per million input tokens and $6 per million output tokens; Terra is $2.50 and $15 respectively. [OpenAI model comparison](https://developers.openai.com/api/docs/models/compare)
- OpenAI states that API inputs and outputs are not used for model training by default. Default abuse-monitoring logs may retain content for up to 30 days unless approved controls apply. [OpenAI data policy](https://openai.com/policies/how-your-data-is-used-to-improve-model-performance/), [API data controls](https://platform.openai.com/docs/models/default-usage-policies-by-endpoint)

**Illustrative inference:** a Luna analysis using 25,000 input and 2,000 output tokens costs about $0.037 in model tokens; a 100,000-input/5,000-output analysis costs about $0.13. Terra versions cost about $0.093 and $0.325. Retrieval, embeddings, storage, retries, evaluation, moderation, support, and engineering are additional. AI cost is unlikely to justify a premium by itself; price owner time saved and governance, while rate-limiting abuse.

## 6. Regulatory and trust constraints

This section flags issues for counsel; it is not legal advice.

- Egypt enacted Personal Data Protection Law No. 151 of 2020 for electronically processed personal data, including rules for cross-border transmission. Share-k's GitHub-derived evidence, identity, applications, private owner material, and AI outputs require a documented legal basis, purpose limits, retention, access/deletion paths, processor contracts, and cross-border review. [Egypt State Information Service](https://sis.gov.eg/en/media-center/news/sisi-endorses-law-on-personal-data-protection/), [Egypt Personal Data Protection Center consent guidance](https://pdpc.gov.eg/assets/pdf-data/Guidelines/DSConsent.pdf)
- GDPR requires purpose limitation, data minimization, accuracy, storage limitation, and security. Article 22 restricts solely automated decisions with legal or similarly significant effects and provides human-intervention and contest rights in covered cases. [GDPR Articles 5 and 22](https://eur-lex.europa.eu/eli/reg/2016/679/)
- The EU AI Act lists AI used for recruitment or selection of natural persons as high-risk. Share-k's current advisory contribution-fit model is safer, but selling it as candidate ranking or employment selection could change its classification and compliance burden. [EU AI Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32024R1689)
- The EU Platform Work Directive addresses employment-status classification and algorithmic management for digital labour platforms. Introducing paid work, platform control over delivery, automated suspension, or earnings decisions requires jurisdiction-specific analysis. [Directive (EU) 2024/2831](https://eur-lex.europa.eu/eli/dir/2024/2831/oj)
- The EU Digital Services Act applies proportionally to online intermediaries and creates duties around illegal-content notices, moderation explanations, user appeals, and marketplace seller traceability. [European Commission DSA overview](https://digital-strategy.ec.europa.eu/en/policies/digital-services-act)

Product guardrails should include explicit repository selection, least-privilege GitHub App access, revocation and re-sync controls, evidence provenance and freshness, separate private/public evidence, human ownership of acceptance and review, understandable AI explanations, corrections/appeals, clear compensation labels, contribution licensing/IP terms, moderation, and audit logs.

## 7. Go-to-market and validation plan

### First 90 days

1. Recruit 5–8 design partners: two funded maintainers/open-core teams, two foundations or community programs, and two Egyptian/MENA education or workforce partners.
2. Run a concierge pilot with 10–20 carefully scoped Contribution Requests. Manually help owners define prerequisites, acceptance criteria, expected review cadence, compensation status, and evidence outcome.
3. Keep contributor access free. Charge at least three partners a real pilot fee (test $250–$500/month or a $2,000–$4,000 cohort fee). Discounts are acceptable; a non-binding “would pay” answer is not validation.
4. Measure owner hours from publication through acceptance and final review; application-to-acceptance rate; accepted-to-completed rate; time to first useful contribution; review revisions; contributor continuation after completion; disputes/corrections; and cost per completed reviewed evidence record.
5. Test the Project Pro and Program offers separately. Do not introduce payouts until buyers demonstrate that integrated payments are a purchasing blocker.

### Go/no-go signals (hypotheses)

Proceed toward paid software if, across multiple partners:

- at least three partners pay and two request renewal;
- owners report and logs support a material reduction in screening/onboarding time;
- at least half of accepted contributions reach a reviewed completion state;
- partners value the evidence/reporting record independently of AI novelty; and
- direct model cost stays below 5% of related subscription revenue.

If owners will not pay but cohort sponsors will, focus on sponsored programs. If contributors join but owners do not review, solve owner capacity and scoping before acquiring more contributors. If buyers request candidate ranking or recruiting exports, treat that as a different product requiring an explicit strategic and legal decision—not a quiet feature extension.

## 8. Business-model risks and mitigations

| Risk | Mitigation |
|---|---|
| Two-sided cold start | Start with closed, sponsor-funded cohorts and a small number of committed owners; optimize completed contributions, not listing volume. |
| Unfunded maintainers cannot pay | Sponsor seats through foundations, OSPOs, fiscal hosts, universities, and open-source companies. |
| More applications increase maintainer work | Limit active applications per request, require evidence-backed preflight, make owner review capacity explicit, and pause intake. |
| “Free labour” perception | Label paid/unpaid work, scope/time expectations, learning value, ownership/license, and review commitment before application. Never imply a job outcome. |
| AI bias or false confidence | Advisory bands with cited supporting/missing evidence, uncertainty, human decision, correction, and audit. Never global-rank contributors. |
| GitHub dependency | Use a GitHub App with least privilege, webhooks, caching, portable user-provided evidence, revocation handling, and a source-agnostic evidence model. |
| Payments/compliance overwhelms MVP | Partner with a licensed provider or fiscal host; avoid holding funds; add payments only after demand and counsel review. |
| Revenue conflicts with trust | Charge organizations for workflow and governance; no application fees, profile boosts, ads based on sensitive data, or data resale. |

## Bottom line

There is credible primary evidence for a growing contributor supply, weak newcomer documentation, maintainer review scarcity, and existing organizational spending on open-source labour and structured programs. There is **not yet evidence that Share-k's exact solution has product-market fit**.

The fastest honest route to revenue is a paid, concierge-backed program for funded owners and sponsors, followed by self-serve B2B subscriptions. Preserve free contributor access and human decisions. Treat payments, recruiting, and bulk evidence commercialization as later and potentially business-changing choices rather than default features.
