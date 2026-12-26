# Modern CTO

A curated list of articles, guides, reports and books for CTOs and engineering leaders, with a focus on running a team in the age of AI.

Every link has a short note, so you can decide if it is worth your time before you open it.

## Contents

- [Strategy](#strategy)
- [AI in engineering teams](#ai-in-engineering-teams)
- [Building AI products](#building-ai-products)
- [AI security and regulation](#ai-security-and-regulation)
- [Hiring](#hiring)
- [People and careers](#people-and-careers)
- [Team structure and platforms](#team-structure-and-platforms)
- [Measuring engineering](#measuring-engineering)
- [Architecture](#architecture)
- [Technical debt and rewrites](#technical-debt-and-rewrites)
- [Reliability and incidents](#reliability-and-incidents)
- [Security and compliance](#security-and-compliance)
- [Budget and cloud cost](#budget-and-cloud-cost)
- [Product, startups and fundraising](#product-startups-and-fundraising)
- [Books](#books)
- [Newsletters, blogs and podcasts](#newsletters-blogs-and-podcasts)
- [More lists](#more-lists)

## Strategy

- [Writing an engineering strategy](https://lethain.com/eng-strategies/) - Will Larson on what belongs in a strategy and how to write one.
- [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) - Will Larson. Write five design documents first, then turn them into a strategy.
- [Crafting Engineering Strategy](https://craftingengstrategy.com/) - Will Larson's website for his book on the subject.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) - Dan McKinley on why a company can afford only a few new technologies at a time.
- [Technology Radar](https://www.thoughtworks.com/radar) - Thoughtworks' regular opinion on which tools to adopt, try or avoid.

## AI in engineering teams

- [State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/) - DORA's yearly research report, this time about AI.
- [Impact of early-2025 AI on experienced developers](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) - METR's controlled study, where experienced open source developers were slower with AI tools.
- [Changing our productivity experiment design](https://metr.org/blog/2026-02-24-uplift-update/) - METR's 2026 follow-up. Read it together with the study above.
- [The 70% problem](https://addyo.substack.com/p/the-70-problem-hard-truths-about) - Addy Osmani on why the last part of an AI-built feature is still hard.
- [Not all AI-assisted programming is vibe coding](https://simonwillison.net/2025/Mar/19/vibe-coding/) - Simon Willison on the difference between code you review and code you do not.
- [Exploring Generative AI](https://martinfowler.com/articles/exploring-gen-ai.html) - Notes from Thoughtworks developers who use AI tools in daily work.
- [Measuring AI code assistants and agents](https://getdx.com/research/measuring-ai-code-assistants-and-agents/) - DX's suggestions for what to measure. *(vendor)*
- [The CTO's guide to AI adoption strategy](https://madewithlove.com/blog/cto-guide-ai-adoption-strategy/) - Argues that AI adoption changes how a team works, and fails when treated as a tool rollout. *(consultancy)*
- [Inside AI-pilled engineering teams](https://www.bvp.com/atlas/inside-ai-pilled-engineering-teams-five-lessons-for-scaling-without-losing-the-plot) - Five lessons collected by Bessemer. *(investor)*
- [How AI will shape software engineering in 2026](https://leaddev.com/ai/how-ai-will-shape-engineering-in-2026) - LeadDev's outlook for engineering leaders.
- [AGENTS.md](https://agents.md/) - A simple file format for giving coding agents instructions about your project.

## Building AI products

- [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) - Anthropic on common patterns, and when a simple workflow beats an agent.
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) - Anthropic on choosing what information a model gets.
- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) - Hamel Husain on testing AI features, with a real example.
- [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) - Anthropic on test cases and graders for agents.
- [What we've learned from a year of building with LLMs](https://applied-llms.org/) - Practical lessons from six people who ship these systems.
- [Agents](https://huyenchip.com/2025/01/07/agents.html) - Chip Huyen's long explanation of tools, planning and failure types.
- [Patterns for building LLM-based systems](https://eugeneyan.com/writing/llm-patterns/) - Eugene Yan on evals, retrieval, caching, guardrails and more.
- [Emerging patterns in building GenAI products](https://martinfowler.com/articles/gen-ai-patterns/) - Bharani Subramaniam and Martin Fowler.
- [Model Context Protocol](https://modelcontextprotocol.io/) - The open standard for connecting AI applications to tools and data.

## AI security and regulation

- [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Simon Willison on three agent abilities that are dangerous together. Read this before you approve any agent.
- [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/) - The main security risks in products that use language models.
- [OWASP Top 10 for agentic applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/) - The matching list for agents that act on their own.
- [MITRE ATLAS](https://atlas.mitre.org/) - A knowledge base of known attack methods against AI systems.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - A voluntary framework for managing AI risk.
- [EU AI Act](https://artificialintelligenceact.eu/) - The text of the law with updates and analysis.

## Hiring

- [How GenAI is reshaping tech hiring](https://newsletter.pragmaticengineer.com/p/how-genai-changes-tech-hiring) - The Pragmatic Engineer on CVs, interviews and cheating tools. *(partly paid)*
- [How hard is it to cheat with ChatGPT in interviews?](https://interviewing.io/blog/how-hard-is-it-to-cheat-with-chatgpt-in-technical-interviews) - An experiment by interviewing.io. *(vendor)*
- [Sizing engineering teams](https://lethain.com/sizing-engineering-teams/) - Will Larson on how many people a team and a manager need.

## People and careers

- [Engineering management: the pendulum or the ladder](https://charity.wtf/p/engineering-management-the-pendulum-or-the-ladder) - Charity Majors on moving between management and engineering.
- [Build a manager Voltron](https://larahogan.me/blog/manager-voltron/) - Lara Hogan on finding support from several people when one manager is not enough.
- [Staff Engineer guides](https://staffeng.com/guides/) - Will Larson on senior technical roles outside management.
- [Don't call yourself a programmer](https://www.kalzumeus.com/2011/10/28/dont-call-yourself-a-programmer/) - Patrick McKenzie on how businesses value engineering work.
- [GitLab engineering handbook](https://handbook.gitlab.com/handbook/engineering/) - How a large remote engineering department describes its own work in public.

## Team structure and platforms

- [Team Topologies key concepts](https://teamtopologies.com/key-concepts) - Four types of team and three ways for them to work together.
- [Conway's Law](https://martinfowler.com/bliki/ConwaysLaw.html) - Martin Fowler on why systems look like the organizations that build them.
- [Mind the platform execution gap](https://martinfowler.com/articles/platform-prerequisites.html) - What you need in place before you start a platform team.
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) - What an internal platform is and what it should offer.
- [What is platform engineering?](https://platformengineering.org/blog/what-is-platform-engineering) - An introduction from the platform engineering community.

## Measuring engineering

- [DORA metrics](https://dora.dev/guides/dora-metrics/) - The official guide to DORA's software delivery measures.
- [DORA capabilities](https://dora.dev/capabilities/) - Practices that DORA's research links to better delivery.
- [Measuring developer productivity? A response to McKinsey](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity) - Gergely Orosz and Kent Beck on what goes wrong when you measure effort.
- [Stack Overflow Developer Survey 2025](https://survey.stackoverflow.co/2025/) - What developers use and what they think of it, including AI tools.

## Architecture

- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) - Martin Fowler on why most systems should not start as microservices.
- [Architectural Decision Records](https://adr.github.io/) - Why and how to write down important technical decisions.
- [ADR examples and templates](https://github.com/architecture-decision-record/architecture-decision-record) - A large collection to copy from. *(GitHub)*
- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) - Review questions for cloud systems. Many are useful outside AWS too.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) - A free course on designing large systems. *(GitHub)*
- [CNCF Landscape](https://landscape.cncf.io/) - A map of cloud native tools. Good for finding options, and too large to read.

## Technical debt and rewrites

- [Is high quality software worth the cost?](https://martinfowler.com/articles/is-quality-worth-cost.html) - Martin Fowler's answer for the person who controls the budget.
- [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) - A short way to separate careful debt from careless debt.
- [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) - How to replace an old system in small steps.
- [Things you should never do, part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) - Joel Spolsky's classic argument against rewriting from scratch.
- [Digg's v4 launch](https://lethain.com/digg-v4/) - Will Larson tells the inside story of a rewrite that went badly.

## Reliability and incidents

- [Google SRE books](https://sre.google/books/) - Google's books on running reliable systems, free to read online.
- [Blameless postmortems](https://sre.google/sre-book/postmortem-culture/) - The SRE book chapter on learning from failure.
- [How Complex Systems Fail](https://how.complexsystems.fail/) - Richard Cook's short text on why there is rarely one root cause.
- [PagerDuty Incident Response](https://docs.pagerduty.com/ops-guides/incident-response-guide) - Roles and steps for handling a major incident. *(vendor)*
- [Practical guide to incident management](https://incident.io/guide) - From on-call to follow-up, by incident.io. *(vendor)*
- [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/) - The open standard for traces, metrics and logs.

## Security and compliance

- [OWASP Top 10](https://owasp.org/projects/top-ten) - The best known list of web application risks.
- [SaaS CTO Security Checklist](https://github.com/sqreen/CTOSecurityChecklist) - Security tasks for a SaaS company. *(GitHub)*
- [OWASP SAMM](https://owaspsamm.org/) - A model for checking how mature your security work is.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) - A common structure for a company security program.
- [SLSA](https://slsa.dev/) - Levels of protection for your build and release process.
- [GDPR checklist](https://gdpr.eu/checklist/) - A first check for companies that handle personal data from the EU.
- [Choose an open source license](https://choosealicense.com/) - GitHub's plain explanation of common licenses.

## Budget and cloud cost

- [How to think of R&D spend](https://a16z.com/how-to-think-of-rd-spend/) - Andreessen Horowitz on benchmarks for engineering budgets. *(investor)*
- [What is FinOps?](https://www.finops.org/introduction/what-is-finops/) - The FinOps Foundation on sharing responsibility for cloud cost.
- [FinOps Framework](https://www.finops.org/framework/) - The full model, for companies with a large cloud bill.
- [FinOps for AI](https://www.finops.org/wg/finops-for-ai-overview/) - How AI cost works and how to manage it.
- [FinOps for AI: from managing costs to maximizing value](https://www.bain.com/insights/finops-for-ai-from-managing-costs-to-maximizing-value/) - Bain on AI spending beyond the token price. *(consultancy)*
- [The cost of cloud, a trillion dollar paradox](https://a16z.com/the-cost-of-cloud-a-trillion-dollar-paradox/) - Andreessen Horowitz on how cloud cost affects company value. *(investor)*
- [We have left the cloud](https://world.hey.com/dhh/we-have-left-the-cloud-251760fb) - David Heinemeier Hansson on 37signals moving to its own servers. One company's case.

## Product, startups and fundraising

- [SVPG articles](https://www.svpg.com/articles/) - Marty Cagan and partners on product teams and product leadership.
- [Open Practice Library](https://openpracticelibrary.com/) - Workshop and discovery methods that teams can try.
- [YC Startup Library](https://www.ycombinator.com/library) - Y Combinator's advice on starting and growing a company.
- [Writing a business plan](https://sequoiacap.com/article/writing-a-business-plan) - Sequoia's short outline of what investors want to see.
- [Scaling to $100 Million](https://www.bvp.com/atlas/scaling-to-100-million) - Bessemer's benchmarks for cloud companies at each stage. *(investor)*
- [Guide to Raising Venture Capital](https://www.holloway.com/g/venture-capital/preview) - Holloway's detailed guide. *(preview is free)*

## Books

- [Accelerate](https://itrevolution.com/product/accelerate/) - Nicole Forsgren, Jez Humble and Gene Kim. The research behind the DORA metrics.
- [An Elegant Puzzle](https://stripe.press/book/an-elegant-puzzle) - Will Larson. Practical systems for engineering managers.
- [Team Topologies](https://teamtopologies.com/book) - Matthew Skelton and Manuel Pais. How to organize teams for steady delivery.
- [Designing Data-Intensive Applications](https://dataintensive.net/) - Martin Kleppmann. How databases and distributed systems work.

## Newsletters, blogs and podcasts

- [Refactoring](https://refactoring.fm/) - Luca Rossi's newsletter for engineering leaders.
- [Latent Space](https://latent.space/) - Newsletter and podcast for people who build with AI.
- [Simon Willison's Weblog](https://simonwillison.net/) - Frequent, hands-on notes about language models.
- [The Changelog](https://changelog.com/podcast) - Podcast about software and open source.

## More lists

- [Awesome CTO](https://github.com/kuchin/awesome-cto) - Dima Kuchin's well-known list, with the emphasis on startups.
- [Awesome Engineering Team Management](https://github.com/kdeldycke/awesome-engineering-team-management) - Moving from development to management.

## Contributing

Suggest a link by opening an issue or a pull request. Say in one sentence what a CTO will learn from it. Mark vendor, investor, consultancy and paid content.

## License

[CC0 1.0](LICENSE). You can copy, change and share this list without asking. The linked pages keep their own licenses.
