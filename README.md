# Modern CTO

A curated list of articles, guides, talks, books, podcasts, tools and certifications for CTOs and engineering leaders, with a focus on running a team in the age of AI.

Every link has a short note, so you can decide if it is worth your time before you open it. A year in brackets shows when an article came out. Sources with something to sell are marked *(vendor)*, *(investor)* or *(consultancy)*.

Some links also show how popular they are, as counted in December 2026. "Points" are votes on Hacker News, and "stars" are stars on GitHub. Many good links have no number, because nobody posted them there or the number was not checked.

## Start here

| Your question | Read first |
|---|---|
| "I am a new CTO. What is this job?" | [The reality of being a CTO](https://leaddev.com/leadership/the-reality-of-being-a-cto) |
| "Does AI really make our engineers faster?" | [DORA's report on AI-assisted development](https://dora.dev/research/2025/dora-report/) |
| "Can we let an agent touch our data?" | [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) |
| "Is our AI feature good enough to ship?" | [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) |
| "We need an engineering strategy" | [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) |
| "How do I explain technical debt to the CEO?" | [Is high quality software worth the cost?](https://martinfowler.com/articles/is-quality-worth-cost.html) |
| "I have to present to the board" | [What to include in your CTO board update](https://www.swarmia.com/blog/cto-board-update/) |
| "Should we build this or buy it?" | [AI is changing the build versus buy equation](https://www.cio.com/article/4250943/ai-is-changing-the-build-versus-buy-equation-are-cios-ready.html) |
| "An investor wants to review our technology" | [How to prepare for technical due diligence](https://jellyfish.co/blog/prepare-for-technical-due-diligence/) |
| "Which tools should we look at?" | [Tools](#tools) |
| "Is a certification worth my time?" | [Certifications](#certifications) |

## Contents

- [The CTO role](#the-cto-role)
- [Strategy](#strategy)
- [Build or buy](#build-or-buy)
- [AI in engineering teams](#ai-in-engineering-teams)
- [Building AI products](#building-ai-products)
- [AI security and regulation](#ai-security-and-regulation)
- [Hiring](#hiring)
- [People and careers](#people-and-careers)
- [Team structure and platforms](#team-structure-and-platforms)
- [Remote work and communication](#remote-work-and-communication)
- [Measuring engineering](#measuring-engineering)
- [Delivery practices](#delivery-practices)
- [Architecture](#architecture)
- [Data](#data)
- [Engineering case studies](#engineering-case-studies)
- [Technical debt and rewrites](#technical-debt-and-rewrites)
- [Reliability and incidents](#reliability-and-incidents)
- [Security and compliance](#security-and-compliance)
- [Accessibility and open source](#accessibility-and-open-source)
- [Budget and cloud cost](#budget-and-cloud-cost)
- [Technical due diligence](#technical-due-diligence)
- [Product, startups and fundraising](#product-startups-and-fundraising)
- [Tools](#tools)
  - [AI coding agents](#ai-coding-agents)
  - [Help for coding agents](#help-for-coding-agents)
  - [AI app builders](#ai-app-builders)
  - [AI code review](#ai-code-review)
  - [Agent frameworks](#agent-frameworks)
  - [AI workflows](#ai-workflows)
  - [Model gateways](#model-gateways)
  - [Vector search](#vector-search)
  - [Hosted models](#hosted-models)
  - [Running models yourself](#running-models-yourself)
  - [Testing and monitoring AI](#testing-and-monitoring-ai)
  - [AI safety and security](#ai-safety-and-security)
  - [Sandboxes and browsers for agents](#sandboxes-and-browsers-for-agents)
  - [MCP servers](#mcp-servers)
  - [Comparing AI models](#comparing-ai-models)
  - [AI for the whole company](#ai-for-the-whole-company)
  - [Delivery and platform](#delivery-and-platform)
  - [Monitoring](#monitoring)
  - [Feature flags and product data](#feature-flags-and-product-data)
  - [Code and supply chain security](#code-and-supply-chain-security)
  - [Cost](#cost)
  - [Engineering metrics](#engineering-metrics)
  - [Planning, diagrams and hiring](#planning-diagrams-and-hiring)
- [Certifications](#certifications)
  - [CTO and leadership programs](#cto-and-leadership-programs)
  - [AI certifications](#ai-certifications)
  - [Cloud and platform certifications](#cloud-and-platform-certifications)
  - [Security and privacy certifications](#security-and-privacy-certifications)
  - [Architecture and process certifications](#architecture-and-process-certifications)
- [Talks and videos](#talks-and-videos)
- [Books](#books)
  - [The CTO job and strategy](#the-cto-job-and-strategy)
  - [Leading people](#leading-people)
  - [Delivery and organization](#delivery-and-organization)
  - [Architecture and engineering](#architecture-and-engineering)
  - [Books on AI](#books-on-ai)
  - [Reliability, security and cost](#reliability-security-and-cost)
  - [Product and customers](#product-and-customers)
- [Podcasts](#podcasts)
  - [CTOs and engineering leaders](#ctos-and-engineering-leaders)
  - [Podcasts on AI](#podcasts-on-ai)
  - [Engineering, operations and security](#engineering-operations-and-security)
  - [Business and product](#business-and-product)
- [Newsletters and blogs](#newsletters-and-blogs)
- [Communities](#communities)
- [More lists](#more-lists)

## The CTO role

- [The reality of being a CTO](https://leaddev.com/leadership/the-reality-of-being-a-cto) - James Stanier on why the job has less to do with engineering than most people expect. (2026)
- [What does a CTO even do?](https://leaddev.com/career-development/what-does-a-cto-even-do) - Dee Kitchen's framework for the skills behind senior technical leadership. (2026)
- [A first-time CTO's guide to the first year](https://www.crv.com/content/cto-advice) - What changes in the role, a 90-day plan and mistakes to avoid. *(investor)* (2026)
- [The CTO to VP Engineering fork](https://medium.com/inside-digitalocean/the-cto-to-vp-engineering-fork-74919f9c4066) - Julia Austin on what a founding CTO can do when the team outgrows the role. *(Medium)* (2016)
- [Maintaining confidence while scaling an engineering team](https://medium.com/@mattetti/building-confidence-as-a-cto-267e1c745552) - Matt Aimonetti after five years as CTO of Splice. *(Medium)* (2018)
- [A CTO and co-founder journey, part 3: scale phase](https://benorama.medium.com/a-cto-and-co-founder-journey-from-startup-to-scale-up-part-3-scale-phase-from-10m-to-20-m-arr-780cbe710ef8) - Benoit Hediard on growing from $10M to more than $20M in yearly revenue. *(Medium)* (2026)
- [Advice from First Round's CTO Unconference](https://review.firstround.com/the-best-advice-we-overheard-at-first-rounds-cto-unconference/) - Tactics collected from a meeting of more than 160 technical leaders. *(investor)* (2017)
- [What to include in your CTO board update](https://www.swarmia.com/blog/cto-board-update/) - How to present engineering as risk and investment. *(vendor)* (2026)
- [Elevating tech leadership in the boardroom](https://www.deloitte.com/us/en/insights/topics/leadership/elevating-tech-leadership-in-the-boardroom.html) - Deloitte on better conversations between boards and technology leaders. *(consultancy)* (2024)
- [Your CTO should actually be technical](https://blog.southparkcommons.com/p/your-cto-should-actually-be-technical) - Aditya Agarwal on why engineering leaders also need to be strong engineers. (2022) *(600 points)*

## Strategy

- [Writing an engineering strategy](https://lethain.com/eng-strategies/) - Will Larson on what belongs in a strategy and how to write one.
- [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) - Will Larson. Write five design documents first, then turn them into a strategy.
- [Crafting Engineering Strategy](https://craftingengstrategy.com/) - Will Larson's website for his book on the subject.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) - Dan McKinley on why a company can afford only a few new technologies at a time.
- [Technology Radar](https://www.thoughtworks.com/radar) - Thoughtworks' regular opinion on which tools to adopt, try or avoid.
- [Questions for a new technology](https://kellanem.com/notes/new-tech) - Kellan Elliott-McCrea, former CTO of Etsy, on what to ask before you add something to the stack. (2019)
- [Run less software](https://www.intercom.com/blog/run-less-software/) - Why Intercom keeps its technology stack small. (2018)
- [Model, document and share](https://lethain.com/model-document-share/) - Will Larson on changing how a company works without giving orders. (2018)
- [Strategy Letter V](https://www.joelonsoftware.com/2002/06/12/strategy-letter-v/) - Joel Spolsky on why companies pay for open source software. (2002)
- [Choose Boring Technology, the talk](https://boringtechnology.club/) - Dan McKinley's slides and notes. Good for showing to a team. *(1,357 points)*

## Build or buy

- [AI is changing the build versus buy equation](https://www.cio.com/article/4250943/ai-is-changing-the-build-versus-buy-equation-are-cios-ready.html) - CIO.com on why the cost of owning software matters more than the cost of writing it. (2026)
- [How AI is reshaping the build vs. buy decision](https://www.techtarget.com/enterprise-software/feature/How-AI-is-reshaping-the-software-build-vs-buy-decision) - TechTarget on which parts to buy and which to build. (2026)
- [The AI SaaSpocalypse is a mirage](https://devinterrupted.substack.com/p/the-ai-saaspocalypse-is-a-mirage) - A case against replacing all your paid software with AI-written code. (2026)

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
- [What changes for engineering managers when engineers have agents](https://codeaholicguy.substack.com/p/what-changes-for-engineering-managers) - Hoang Nguyen on what fills the time when coordination work shrinks. (2026)
- [Three AI rollout moves that worked and three that didn't](https://patrickschaber.substack.com/p/three-ai-rollout-moves-that-worked) - Patrick Schaber's report from one engineering team. (2026)
- [Leading effective engineering teams in the age of GenAI](https://addyo.substack.com/p/leading-effective-engineering-teams-c9b) - Addy Osmani's guide for engineering leaders. (2025)
- [Building AI-enabled engineering, product and design teams](https://forgent.medium.com/building-ai-enabled-engineering-product-design-teams-in-2026-8587e568c0cf) - Leo Wossnig, CTO of Forgent AI, on changing how the whole team works. *(Medium)* (2026)
- [Agentic SDLC reading list](https://medium.com/data-science-collective/agentic-sdlc-strategic-reading-list-for-ctos-tech-leads-and-engineers-in-h1-2026-29fe06630e72) - Alex Honchar's reading list for CTOs, tech leads and engineers. *(Medium)* (2026)
- [AI coding tools broke the engineering career ladder](https://leaddev.com/ai/ai-coding-tools-broke-the-engineering-career-ladder) - LeadDev on what happens to junior engineers when AI takes the junior work. (2026)
- [AI Index](https://hai.stanford.edu/ai-index) - Stanford's yearly report on the state of AI, with data you can use in a board meeting.
- [AI tooling for software engineers in 2026](https://newsletter.pragmaticengineer.com/p/ai-tooling-2026) - The Pragmatic Engineer's survey on which tools engineers use and like. *(partly paid)* (2026)
- [AI coding agents: adoption trends](https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/) - Survey data from JetBrains, which sells its own agent. *(vendor)* (2026)
- [Agentic engineering patterns](https://simonwillison.net/guides/agentic-engineering-patterns/) - Simon Willison's guide to working well with coding agents.
- [Harness engineering](https://openai.com/index/harness-engineering/) - An OpenAI engineer on building a product where agents write the code. *(vendor)*
- [How Anthropic teams use Claude Code](https://claude.com/resources/articles/how-anthropic-teams-use-claude-code) - Examples from several departments. *(vendor)* (2025)
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) - Much of it applies to other agents too. *(vendor)*
- [Understanding spec-driven development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) - Kiro, Spec Kit and Tessl compared.
- [Anthropic Economic Index](https://www.anthropic.com/economic-index) - Data on how people use Claude at work. *(vendor)*
- [Where's the shovelware?](https://mikelovesrobots.substack.com/p/wheres-the-shovelware-why-ai-coding) - Mike Judge asks why claims about AI productivity do not show up as more software. (2025) *(770 points)*
- [Vibe coding and agentic engineering are getting closer than I'd like](https://simonwillison.net/2026/May/6/vibe-coding-and-agentic-engineering/) - Simon Willison on reviewing less of what agents write. (2026) *(787 points)*
- [Vibe code is legacy code](https://blog.val.town/vibe-code) - Steve Krouse on why code that nobody understands is debt. (2025) *(758 points)*
- [The AI coding trap](https://chrisloy.dev/post/2025/09/28/the-ai-coding-trap) - Chris Loy compares AI agents to fast junior developers. (2025) *(685 points)*
- [A staff engineer's six weeks with Claude Code](https://www.sanity.io/engineering/first-attempt-will-be-95-garbage) - An honest report from Sanity, including the failed attempts. (2025) *(550 points)*
- [How AI assistance impacts coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills) - A trial with 52 developers, where delegating to AI lowered understanding. *(vendor)* (2026) *(482 points)*
- [Agentic coding is a trap](https://larsfaye.com/articles/agentic-coding-is-a-trap) - Lars Faye on losing skills while agents do the work. (2026) *(463 points)*
- [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) - Reviewing code at the speed that agents write it. *(vendor)* (2026) *(488 points)*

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
- [Using an LLM as a judge](https://hamel.dev/blog/posts/llm-judge/) - Hamel Husain on building an AI grader and checking it against people. (2024)
- [Task-specific evals that do and don't work](https://eugeneyan.com/writing/evals/) - Eugene Yan on tests for summaries, classification and translation. (2024)
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) - Anthropic on the engineering problems behind a real agent product. (2025)
- [Production best practices](https://developers.openai.com/api/docs/guides/production-best-practices) - OpenAI's guide to scaling, security and cost.
- [AI Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction) - Hugging Face's free course, good for a whole team.
- [12-factor agents](https://github.com/humanlayer/12-factor-agents) - Principles for AI software that is good enough for customers. *(GitHub)*
- [A practical guide to building agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) - OpenAI's guide for product and engineering teams. *(vendor, PDF)*
- [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents) - Anthropic on designing the tools an agent calls. *(vendor)* (2025)
- [Don't build multi-agents](https://cognition.com/blog/dont-build-multi-agents) - Cognition's opposing view. Read it next to the Anthropic article above. *(vendor)* (2025)
- [Context rot](https://www.trychroma.com/research/context-rot) - Chroma's research on why more input can give worse answers. *(vendor)*
- [Evaluating LLM evaluators](https://eugeneyan.com/writing/llm-evaluators/) - Eugene Yan reviews the research on AI graders. (2024)
- [State of Agent Engineering](https://www.langchain.com/state-of-agent-engineering) - LangChain's survey of more than 1,100 professionals. *(vendor)*
- [The rise of the AI engineer](https://latent.space/p/ai-engineer/) - The essay that made the job title popular. (2023)
- [Prompt Engineering Guide](https://www.promptingguide.ai/) - A free reference on prompting methods.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook) and [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) - Working code examples. *(GitHub)*
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) - Jay Alammar explains how the models work, with pictures.
- [DeepLearning.AI courses](https://www.deeplearning.ai/courses) - Short courses for engineers.
- [Production RAG](https://blog.abdellatif.io/production-rag-processing-5m-documents) - What worked and what did not across more than five million documents. (2025) *(551 points)*
- [Less capability, more reliability, please](https://www.sergey.fyi/articles/reliability-vs-capability) - Sergey Filimonov on what users want from AI agents. (2025) *(423 points)*
- [How to build a coding agent](https://ghuntley.com/agent/) - Geoffrey Huntley's free workshop, in about 300 lines of code. (2025) *(472 points)*
- [Exploiting AI agent benchmarks](https://rdi.berkeley.edu/blog/trustworthy-benchmarks-cont/) - Berkeley researchers on why a high benchmark score can mislead you. (2026) *(588 points)*
- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) - Microsoft's 21 free lessons. *(GitHub)* *(126k stars)*
- [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) - Microsoft's 18 free lessons on agents. *(GitHub)* *(84k stars)*
- [LLM Course](https://github.com/mlabonne/llm-course) - Maxime Labonne's learning path, with notebooks. *(GitHub)* *(86k stars)*
- [LLMs from scratch](https://github.com/rasbt/LLMs-from-scratch) - The code for Sebastian Raschka's book. *(GitHub)* *(111k stars)*
- [AI Engineering resources](https://github.com/chiphuyen/aie-book) - Chip Huyen's notes and links for her book. *(GitHub)* *(19k stars)*
- [RAG Techniques](https://github.com/NirDiamant/RAG_Techniques) - Each method in its own notebook. *(GitHub)* *(31k stars)*

## AI security and regulation

- [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Simon Willison on three agent abilities that are dangerous together. Read this before you approve any agent.
- [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/) - The main security risks in products that use language models.
- [OWASP Top 10 for agentic applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/) - The matching list for agents that act on their own.
- [MITRE ATLAS](https://atlas.mitre.org/) - A knowledge base of known attack methods against AI systems.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - A voluntary framework for managing AI risk.
- [EU AI Act](https://artificialintelligenceact.eu/) - The text of the law with updates and analysis.
- [Guidelines for secure AI system development](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) - From the UK's National Cyber Security Centre.
- [Prompt injection posts](https://simonwillison.net/tags/prompt-injection/) - Simon Willison's running collection of real attacks and defences.
- [AI Incident Database](https://incidentdatabase.ai/) - A record of cases where AI systems caused harm.
- [Practical guidance for sandboxing agents](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk) - NVIDIA on limiting what a coding agent can reach. *(vendor)* (2026)
- [AI coding agent horror stories](https://www.docker.com/blog/ai-coding-agent-horror-stories-security-risks/) - Docker collects real failures, such as deleted databases and leaked secrets. *(vendor)* (2026)
- [MCP security best practices](https://modelcontextprotocol.io/docs/draft/tutorials/security/security_best_practices) - Known attacks on MCP and how to prevent them.
- [OWASP AI Exchange](https://owaspai.org/) - A detailed guide to threats against AI and how to control them.
- [NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) - The NIST framework applied to generative AI. (2024)
- [Prompt injection: what's the worst that can happen?](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/) - Simon Willison's clear introduction. A good link for non-specialists. (2023) *(462 points)*
- [Anatomy of a frontier lab agent intrusion](https://huggingface.co/blog/agent-intrusion-technical-timeline) - Hugging Face's timeline of a July 2026 incident. (2026) *(469 points)*
- [GitLost](https://noma.security/noma-labs/gitlost-how-we-tricked-githubs-ai-agent-into-leaking-private-repos) - How researchers made GitHub's AI agent leak private code. *(vendor)* (2026) *(541 points)*
- [Data exfiltration from Slack AI](https://promptarmor.substack.com/p/data-exfiltration-from-slack-ai-via) - A real prompt injection attack, step by step. *(vendor)* (2024) *(604 points)*

## Hiring

- [How GenAI is reshaping tech hiring](https://newsletter.pragmaticengineer.com/p/how-genai-changes-tech-hiring) - The Pragmatic Engineer on CVs, interviews and cheating tools. *(partly paid)*
- [How hard is it to cheat with ChatGPT in interviews?](https://interviewing.io/blog/how-hard-is-it-to-cheat-with-chatgpt-in-technical-interviews) - An experiment by interviewing.io. *(vendor)*
- [Sizing engineering teams](https://lethain.com/sizing-engineering-teams/) - Will Larson on how many people a team and a manager need.
- [How to reshape developer hiring for the AI era](https://builtin.com/articles/developer-hiring-process-ai-era) - Art Hu on evaluating and onboarding engineers now. (2025)
- [Make stronger offers to engineering candidates](https://review.firstround.com/make-stronger-offers-to-engineering-candidates-and-boost-your-closes/) - Adil Ajmal on getting good candidates to say yes. *(investor)* (2017)
- [So you want to hire a forward deployed engineer](https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer/) - First Round on a role that works closely with customers. *(investor)* (2026)
- [The Hiring Post](https://sockpuppet.org/blog/2015/03/06/the-hiring-post/) - Why the usual interview fails, and how work-sample tests do better. (2015)
- [Your hiring funnel](https://lethain.com/hiring-funnel/) - Will Larson on finding the weak step in your hiring process. (2018)
- [Guide to Technical Recruiting and Hiring](https://www.holloway.com/g/technical-recruiting-hiring/preview) - Holloway's book-length guide. *(preview is free)* (2019)
- [Lessons from 3,000 technical interviews](https://interviewing.io/blog/lessons-from-3000-technical-interviews) - What the data says about who does well. *(vendor)* (2016) *(692 points)*
- [Hiring without whiteboards](https://github.com/poteto/hiring-without-whiteboards) - Companies with practical interviews, and how they run them. *(GitHub)* *(55k stars)*

## People and careers

- [Engineering management: the pendulum or the ladder](https://charity.wtf/p/engineering-management-the-pendulum-or-the-ladder) - Charity Majors on moving between management and engineering.
- [Build a manager Voltron](https://larahogan.me/blog/manager-voltron/) - Lara Hogan on finding support from several people when one manager is not enough.
- [Staff Engineer guides](https://staffeng.com/guides/) - Will Larson on senior technical roles outside management.
- [Don't call yourself a programmer](https://www.kalzumeus.com/2011/10/28/dont-call-yourself-a-programmer/) - Patrick McKenzie on how businesses value engineering work.
- [GitLab engineering handbook](https://handbook.gitlab.com/handbook/engineering/) - How a large remote engineering department describes its own work in public.
- [Advice for a new manager](https://kellanem.com/notes/advice-for-a-new-manager) - Kellan Elliott-McCrea answers an engineer who has just become a director. (2018)
- [The senior shift](https://skamille.medium.com/the-senior-shift-315f56b79d5) - Camille Fournier on why impact starts to matter more than ability. *(Medium)* (2022)
- [One-on-ones for managers of managers](https://medium.com/@despot.jakimovski/one-on-ones-for-engineering-manager-of-managers-acf90dc1832f) - Despot Jakimovski on how these meetings change at the next level. *(Medium)* (2022)
- [The art of saying no as an engineering manager](https://medium.com/@leonst/the-art-of-saying-no-as-an-engineering-manager-5aa469b1f8fd) - Leonard Stellbrink. *(Medium)* (2024)
- [Lessons from three years as a team lead](https://medium.com/@kei178/lessons-from-3-years-as-an-engineering-team-lead-b262a4b49306) - Keisuke Inaba, from a remote startup. *(Medium)* (2025)
- [Being Glue](https://www.noidea.dog/glue) - Tanya Reilly on the work that holds a team together and often goes unrewarded.
- [On being a senior engineer](https://www.kitchensoap.com/2012/10/25/on-being-a-senior-engineer/) - John Allspaw on what maturity looks like in engineering. (2012)
- [Questions for our first 1:1](https://larahogan.me/blog/first-one-on-one-questions/) - Lara Hogan's questions for a new working relationship.
- [Feedback equation](https://larahogan.me/blog/feedback-equation/) - Lara Hogan's simple structure for feedback that people can use.
- [The update, the vent, and the disaster](https://randsinrepose.com/archives/the-update-the-vent-and-the-disaster/) - Michael Lopp on the three kinds of one-on-one. (2010)
- [Bored people quit](https://randsinrepose.com/archives/bored-people-quit/) - Michael Lopp on noticing boredom before someone leaves. (2011)
- [Radical Candor](https://www.radicalcandor.com/our-approach/) - Kim Scott's approach to feedback that is kind and clear.
- [Things I've learned in 10 years as an engineering manager](https://www.jampa.dev/p/lessons-learned-after-10-years-as) - Jampa Uchoa's less obvious advice. (2026) *(577 points)*
- [Mistakes I've made as an engineering manager](https://css-tricks.com/mistakes-ive-made-as-an-engineering-manager/) - Sarah Drasner. (2021) *(516 points)*
- [1-on-1 questions](https://github.com/VGraupera/1on1-questions) - A very long list to choose from. *(GitHub)* *(1,030 points)*
- [Things I learnt from a senior software engineer](https://neilkakkar.com/things-I-learnt-from-a-senior-dev.html) - Neil Kakkar after a year at the next desk. (2019) *(849 points)*
- [How I find problems to solve as a staff engineer](https://lalitm.com/post/find-problems-staff-engineer/) - Lalit Maganti on listening widely. (2026) *(591 points)*
- [Why I ignore the spotlight as a staff engineer](https://lalitm.com/software-engineering-outside-the-spotlight/) - Lalit Maganti on long-term care for one system. (2025) *(547 points)*

## Team structure and platforms

- [Team Topologies key concepts](https://teamtopologies.com/key-concepts) - Four types of team and three ways for them to work together.
- [Conway's Law](https://martinfowler.com/bliki/ConwaysLaw.html) - Martin Fowler on why systems look like the organizations that build them.
- [Mind the platform execution gap](https://martinfowler.com/articles/platform-prerequisites.html) - What you need in place before you start a platform team.
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) - What an internal platform is and what it should offer.
- [What is platform engineering?](https://platformengineering.org/blog/what-is-platform-engineering) - An introduction from the platform engineering community.
- [Structural lessons in engineering management](https://skamille.medium.com/structural-lessons-in-engineering-management-f32b5ffaa1aa) - Camille Fournier on fitting the structure to your people. *(Medium)* (2022)
- [Spotify's failed squad goals](https://www.jeremiahlee.com/posts/failed-squad-goals/) - Jeremiah Lee on why you should not copy the "Spotify model". (2020)
- [Full cycle developers at Netflix](https://netflixtechblog.com/full-cycle-developers-at-netflix-a08c31f83249) - How teams at Netflix came to operate what they build. *(Medium)* (2018)
- [Give away your Legos](https://review.firstround.com/give-away-your-legos-and-other-commandments-for-scaling-startups/) - Molly Graham on handing over work as a company grows. *(investor)* (2015)
- [How Instagram's engineering team grew from 0 to 300](https://review.firstround.com/how-instagram-co-founder-mike-krieger-took-its-engineering-org-from-0-to-300-people/) - An interview with co-founder Mike Krieger. *(investor)* (2017)
- [Staying on the path to high performing teams](https://lethain.com/durably-excellent-teams/) - Will Larson on what a team needs when it falls behind. (2018)
- [Productivity in the age of hypergrowth](https://lethain.com/productivity-in-the-age-of-hypergrowth/) - Will Larson on getting work done while the team keeps doubling. (2016)
- [Running an engineering reorg](https://lethain.com/running-an-engineering-reorg/) - Will Larson on when to reorganize and how. (2017)
- [Generative culture](https://dora.dev/capabilities/generative-organizational-culture/) - DORA on how culture affects delivery, and how to improve it.

## Remote work and communication

- [GitLab's guide to all-remote](https://handbook.gitlab.com/handbook/company/culture/all-remote/guide/) - The most complete public guide to working without an office.
- [The 37signals guide to internal communication](https://basecamp.com/guides/how-we-communicate) - Short rules for writing, meetings and chat.
- [Design docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) - Malte Ubl on what goes into a design document and when to skip it. (2020)
- [Painless functional specifications](https://www.joelonsoftware.com/2000/10/02/painless-functional-specifications-part-1-why-bother/) - Joel Spolsky on why writing it down first saves time. (2000)
- [High-documentation, low-meeting work culture](https://www.tremendous.com/blog/the-perks-of-a-high-documentation-low-meeting-work-culture/) - How the company Tremendous works. (2022) *(841 points)*

## Measuring engineering

- [DORA metrics](https://dora.dev/guides/dora-metrics/) - The official guide to DORA's software delivery measures.
- [DORA capabilities](https://dora.dev/capabilities/) - Practices that DORA's research links to better delivery.
- [Measuring developer productivity? A response to McKinsey](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity) - Gergely Orosz and Kent Beck on what goes wrong when you measure effort.
- [Stack Overflow Developer Survey 2026](https://survey.stackoverflow.co/2026/) - What developers use and what they think of it, including AI tools.
- [The SPACE of developer productivity](https://www.microsoft.com/en-us/research/publication/the-space-of-developer-productivity-theres-more-to-it-than-you-think/) - A research paper on why one number cannot measure developers. (2021)
- [My software estimation technique](https://jacobian.org/2021/may/25/my-estimation-technique/) - Jacob Kaplan-Moss on estimating with an honest range. (2021)
- [Maximizing developer effectiveness](https://martinfowler.com/articles/developer-effectiveness.html) - Tim Cochran on the small daily delays that slow developers down.
- [State of Developer Ecosystem 2025](https://devecosystem-2025.jetbrains.com/2025) - JetBrains' yearly survey. *(vendor)*

## Delivery practices

- [Google's code review guide](https://google.github.io/eng-practices/review/) - Clear advice for authors and reviewers. Easy to adopt as your own standard.
- [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html) - Martin Fowler's full explanation of the practice.
- [Trunk Based Development](https://trunkbaseddevelopment.com/) - Paul Hammant's site on working in one main branch.
- [Patterns for managing source code branches](https://martinfowler.com/articles/branching-patterns.html) - Martin Fowler compares the options.
- [Feature toggles](https://martinfowler.com/articles/feature-toggles.html) - Pete Hodgson on the types of flag and the cost of keeping them.
- [How to make your code reviewer fall in love with you](https://mtlynch.io/code-review-love/) - Michael Lynch's advice for authors. (2020) *(472 points)*
- [Software testing anti-patterns](https://blog.codepipes.com/testing/software-testing-antipatterns.html) - Common ways that test suites go wrong. (2018) *(465 points)*

## Architecture

- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) - Martin Fowler on why most systems should not start as microservices.
- [Architectural Decision Records](https://adr.github.io/) - Why and how to write down important technical decisions.
- [ADR examples and templates](https://github.com/architecture-decision-record/architecture-decision-record) - A large collection to copy from. *(GitHub)*
- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) - Review questions for cloud systems. Many are useful outside AWS too.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) - A free course on designing large systems. *(GitHub)*
- [CNCF Landscape](https://landscape.cncf.io/) - A map of cloud native tools. Good for finding options, and too large to read.
- [Scaling the practice of architecture, conversationally](https://martinfowler.com/articles/scaling-architecture-conversationally.html) - Andrew Harmel-Law on letting teams make architecture decisions.
- [Microservice trade-offs](https://martinfowler.com/articles/microservice-trade-offs.html) - Martin Fowler on what you gain and what you pay.
- [Microservices patterns](https://microservices.io/patterns/) - Chris Richardson's catalogue of patterns.
- [The Scale Cube](https://akfpartners.com/growth-blog/scale-cube) - AKF Partners' model of three ways to scale a system. *(consultancy)*
- [Azure Well-Architected](https://learn.microsoft.com/en-us/azure/well-architected/) and [Google Cloud Well-Architected](https://docs.cloud.google.com/architecture/framework) - The same kind of review for the other two large clouds.
- [Everything I know about good system design](https://www.seangoedecke.com/good-system-design/) - Sean Goedecke argues for simple, well known parts. (2025) *(957 points)*
- [Systems design for advanced beginners](https://robertheaton.com/2020/04/06/systems-design-for-advanced-beginners/) - Robert Heaton explains a whole system in plain language. (2020) *(945 points)*
- [Software Architecture Guide](https://martinfowler.com/architecture/) - Martin Fowler on what architecture is and why it matters. *(803 points)*
- [Learning software architecture](https://matklad.github.io/2026/05/12/software-architecture.html) - Alex Kladov on how people really learn it. (2026) *(612 points)*
- [Software architecture is overrated](https://blog.pragmaticengineer.com/software-architecture-is-overrated/) - Gergely Orosz on clear and simple design at large companies. (2019) *(608 points)*
- [You want modules, not microservices](http://blogs.newardassociates.com/blog/2023/you-want-modules-not-microservices.html) - Ted Neward. (2023) *(1,073 points)*
- [Don't start with microservices](https://arnoldgalovics.com/microservices-in-production/) - Arnold Galovics on what they cost in production. (2021) *(1,230 points)*
- ["Let's use Kubernetes!" Now you have 8 problems](https://pythonspeed.com/articles/dont-need-kubernetes/) - Itamar Turner-Trauring on small teams. (2020) *(719 points)*
- [System Design 101](https://github.com/ByteByteGoHq/system-design-101) - Large systems explained with pictures. *(GitHub)* *(92k stars)*
- [System Design](https://github.com/karanpratapsingh/system-design) - Karan Pratap Singh's free course. *(GitHub)* *(48k stars)*
- [Awesome Design Patterns](https://github.com/DovAmir/awesome-design-patterns) - Patterns for software and architecture. *(GitHub)* *(50k stars)*
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) - A base for your own API standard. *(GitHub)* *(23k stars)*

## Data

- [From a monolithic data lake to a data mesh](https://martinfowler.com/articles/data-monolith-to-mesh.html) - Zhamak Dehghani's original article on giving data ownership to product teams.
- [The modern data stack: past, present, and future](https://www.getdbt.com/blog/future-of-the-modern-data-stack) - Tristan Handy on how data tools developed. *(vendor)* (2020)
- [Use The Index, Luke](https://use-the-index-luke.com/) - A free book on SQL indexes, the first thing to check when a database is slow.
- [Don't Do This](https://wiki.postgresql.org/wiki/Don't_Do_This) - Common Postgres mistakes, from the Postgres wiki.
- [Database of Databases](https://dbdb.io/) - Carnegie Mellon University's encyclopedia of database systems.
- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) - A free 12-week course. *(GitHub)* *(48k stars)*

## Engineering case studies

- [Deconstructing the monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) - Shopify's move to a modular monolith.
- [Goodbye microservices](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices) - Why Segment went back to a single service.
- [Domain-oriented microservice architecture](https://www.uber.com/blog/microservice-architecture/) - How Uber grouped its many services into larger parts.
- [Online migrations at scale](https://stripe.com/blog/online-migrations) - How Stripe moves live data without stopping the product. (2017)
- [How Figma's databases team lived to tell the scale](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/) - Nine months of splitting Postgres across servers. (2024)
- [Sharding Postgres at Notion](https://www.notion.com/blog/sharding-postgres-at-notion) - What Notion learned from the same kind of project. (2021)
- [Building services at Airbnb, part 3](https://medium.com/airbnb-engineering/building-services-at-airbnb-part-3-ac6d4972fc2d) - Resilience built into the standard service platform. *(Medium)* (2020)
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) - Senior engineers at Amazon explain how they build and run systems.
- [We're leaving Kubernetes](https://ona.com/stories/we-are-leaving-kubernetes) - Gitpod, now Ona, after six years at scale. *(vendor)* (2024) *(517 points)*
- [Kubernetes failure stories](https://k8s.af) - A collection of public incidents. *(545 points)*

## Technical debt and rewrites

- [Is high quality software worth the cost?](https://martinfowler.com/articles/is-quality-worth-cost.html) - Martin Fowler's answer for the person who controls the budget.
- [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) - A short way to separate careful debt from careless debt.
- [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) - How to replace an old system in small steps.
- [Things you should never do, part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) - Joel Spolsky's classic argument against rewriting from scratch.
- [Digg's v4 launch](https://lethain.com/digg-v4/) - Will Larson tells the inside story of a rewrite that went badly.
- [Managing technical debt: building habits](https://medium.com/expedia-group-tech/managing-technical-debt-building-habits-for-long-term-agility-718aa84831e0) - Expedia Group's method, with 10 to 15% of each sprint kept for debt. *(Medium)* (2026)
- [Dealing with tech debt in growth stage startups](https://medium.com/@rvprabhu/dealing-with-tech-debt-in-growth-stage-startups-552db1f5923c) - Raghavendra Prabhu on a separate budget for debt. *(Medium)* (2020)
- [How to make technical debt everyone's priority](https://medium.com/hacking-talent/how-to-make-technical-debt-everyones-priority-316b28e619e3) - Beamery on using evidence and goals to win time for it. *(Medium)* (2022)
- [Migrations: the sole scalable fix to tech debt](https://lethain.com/migrations/) - Will Larson on finishing the migrations you start. (2018)
- [Managing technical quality in a codebase](https://lethain.com/managing-technical-quality/) - Will Larson on what to try first, before a large quality program. (2020)
- [Patterns of legacy displacement](https://martinfowler.com/articles/patterns-legacy-displacement/) - Ways to replace an old system safely.
- [Bottlenecks of scaleups](https://martinfowler.com/articles/bottlenecks-of-scaleups/) - Problems that growing companies share, including technical debt.
- [A taxonomy of tech debt](https://www.riotgames.com/en/news/taxonomy-tech-debt) - Bill Clark of Riot Games on scoring debt by impact, cost to fix and spread. (2018) *(711 points)*
- [Technical debt as a lack of understanding](https://daverupert.com/2020/11/technical-debt-as-a-lack-of-understanding/) - Dave Rupert. (2020) *(661 points)*
- [How to improve a legacy codebase](https://jacquesmattheij.com/improving-a-legacy-codebase/) - Jacques Mattheij's steps for taking over old code. (2017) *(653 points)*
- [Machine learning: the high interest credit card of technical debt](https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/) - A Google paper that applies to many AI products. (2014) *(576 points)*

## Reliability and incidents

- [Google SRE books](https://sre.google/books/) - Google's books on running reliable systems, free to read online.
- [Blameless postmortems](https://sre.google/sre-book/postmortem-culture/) - The SRE book chapter on learning from failure.
- [How Complex Systems Fail](https://how.complexsystems.fail/) - Richard Cook's short text on why there is rarely one root cause.
- [PagerDuty Incident Response](https://docs.pagerduty.com/ops-guides/incident-response-guide) - Roles and steps for handling a major incident. *(vendor)*
- [Practical guide to incident management](https://incident.io/guide) - From on-call to follow-up, by incident.io. *(vendor)*
- [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/) - The open standard for traces, metrics and logs.
- [Implementing SLOs](https://sre.google/workbook/implementing-slos/) - Google on choosing a reliability target and using it.
- [Example error budget policy](https://sre.google/workbook/error-budget-policy/) - A policy to copy that says when reliability work comes before features.
- [Atlassian Incident Management Handbook](https://www.atlassian.com/incident-management/handbook) - The process Atlassian uses itself. *(vendor)*
- [Increment: On-Call](https://increment.com/on-call/) - A magazine issue about being on call.
- [Cloudflare outage, November 2025](https://blog.cloudflare.com/18-november-2025-outage/) - A clear public postmortem to learn from. (2025)
- [GitLab database outage, January 2017](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) - Read this, then test your own backups. (2017)
- [Roblox return to service](https://about.roblox.com/newsroom/2022/01/roblox-return-to-service-10-28-10-31-2021) - A detailed report on a 73-hour outage. (2022) *(687 points)*
- [DevOps Exercises](https://github.com/bregman-arie/devops-exercises) - Questions and exercises for training and interviews. *(GitHub)* *(87k stars)*

## Security and compliance

- [OWASP Top 10](https://owasp.org/projects/top-ten) - The best known list of web application risks.
- [SaaS CTO Security Checklist](https://github.com/sqreen/CTOSecurityChecklist) - Security tasks for a SaaS company. *(GitHub)*
- [OWASP SAMM](https://owaspsamm.org/) - A model for checking how mature your security work is.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) - A common structure for a company security program.
- [SLSA](https://slsa.dev/) - Levels of protection for your build and release process.
- [GDPR checklist](https://gdpr.eu/checklist/) - A first check for companies that handle personal data from the EU.
- [Choose an open source license](https://choosealicense.com/) - GitHub's plain explanation of common licenses.
- [Security 101 for SaaS startups](https://github.com/forter/security-101-for-saas-startups) - Practical security tips by company stage. *(GitHub)*
- [The SOC 2 starting seven](https://www.latacora.com/blog/2020/03/12/soc2-starting-seven/) - Latacora on what a startup should do first for SOC 2. *(consultancy)* (2020)
- [SOC reports](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services) - The organization behind SOC 2 explains the reports.
- [OWASP ASVS](https://asvs.owasp.org/) - A detailed list of security requirements for web applications.
- [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) - Short, practical answers for developers.
- [CIS Controls](https://www.cisecurity.org/controls) - Security measures in order of priority.
- [GDPR text](https://gdpr-info.eu/) - The full law, arranged so that you can find an article quickly.
- [The xz backdoor](https://www.openwall.com/lists/oss-security/2024/03/29/4) - The email that revealed a planted backdoor in a common open source library. (2024) *(4,549 points)*
- [TanStack npm supply-chain compromise](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem) - A postmortem worth comparing with your own build process. (2026) *(1,097 points)*
- [Cloudflare's Thanksgiving 2023 security incident](https://blog.cloudflare.com/thanksgiving-2023-security-incident/) - What a good public security report looks like. (2024) *(643 points)*
- [SOC 2: the screenshots will continue until security improves](https://fly.io/blog/soc2-the-screenshots-will-continue-until-security-improves/) - Fly.io on what SOC 2 is really like. Funny and useful. (2022) *(546 points)*

## Accessibility and open source

- [Introduction to web accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/) - The W3C's starting point.
- [The business case for accessibility](https://www.w3.org/WAI/business-case/) - The W3C's arguments for your CEO.
- [Open Source Guides](https://opensource.guide/) - How to start, run and join open source projects.
- [TODO Group guides](https://todogroup.org/resources/guides/) - How companies manage their open source work.
- [OpenSSF guides](https://openssf.org/resources/guides/) - Safer use and development of open source software.

## Budget and cloud cost

- [How to think of R&D spend](https://a16z.com/how-to-think-of-rd-spend/) - Andreessen Horowitz on benchmarks for engineering budgets. *(investor)*
- [What is FinOps?](https://www.finops.org/introduction/what-is-finops/) - The FinOps Foundation on sharing responsibility for cloud cost.
- [FinOps Framework](https://www.finops.org/framework/) - The full model, for companies with a large cloud bill.
- [FinOps for AI](https://www.finops.org/wg/finops-for-ai-overview/) - How AI cost works and how to manage it.
- [FinOps for AI: from managing costs to maximizing value](https://www.bain.com/insights/finops-for-ai-from-managing-costs-to-maximizing-value/) - Bain on AI spending beyond the token price. *(consultancy)*
- [The cost of cloud, a trillion dollar paradox](https://a16z.com/the-cost-of-cloud-a-trillion-dollar-paradox/) - Andreessen Horowitz on how cloud cost affects company value. *(investor)*
- [We have left the cloud](https://world.hey.com/dhh/we-have-left-the-cloud-251760fb) - David Heinemeier Hansson on 37signals moving to its own servers. One company's case.
- [Navigating the high cost of AI compute](https://a16z.com/navigating-the-high-cost-of-ai-compute/) - Andreessen Horowitz on where AI compute money goes. Prices are out of date. *(investor)* (2023)
- [The new business of AI](https://a16z.com/the-new-business-of-ai-and-how-its-different-from-traditional-software/) - Why AI products often have lower margins than normal software. *(investor)* (2020)
- [Last Week in AWS](https://www.lastweekinaws.com/) - Corey Quinn's newsletter on AWS news and AWS bills.
- [How I got pwned by my cloud costs](https://www.troyhunt.com/how-i-got-pwned-by-my-cloud-costs/) - Troy Hunt on a small setting with a large bill. Check your own alerts afterwards. (2022) *(1,398 points)*
- [Data egress pricing](https://getdeploying.com/reference/data-egress) - What cloud providers charge for data leaving their network, side by side. *(485 points)*

## Technical due diligence

- [Technical due diligence for a software acquisition](https://madewithlove.com/blog/technical-due-diligence-software-acquisition) - What to check before buying a SaaS company, drawn from more than 190 audits. *(consultancy)* (2026)
- [How to prepare for technical due diligence](https://jellyfish.co/blog/prepare-for-technical-due-diligence/) - From the side of the company being reviewed. *(vendor)* (2020)
- [Software due diligence checklist for M&A](https://www.blackduck.com/content/dam/black-duck/en-us/ebooks/eb-ma-software-duediligence-checklist.pdf) - Black Duck, with a focus on open source and security. *(vendor, PDF)*

## Product, startups and fundraising

- [SVPG articles](https://www.svpg.com/articles/) - Marty Cagan and partners on product teams and product leadership.
- [Open Practice Library](https://openpracticelibrary.com/) - Workshop and discovery methods that teams can try.
- [YC Startup Library](https://www.ycombinator.com/library) - Y Combinator's advice on starting and growing a company.
- [Writing a business plan](https://sequoiacap.com/article/writing-a-business-plan) - Sequoia's short outline of what investors want to see.
- [Scaling to $100 Million](https://www.bvp.com/atlas/scaling-to-100-million) - Bessemer's benchmarks for cloud companies at each stage. *(investor)*
- [Guide to Raising Venture Capital](https://www.holloway.com/g/venture-capital/preview) - Holloway's detailed guide. *(preview is free)*
- [16 startup metrics](https://a16z.com/16-startup-metrics/) - Definitions of the business numbers your CEO and investors use. *(investor)* (2015)
- [Memos](https://sriramk.com/memos) - A collection of well-known internal memos from technology companies.
- [The four big risks](https://www.svpg.com/four-big-risks/) - Marty Cagan on what to check before you build something. (2017)
- [Opportunity solution trees](https://www.producttalk.org/opportunity-solution-trees/) - A way to connect product ideas to a goal. (2023)
- [Do things that don't scale](https://paulgraham.com/ds.html) - Paul Graham on the manual work behind early growth.
- [SaaS Launch Checklist](https://github.com/ckgiri/saas-launch-checklist) - What to check before, during and after a launch, in plain English. By the author of this list. *(GitHub)*
- [A guide to seed fundraising](https://www.ycombinator.com/library/4A-a-guide-to-seed-fundraising) - Y Combinator. *(investor)*
- [The product-market fit framework](https://sequoiacap.com/article/pmf-framework) - Sequoia on three types of product-market fit. *(investor)* (2024)

## Tools

Each license was read from the project's GitHub repository in December 2026. Check it again before you rely on it.

- **open source** - The project has an open source license. Many also sell a hosted version.
- **open core** - The main part is open source, and some features need a paid license.
- **source available** - You can read and run the code, but the license limits some uses, such as selling it as your own service or removing the branding.
- No label - A commercial product, a website or a method.

Tools are listed in alphabetical order. A place on the list is not a recommendation to buy, so compare at least two.

### AI coding agents

- [Aider](https://aider.chat/) - Pair programming with AI in the terminal. **open source** (Apache-2.0)
- [Amp](https://ampcode.com/) - A coding agent with shared spaces for teams.
- [Claude Code](https://claude.com/product/claude-code) - Anthropic's coding agent for the terminal and editor.
- [Codex](https://openai.com/codex/) - OpenAI's coding agent. **open source** (Apache-2.0, command line tool only)
- [Cursor](https://cursor.com/) - A code editor built around AI agents.
- [Devin](https://devin.ai/) - A cloud agent that works on tasks in parallel. Windsurf is now part of it.
- [Factory](https://factory.com/) - Agents for coding, testing and deployment, aimed at larger companies.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's agent for the terminal. **open source** (Apache-2.0)
- [GitHub Copilot](https://github.com/features/copilot) - AI help in the editor, terminal and pull requests.
- [Goose](https://github.com/aaif-goose/goose) - A general agent for desktop and terminal that works with any model. **open source** (Apache-2.0)
- [Jules](https://jules.google/) - Google's coding agent that works in the background.
- [Junie](https://junie.jetbrains.com/) - The coding agent from JetBrains.
- [Kiro](https://kiro.dev/) - Amazon's coding tool, which starts from a written specification.
- [OpenCode](https://opencode.ai/) - A coding agent that works with models from many providers. **open source** (MIT)
- [OpenHands](https://www.openhands.dev/) - A coding agent platform that you can run yourself. **open source** (MIT)
- [Zed](https://zed.dev/) - A fast code editor with AI agents built in. **open source** (GPL-3.0)

### Help for coding agents

- [Context7](https://context7.com/) - Gives agents current documentation for the libraries you use.
- [Sourcegraph](https://sourcegraph.com/) - Code search across very large codebases, for people and agents.
- [Spec Kit](https://github.com/github/spec-kit) - GitHub's toolkit for writing the specification before the code. **open source** (MIT)

### AI app builders

- [Bolt](https://bolt.new/) - Builds websites and apps from a description.
- [Replit](https://replit.com/) - Builds and hosts apps from a description.
- [v0](https://v0.app/) - Vercel's builder for web apps and interfaces.

### AI code review

- [CodeRabbit](https://www.coderabbit.ai/) - AI review and summaries for pull requests.
- [Graphite](https://graphite.com/) - Code review for GitHub teams, with stacked pull requests.
- [Greptile](https://www.greptile.com/) - AI review that uses the whole codebase as context.
- [Qodo](https://www.qodo.ai/) - AI review with rules that your team can enforce.

### Agent frameworks

- [Agent Development Kit](https://adk.dev/) - Google's framework for agents. **open source** (Apache-2.0)
- [AI SDK](https://ai-sdk.dev/) - A TypeScript toolkit for AI apps, from Vercel. **open source** (Apache-2.0)
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) - Claude Code as a library, for building your own agents.
- [CrewAI](https://crewai.com/) - A framework for several agents that work together. **open source** (MIT)
- [DSPy](https://dspy.ai/) - Program and optimize prompts with code. **open source** (MIT)
- [LangGraph](https://github.com/langchain-ai/langgraph) - A framework for agents that run over many steps. **open source** (MIT)
- [LlamaIndex](https://www.llamaindex.ai/) - Connects language models to your documents. **open source** (MIT)
- [Mastra](https://mastra.ai/) - Agents in TypeScript, with memory and monitoring. **open core** (Apache-2.0)
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Agents and workflows for Python and .NET. **open source** (MIT)
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) - OpenAI's framework for agents. **open source** (MIT)
- [Pydantic AI](https://pydantic.dev/docs/ai/overview/) - Agents in Python with checked types. **open source** (MIT)

### AI workflows

- [Dify](https://dify.ai/) - Build and manage AI agents in a visual editor. **source available** (modified Apache-2.0)
- [n8n](https://n8n.io/) - Connects business systems, with AI steps. **source available** (Sustainable Use License)
- [Temporal](https://temporal.io/) - Keeps long processes running through crashes, which suits long agent jobs. **open source** (MIT)

### Model gateways

- [LiteLLM](https://github.com/BerriAI/litellm) - One gateway for many model providers, with cost tracking. **open core** (MIT)
- [OpenRouter](https://openrouter.ai/) - One hosted API for models from many providers.

### Vector search

- [Chroma](https://www.trychroma.com/) - Simple to start with. **open source** (Apache-2.0)
- [Milvus](https://milvus.io/) - Built for very large collections. **open source** (Apache-2.0)
- [pgvector](https://github.com/pgvector/pgvector) - Vector search inside Postgres, so you may not need a separate database. **open source** (PostgreSQL License)
- [Pinecone](https://www.pinecone.io/) - A hosted service.
- [Qdrant](https://qdrant.tech/) - A vector search engine written in Rust. **open source** (Apache-2.0)
- [turbopuffer](https://turbopuffer.com/) - A hosted service that keeps data in low-cost object storage.
- [Weaviate](https://weaviate.io/) - Vector and keyword search together. **open core** (BSD-3-Clause)

### Hosted models

- [Amazon Bedrock](https://aws.amazon.com/bedrock/) - Models from several companies inside AWS.
- [Fireworks AI](https://fireworks.ai/) - Hosts and fine-tunes open models.
- [Google Cloud Gemini platform](https://cloud.google.com/gemini/platform) - Google's AI platform, formerly Vertex AI.
- [Groq](https://groq.com/) - Hosts open models with a focus on speed.
- [Microsoft Foundry](https://azure.microsoft.com/en-us/products/ai-foundry) - Models and agents inside Azure.
- [Modal](https://modal.com/) - Runs your own AI code on rented GPUs.
- [Together AI](https://www.together.ai/) - Hosts open models and rents GPU clusters.

### Running models yourself

- [Hugging Face](https://huggingface.co/) - The largest collection of open models and datasets.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - Runs language models on ordinary hardware. **open source** (MIT)
- [Ollama](https://ollama.com/) - The easy way to try open models on a laptop. **open source** (MIT)
- [Open WebUI](https://openwebui.com/) - A private chat interface for your company. **source available** (Open WebUI License)
- [SGLang](https://github.com/sgl-project/sglang) - Fast model serving, an alternative to vLLM. **open source** (Apache-2.0)
- [vLLM](https://github.com/vllm-project/vllm) - Serves models to many users at once. **open source** (Apache-2.0)

### Testing and monitoring AI

- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Traces and evals that you can host yourself. **source available** (Elastic License 2.0)
- [Braintrust](https://www.braintrust.dev/) - Evals and monitoring for AI products.
- [DeepEval](https://github.com/confident-ai/deepeval) - Evals written like unit tests. **open source** (Apache-2.0)
- [Inspect](https://inspect.aisi.org.uk/) - An eval framework from the UK AI Security Institute. **open source** (MIT)
- [Langfuse](https://github.com/langfuse/langfuse) - Traces, evals and prompt management. **open core** (MIT)
- [LangSmith](https://www.langchain.com/langsmith) - Traces and monitoring from the LangChain team.
- [MLflow](https://mlflow.org/) - Tracking and evals for models and agents. **open source** (Apache-2.0)
- [OpenAI Evals](https://github.com/openai/evals) - A framework and a collection of benchmarks. **open source** (MIT)
- [Promptfoo](https://github.com/promptfoo/promptfoo) - Tests prompts and agents, and compares models. **open source** (MIT)
- [Ragas](https://github.com/vibrantlabsai/ragas) - Evals for question answering over documents. **open source** (Apache-2.0)

### AI safety and security

- [garak](https://github.com/NVIDIA/garak) - Scans language models for weaknesses. **open source** (Apache-2.0)
- [Lakera](https://www.lakera.ai/) - A commercial filter against prompt injection and data leaks.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Adds rules around what an AI application may say or do. **open source** (Apache-2.0)
- [Presidio](https://github.com/data-privacy-stack/presidio) - Finds and hides personal data before it reaches a model. **open source** (MIT)
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft's toolkit for attacking your own AI system. **open source** (MIT)

### Sandboxes and browsers for agents

- [Browser Use](https://github.com/browser-use/browser-use) - Lets an agent use a web browser. **open source** (MIT)
- [Daytona](https://www.daytona.io/) - Isolated environments for code written by AI.
- [E2B](https://e2b.dev/) - An isolated machine for each agent. **open source** (Apache-2.0)
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Gives an agent a browser for testing. **open source** (Apache-2.0)

### MCP servers

- [GitHub MCP Server](https://github.com/github/github-mcp-server) - Connects agents to GitHub. **open source** (MIT)
- [MCP Registry](https://registry.modelcontextprotocol.io/) - The official list of servers.
- [Reference servers](https://github.com/modelcontextprotocol/servers) - Examples to learn from. **open source** (MIT and Apache-2.0)

### Comparing AI models

- [Aider leaderboards](https://aider.chat/docs/leaderboards/) - How well models edit code.
- [Arena](https://arena.ai/) - Rankings based on votes from users.
- [Artificial Analysis](https://artificialanalysis.ai/) - Compares models on quality, price and speed.
- [Epoch AI](https://epoch.ai/) - Independent research on AI progress.
- [LiveBench](https://livebench.ai/) - A benchmark designed so that models have not seen the answers.
- [Models.dev](https://models.dev/) - Prices, limits and features of many models in one table.
- [OpenRouter rankings](https://openrouter.ai/rankings) - Which models people use through OpenRouter.
- [SWE-bench](https://www.swebench.com/) - Scores for solving real GitHub issues. **open source** (MIT)
- [Terminal-Bench](https://www.tbench.ai/) - How well agents work in a terminal.

### AI for the whole company

- [ChatGPT Enterprise](https://chatgpt.com/business/enterprise/) - OpenAI's assistant with company controls.
- [Claude](https://claude.com/product/overview) - Anthropic's assistant for work.
- [Gemini Notebook](https://notebook.google/) - Answers questions from the sources you give it. Formerly NotebookLM.
- [Glean](https://www.glean.com/) - Search and agents over your company's documents.
- [Granola](https://www.granola.ai/) - AI notes for meetings.

### Delivery and platform

- [Argo CD](https://argo-cd.readthedocs.io/en/stable/) - Deploys to Kubernetes from Git. **open source** (Apache-2.0)
- [Backstage](https://backstage.io/) - A framework for developer portals, first built at Spotify. **open source** (Apache-2.0)
- [GitHub Actions](https://github.com/features/actions) - Build, test and deploy from GitHub.
- [OpenTofu](https://opentofu.org/) - Infrastructure as code, a fork of Terraform. **open source** (MPL-2.0)
- [Pulumi](https://www.pulumi.com/) - Infrastructure as code in ordinary programming languages. **open source** (Apache-2.0)

### Monitoring

- [Datadog](https://www.datadoghq.com/) - Hosted monitoring for most of the stack. Watch the bill as you grow.
- [Grafana](https://grafana.com/oss/grafana/) - Dashboards for metrics, logs and traces. **open source** (AGPL-3.0)
- [Honeycomb](https://www.honeycomb.io/) - Made for asking new questions about production.
- [Prometheus](https://prometheus.io/) - Metrics and alerts. **open source** (Apache-2.0)
- [Sentry](https://sentry.io/) - Finds errors and slow requests in your application. **source available** (FSL-1.1)

### Feature flags and product data

- [GrowthBook](https://www.growthbook.io/) - Feature flags and experiments on your own data warehouse. **open core** (MIT)
- [Metabase](https://www.metabase.com/) - Dashboards that people outside engineering can use. **open core** (AGPL-3.0)
- [OpenFeature](https://openfeature.dev/) - A standard API, so you can change your flag provider later. **open source** (Apache-2.0)
- [PostHog](https://posthog.com/) - Product analytics, session replay and flags in one place. **open core** (MIT)
- [Unleash](https://www.getunleash.io/) - Feature flags that you can host yourself. **open core** (AGPL-3.0)

### Code and supply chain security

- [Dependabot](https://github.com/dependabot) - Automatic dependency updates built into GitHub. **open source** (MIT)
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Finds passwords and keys in Git. **open source** (MIT)
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) - Checks the security health of open source projects. **open source** (Apache-2.0)
- [Renovate](https://docs.renovatebot.com/) - Automatic dependency updates for many platforms. **open source** (AGPL-3.0)
- [Semgrep](https://semgrep.dev/) - Scans source code for security problems. **open core** (LGPL-2.1)
- [Trivy](https://github.com/aquasecurity/trivy) - Scans containers, code and cloud settings. **open source** (Apache-2.0)
- [Vanta](https://www.vanta.com/) - Helps collect evidence for SOC 2, ISO 27001 and similar audits.
- [ZAP](https://www.zaproxy.org/) - Tests running web applications for weaknesses. **open source** (Apache-2.0)

### Cost

- [AWS Pricing Calculator](https://calculator.aws/) - Estimates before you build.
- [Infracost](https://www.infracost.io/) - Shows the cost of an infrastructure change before you merge it. **open source** (Apache-2.0, command line tool only)
- [OpenCost](https://opencost.io/) - Cost of each workload in Kubernetes. **open source** (Apache-2.0)
- [Vantage](https://www.vantage.sh/) - Cost reports across several clouds.

### Engineering metrics

- [Apache DevLake](https://devlake.apache.org/) - Collects delivery data from your tools. **open source** (Apache-2.0)
- [DX](https://getdx.com/) - Developer surveys combined with system data.
- [LinearB](https://linearb.io/) - Delivery metrics and workflow automation.
- [Swarmia](https://www.swarmia.com/) - Delivery metrics and team agreements.

### Planning, diagrams and hiring

- [C4 model](https://c4model.com/) - A simple way to draw software architecture at four levels.
- [CoderPad](https://coderpad.io/) - Live coding interviews.
- [endoflife.date](https://endoflife.date/) - Shows when each version of a product loses support. **open source** (MIT)
- [Excalidraw](https://excalidraw.com/) - Quick sketches on a shared whiteboard. **open source** (MIT)
- [Levels.fyi](https://www.levels.fyi/) - Salary data by company and level.
- [Linear](https://linear.app/) - Issue tracking and planning.
- [Mermaid](https://mermaid.js.org/) - Diagrams written as text, next to your code. **open source** (MIT)

## Certifications

No certificate is required to be a CTO. They are most useful for closing a gap in your own knowledge, for your team's training budget, and when customers or partners ask for them. Check the price, renewal rules and exam version on the official page. Certifications for one vendor are marked *(vendor)*.

- [Are AI certifications still worth it?](https://www.infoworld.com/article/4242723/are-ai-certifications-still-worth-it-what-changed-in-2026.html) - InfoWorld for people who take them and leaders who pay for them. (2026)

### CTO and leadership programs

- [Berkeley AI-Native CTO Program](https://executive.berkeley.edu/programs/ai-native-chief-technology-officer-program) - An executive program from UC Berkeley.
- [CTO Academy](https://cto.academy/) - A "Digital MBA" for technology leaders. It is a private course and not a university degree.
- [CGEIT](https://www.isaca.org/credentialing/cgeit) - ISACA's certification in the governance of company IT.

### AI certifications

- [AIGP](https://iapp.org/certify/aigp/) - AI governance, from the privacy organization IAPP. Not tied to a vendor.
- [AWS Certified AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/) - The basics of AI, for people who do not build it. *(vendor)*
- [AWS Certified Generative AI Developer](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/) - Building production AI on AWS. *(vendor)*
- [Claude certifications](https://www.pearsonvue.com/us/en/anthropic.html) - Anthropic's exams, open to companies in its partner network. *(vendor)*
- [Google Cloud Generative AI Leader](https://cloud.google.com/learn/certification/generative-ai-leader) - How AI can change a business, for managers. *(vendor)*
- [Google Cloud Machine Learning Engineer](https://cloud.google.com/learn/certification/machine-learning-engineer) - Building and running models. *(vendor)*
- [ISACA AAIA](https://www.isaca.org/credentialing/aaia) - Auditing AI systems.
- [ISACA AAISM](https://www.isaca.org/credentialing/aaism) - Managing AI security.
- [Microsoft AI Business Professional](https://learn.microsoft.com/en-us/credentials/certifications/ai-business-professional/) - Using AI tools in office work. *(vendor)*
- [NVIDIA certifications](https://www.nvidia.com/en-us/learn/certification/) - AI development and infrastructure. *(vendor)*

### Cloud and platform certifications

- [AWS Solutions Architect Professional](https://aws.amazon.com/certification/certified-solutions-architect-professional/) - Advanced design on AWS. *(vendor)*
- [Azure Solutions Architect Expert](https://learn.microsoft.com/en-us/credentials/certifications/azure-solutions-architect/) - Advanced design on Azure. *(vendor)*
- [Certified Kubernetes Administrator](https://www.cncf.io/training/certification/cka/) - Running Kubernetes, from the CNCF.
- [Cloud Native Platform Engineering Associate](https://www.cncf.io/training/certification/cnpa/) - Platform engineering basics, from the CNCF.
- [Databricks certifications](https://www.databricks.com/learn/training/certification) - Data and AI engineering. *(vendor)*
- [FinOps certifications](https://learn.finops.org/) - Managing cloud cost, from the FinOps Foundation.
- [Google Cloud Architect](https://cloud.google.com/learn/certification/cloud-architect) - Design on Google Cloud. *(vendor)*
- [HashiCorp certifications](https://developer.hashicorp.com/certifications) - Terraform and other HashiCorp tools. *(vendor)*
- [Linux Foundation catalog](https://training.linuxfoundation.org/certification-catalog/) - Linux, Kubernetes and open source certifications.

### Security and privacy certifications

- [CCSK](https://cloudsecurityalliance.org/education/ccsk) - Cloud security knowledge, with an open-book online exam.
- [CCSP](https://www.isc2.org/certifications/ccsp) - Cloud security for experienced people, from ISC2.
- [CIPT](https://iapp.org/certify/cipt/) - Privacy for people who build technology, from the IAPP.
- [CISM](https://www.isaca.org/credentialing/cism) - Security management, from ISACA. The closest fit for a leader.
- [CISSP](https://www.isc2.org/certifications/cissp) - Broad and well known, from ISC2.
- [Security+](https://www.comptia.org/en-us/certifications/security/) - A first security certification for engineers, from CompTIA.

### Architecture and process certifications

- [iSAQB CPSA](https://www.isaqb.org/certifications/) - Software architecture, in several levels.
- [ITIL](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1) - IT service management. More common in large companies.
- [Professional Scrum Master I](https://www.scrum.org/assessments/professional-scrum-master-i-certification) - Scrum basics.
- [SEI training](https://www.sei.cmu.edu/training/) - Architecture and security courses from Carnegie Mellon's Software Engineering Institute.
- [TOGAF](https://www.opengroup.org/togaf) - Enterprise architecture. More common in large companies.

## Talks and videos

- [How AI is changing the engineering leader's job](https://www.youtube.com/watch?v=2cGdwowJiSw) - Rob Zuber, CTO of CircleCI for nearly 12 years. *(YouTube)*
- [GitHub's CTO on leadership and AI](https://www.youtube.com/watch?v=H0v6rsQWvFI) - A conversation with Vlad Fedorov. *(YouTube)*
- [CTO to CTO: rethinking engineering teams for AI](https://www.youtube.com/watch?v=SQaa1gqJTWU) - Two technology leaders compare notes. *(YouTube)*
- [Getting rid of LeetCode interviews](https://www.infoq.com/presentations/ai-lead-interview/) - Daniel Doubrovkine on hiring for real system design skills. *(InfoQ)* (2026)
- [Life as a principal engineer](https://www.infoq.com/presentations/principal-engineer-role/) - Will Larson and Dan Fike on unclear, high-stakes problems. *(InfoQ)* (2025)
- [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) - Rich Hickey's classic talk on the difference between simple and easy. *(InfoQ)* (2011)
- [Getting real about managing up](https://kellanem.com/slides/managing_up/) - Kellan Elliott-McCrea. *(slides)*
- [LeadDev on YouTube](https://www.youtube.com/@LeadDev) - Conference talks for engineering leaders. *(YouTube)*
- [GOTO Conferences](https://www.youtube.com/@GOTO-) - Conference talks on software development. *(YouTube)*
- [Software is changing (again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) - Andrej Karpathy's keynote at AI Startup School. *(YouTube)* (2025)
- [Deep dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) - Andrej Karpathy explains language models for a general audience. *(YouTube)*

## Books

### The CTO job and strategy

- [The Architect Elevator books](https://architectelevator.com/book/) - Gregor Hohpe. Connecting the engine room with the executive floor.
- [High Output Management](https://www.penguinrandomhouse.com/books/72467/high-output-management-by-andrew-s-grove/) - Andrew Grove. How Intel's CEO thought about a manager's results.
- [Startup CTO's Handbook](https://github.com/ZachGoldberg/Startup-CTO-Handbook) - Zach Goldberg. Free to read on GitHub.
- [Think Like a CTO](https://www.manning.com/books/think-like-a-cto) - Alan Williamson. Advice from experienced CTOs on crises, teams and vision.
- [Working Backwards](https://workingbackwards.com/) - Colin Bryar and Bill Carr. How Amazon plans, writes and decides.

### Leading people

- [An Elegant Puzzle](https://stripe.press/book/an-elegant-puzzle) - Will Larson. Practical systems for engineering managers.
- [Become an Effective Software Engineering Manager](https://pragprog.com/titles/jsengman/become-an-effective-software-engineering-manager/) - James Stanier. A practical first book for new managers.
- [The Five Dysfunctions of a Team](https://www.tablegroup.com/product/dysfunctions/) - Patrick Lencioni. A short story about a leadership team that does not work.
- [The Making of a Manager](https://www.juliezhuo.com/book/manager.html) - Julie Zhuo. For the first years as a manager.
- [Radical Candor](https://www.radicalcandor.com/the-book/) - Kim Scott. Honest feedback without cruelty.
- [Resilient Management](https://resilient-management.com/) - Lara Hogan. A short book for new managers in tech.
- [The Software Engineer's Guidebook](https://www.engguidebook.com/) - Gergely Orosz. Careers from developer to principal engineer.
- [Staff Engineer](https://staffeng.com/book) - Will Larson. Technical leadership without managing people.
- [The Staff Engineer's Path](https://www.noidea.dog/staff) - Tanya Reilly. How senior engineers lead without managing.

### Delivery and organization

- [Accelerate](https://itrevolution.com/product/accelerate/) - Nicole Forsgren, Jez Humble and Gene Kim. The research behind the DORA metrics.
- [Architecture for Flow](https://architectureforflow.com/) - Combines Wardley Mapping, domain-driven design and Team Topologies.
- [The DevOps Handbook](https://itrevolution.com/product/the-devops-handbook-second-edition/) - Gene Kim and others. The practical partner to The Phoenix Project.
- [Investments Unlimited](https://itrevolution.com/product/investments-unlimited/) - A novel about audits, compliance and security in software teams.
- [Making Work Visible](https://itrevolution.com/product/making-work-visible/) - Dominica DeGrandis. Finding out where the time goes.
- [The Mythical Man-Month](https://www.informit.com/store/mythical-man-month-essays-on-software-engineering-anniversary-9780201835953) - Fred Brooks. Why adding people to a late project makes it later.
- [The Phoenix Project](https://itrevolution.com/product/the-phoenix-project/) - Gene Kim, Kevin Behr and George Spafford. A novel to give to your CEO.
- [Project to Product](https://itrevolution.com/product/project-to-product/) - Mik Kersten. Moving from project budgets to lasting product teams.
- [Team Topologies](https://teamtopologies.com/book) - Matthew Skelton and Manuel Pais. How to organize teams for steady delivery.
- [The Unicorn Project](https://itrevolution.com/product/the-unicorn-project/) - Gene Kim. The same story as The Phoenix Project, seen by developers.
- [Wiring the Winning Organization](https://itrevolution.com/product/wiring-the-winning-organization/) - Gene Kim and Steven Spear. Why some organizations solve problems faster.

### Architecture and engineering

- [A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) - John Ousterhout. A short book about keeping code simple.
- [Building Evolutionary Architectures](https://evolutionaryarchitecture.com/) - Neal Ford, Rebecca Parsons, Patrick Kua and Pramod Sadalage. Systems that can keep changing.
- [Building Microservices](https://samnewman.io/books/building_microservices_2nd_edition/) - Sam Newman. Includes when not to use them.
- [Designing Data-Intensive Applications](https://dataintensive.net/) - Martin Kleppmann. How databases and distributed systems work.
- [Domain-Driven Design](https://www.informit.com/store/domain-driven-design-tackling-complexity-in-the-heart-9780321125217) - Eric Evans. The original book on matching software to the business.
- [Facilitating Software Architecture](https://facilitatingsoftwarearchitecture.com/) - Andrew Harmel-Law. Letting teams make architecture decisions.
- [Fundamentals of Software Architecture](https://fundamentalsofsoftwarearchitecture.com/) - Mark Richards and Neal Ford. A good first architecture book.
- [Modern Software Engineering](https://www.informit.com/store/modern-software-engineering-doing-what-works-to-build-9780137314911) - David Farley. Learning quickly and managing complexity.
- [Monolith to Microservices](https://samnewman.io/books/monolith-to-microservices/) - Sam Newman. How to split a system step by step.
- [The Pragmatic Programmer](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) - David Thomas and Andrew Hunt. Still a good gift for a new engineer.
- [Release It!](https://pragprog.com/titles/mnee2/release-it-second-edition/) - Michael Nygard. Designing software that survives real production.
- [Software Engineering at Google](https://abseil.io/resources/swe-book) - Free to read online. How Google keeps a huge codebase healthy.

### Books on AI

- [AI Agents in Action](https://www.manning.com/books/ai-agents-in-action) - Micheal Lanham. Building agents, with code.
- [Build a Large Language Model (From Scratch)](https://www.manning.com/books/build-a-large-language-model-from-scratch) - Sebastian Raschka. The best way to see that it is not magic.
- [Chip Huyen's books](https://huyenchip.com/books/) - Includes AI Engineering and Designing Machine Learning Systems.
- [Co-Intelligence](https://www.penguinrandomhouse.com/books/741805/co-intelligence-by-ethan-mollick/) - Ethan Mollick. Working with AI, for the whole leadership team.
- [Vibe Coding](https://itrevolution.com/product/vibe-coding-book/) - Gene Kim and Steve Yegge. Building production software with AI agents.

### Reliability, security and cost

- [Cloud FinOps](https://www.finops.org/community/finops-book/) - J.R. Storment and Mike Fuller. The standard book on cloud cost.
- [Observability Engineering](https://www.honeycomb.io/observability-engineering-oreilly-book) - Charity Majors, Liz Fong-Jones, George Miranda and Austin Parker. *(vendor)*
- [Security Engineering](https://www.cl.cam.ac.uk/archive/rja14/book.html) - Ross Anderson. Large, deep and readable.

### Product and customers

- [Continuous Discovery Habits](https://www.producttalk.org/continuous-discovery-habits/) - Teresa Torres. Talking to customers every week.
- [Empowered](https://www.svpg.com/books/empowered-ordinary-people-extraordinary-products/) - Marty Cagan and Chris Jones. Product teams that solve problems.
- [Inspired](https://www.svpg.com/books/inspired-how-to-create-tech-products-customers-love-2nd-edition/) - Marty Cagan. How strong product teams work.
- [The Mom Test](https://www.momtestbook.com/) - Rob Fitzpatrick. Asking questions that get honest answers.
- [Transformed](https://www.svpg.com/books/transformed-moving-to-the-product-operating-model/) - Marty Cagan. Changing a whole company to work this way.

## Podcasts

### CTOs and engineering leaders

- [alphalist CTO Podcast](https://alphalist.com/podcast) - Tobias Schlottke talks with CTOs about leadership and technology.
- [CTO Connection](https://ctoconnection.com/podcast) - Interviews with engineering leaders.
- [Dev Interrupted](https://linearb.io/dev-interrupted/podcasts) - LinearB's show for engineering leaders. *(vendor)*
- [Engineering Enablement](https://getdx.com/podcast/) - Developer productivity, with leaders and researchers. *(vendor)*
- [The Important Thing](https://randsinrepose.com/the-important-thing/) - Michael Lopp and a colleague on leadership.
- [In Depth](https://review.firstround.com/podcast/) - First Round on growing teams and companies. *(investor)*
- [Modern CTO](https://moderncto.io/) - Joel Beasley's weekly conversations with CTOs. This list has no connection to the podcast.
- [The Pragmatic Engineer Podcast](https://newsletter.pragmaticengineer.com/podcast) - Gergely Orosz with experienced engineers.
- [Soft Skills Engineering](https://softskills.audio/) - Funny and useful answers to career questions.
- [StaffEng Podcast](https://podcast.staffeng.com/) - Technical leadership outside management.
- [Tech Lead Journal](https://techleadjournal.dev/) - Interviews with authors and technical leaders.

### Podcasts on AI

- [The Cognitive Revolution](https://www.cognitiverevolution.ai/) - Nathan Labenz interviews people who build with AI.
- [Dwarkesh Podcast](https://www.dwarkesh.com/podcast) - Long, well prepared interviews, many with AI researchers.
- [Latent Space podcast](https://latent.space/podcasts/) - Conversations with the engineers who build AI.
- [NVIDIA AI Podcast](https://ai-podcast.nvidia.com/) - How different industries use AI. *(vendor)*
- [Practical AI](https://practicalai.show/) - Chris Benson and Daniel Whitenack on using AI in real work.
- [TWIML AI Podcast](https://twimlai.com/podcast/twimlai/) - Sam Charrington on machine learning research and practice.

### Engineering, operations and security

- [The Changelog](https://changelog.com/podcast) - Podcast about software and open source.
- [CoRecursive](https://corecursive.com/) - Stories behind pieces of software.
- [Darknet Diaries](https://darknetdiaries.com/) - True stories about hacking. Good for security awareness.
- [Google SRE Prodcast](https://sre.google/prodcast/) - Google's reliability engineers on their work. *(vendor)*
- [Hanselminutes](https://hanselminutes.com/) - Scott Hanselman's short technology interviews.
- [InfoQ podcasts](https://www.infoq.com/podcasts/) - Interviews with architects and team leaders.
- [o11ycast](https://www.heavybit.com/library/podcasts/o11ycast) - About observability.
- [Oxide and Friends](https://oxide-and-friends.transistor.fm/) - Computer history, startups and hardware.
- [Risky Business](https://risky.biz/) - Weekly security news with clear opinions.
- [Screaming in the Cloud](https://www.lastweekinaws.com/podcast/screaming-in-the-cloud/) - Corey Quinn on cloud computing.
- [Security Now](https://twit.tv/shows/security-now) - Steve Gibson explains security topics in detail.
- [Ship It Weekly](https://www.tellerstech.com/ship-it-weekly-podcast/) - DevOps, reliability and platform news.
- [Software Engineering Daily](https://softwareengineeringdaily.com/) - Technical interviews.
- [Software Engineering Radio](https://se-radio.net/) - Long interviews on software engineering topics.
- [Software Misadventures](https://softwaremisadventures.com/) - The people and stories behind technology.
- [Thoughtworks podcasts](https://www.thoughtworks.com/insights/podcasts/technology-podcasts) - Technology topics from working consultants.

### Business and product

- [a16z podcasts](https://a16z.com/podcasts/) - Technology and investing. *(investor)*
- [Acquired](https://www.acquired.fm/) - Long histories of great companies and their strategy.
- [Lenny's Podcast](https://www.lennysnewsletter.com/podcast) - Product, growth and careers.
- [The Twenty Minute VC](https://www.thetwentyminutevc.com/) - Interviews with investors and founders. *(investor)*

## Newsletters and blogs

- [Refactoring](https://refactoring.fm/) - Luca Rossi's newsletter for engineering leaders.
- [Latent Space](https://latent.space/) - Newsletter and podcast for people who build with AI.
- [Simon Willison's Weblog](https://simonwillison.net/) - Frequent, hands-on notes about language models.
- [Netflix TechBlog](https://netflixtechblog.com/) - How Netflix builds its systems. *(Medium)*
- [Airbnb Engineering](https://medium.com/airbnb-engineering) - Engineering and data science at Airbnb. *(Medium)*
- [Pinterest Engineering](https://medium.com/pinterest-engineering) - Large scale data and machine learning. *(Medium)*
- [Camille Fournier](https://skamille.medium.com/) - Essays by the author of The Manager's Path. *(Medium)*
- [InfoQ](https://www.infoq.com/) - News, articles and conference talks for senior engineers.
- [MIT Sloan Management Review](https://sloanreview.mit.edu/) - Management research, with much on technology. *(partly paid)*
- [O'Reilly Radar](https://www.oreilly.com/radar/) - Articles on where technology is going.
- [ByteByteGo](https://blog.bytebytego.com/) - Alex Xu explains large systems with simple diagrams. *(partly paid)*
- [Analytics Engineering Roundup](https://roundup.getdbt.com/) - Tristan Handy's newsletter on data teams.
- [One Useful Thing](https://www.oneusefulthing.org/) - Ethan Mollick on what AI means for work.
- [The Batch](https://www.deeplearning.ai/the-batch/) - Weekly AI news from DeepLearning.AI.
- [Import AI](https://importai.substack.com/) - Jack Clark's weekly newsletter on AI research.
- [Interconnects](https://www.interconnects.ai/) - Nathan Lambert on how models are built. *(partly paid)*

## Communities

- [r/ExperiencedDevs](https://www.reddit.com/r/ExperiencedDevs/) - Questions and answers among experienced developers. *(Reddit)*
- [r/CTO](https://www.reddit.com/r/CTO/) - A smaller group for CTOs. *(Reddit)*
- [DEV Community](https://dev.to/) - An open blogging platform for developers.
- [CTO Craft](https://ctocraft.com/) - Community, coaching and events for CTOs. *(partly paid)*
- [Lobsters](https://lobste.rs/) - Link sharing and calm technical discussion.

## More lists

- [Awesome CTO](https://github.com/kuchin/awesome-cto) - Dima Kuchin's well-known list, with the emphasis on startups.
- [Awesome Engineering Team Management](https://github.com/kdeldycke/awesome-engineering-team-management) - Moving from development to management.
- [Professional Programming](https://github.com/charlax/professional-programming) - Learning resources for software engineers. *(GitHub)*
- [Engineer Manager](https://github.com/ryanburgess/engineer-manager) - Links for engineering managers. *(GitHub)*
- [How They SRE](https://github.com/upgundecha/howtheysre) - How known companies run their systems. *(GitHub)*
- [Awesome SRE](https://github.com/dastergon/awesome-sre) - Reliability resources. *(GitHub)*
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) - A large list of agents. *(GitHub)*
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - Check each server before you use it. *(GitHub)*
- [Awesome Self-Hosted](https://github.com/awesome-selfhosted/awesome-selfhosted) - Free software that you can host yourself. *(GitHub)* *(350k stars)*
- [Developer Roadmap](https://github.com/nilbuild/developer-roadmap) - Learning paths for your engineers. *(GitHub)* *(375k stars)*
- [Every Programmer Should Know](https://github.com/mtdvio/every-programmer-should-know) - Core technical reading. *(GitHub)* *(101k stars)*
- [Hacker Laws](https://github.com/dwmkerr/hacker-laws) - Conway's Law, Brooks' Law and many others, explained briefly. *(GitHub)* *(28k stars)*
- [Papers We Love](https://github.com/papers-we-love/papers-we-love) - Computer science papers, with local reading groups. *(GitHub)* *(113k stars)*
- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps) - More than 100 example apps to learn from. *(GitHub)* *(149k stars)*
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) - Resources for Claude Code. *(GitHub)* *(61k stars)*
- [Awesome Copilot](https://github.com/github/awesome-copilot) - Instructions and agents for GitHub Copilot. *(GitHub)* *(42k stars)*

## Contributing

Suggest a link by opening an issue or a pull request. Say in one sentence what a CTO will learn from it. Mark vendor, investor, consultancy and paid content. For a tool, say what it does and if it is open source.

## License

[CC0 1.0](LICENSE). You can copy, change and share this list without asking. The linked pages keep their own licenses.
