## posit::conf(2026)

This is where we will store the available materials and links for posit::conf(2026)!

## About the Conference

Whether you’re a dedicated open source user or one of the many people and teams who use R and Python, join us at posit:conf(2026) in Houston to sharpen your skills and celebrate the data science community together!

* [Website](https://pos.it/conf)
* [Schedule](https://conf.posit.co/2026/sessions/)

## Materials

Please find the materials below (if available).

* [Workshops](#workshops)
* [Keynotes](#keynotes)
* [Talks](#talks)
* [Lightning Talks](#lightning-talks)

## Workshops

Workshop materials are on GitHub in the [posit-conf-2026](https://github.com/posit-conf-2026) organization.

| Workshop | Instructor(s) | Links |
|:---------|:--------------|-------|
| Getting started with Positron: An AI-ready polyglot workflow for data science (virtual) | François Michonneau, Garrett Grolemund | [repo](https://github.com/posit-conf-2026/positron) |
| Level up your Quarto: Patterns, templates, and tooling | Charlotte Wickham, Mine Çetinkaya-Rundel | [repo](https://github.com/posit-conf-2026/practical-quarto) | [exercises](https://github.com/posit-conf-2026/practical-quarto-exercises) |
| Modern clinical reporting in R with the pharmaverse | Daniel Sjoberg, Becca Krouse, Magdalena Krochmal | [repo](https://github.com/posit-conf-2026/pharmaverse) |
| Modern data science in Python | Jeroen Janssens, Michael Chow | [repo](https://github.com/posit-conf-2026/modern-ds-python) |
| Our modern R workflow (ft. Positron and AI) | Hadley Wickham, Jenny Bryan | [repo](https://github.com/posit-conf-2026/modern-r-workflow) |
| Practical machine learning with tidymodels | Max Kuhn, Emil Hvitfeldt | [website](https://workshops.tidymodels.org/) |
| Programming with LLMs in R and Python | Garrick Aden-Buie, Sara Altman | [repo](https://github.com/posit-conf-2026/llms) |
| Administering and Orchestrating Next-Gen Statistical Environments for AI and Open Source Enabled Infrastructure for Regulated Use Cases | Mike Smith, Casey Johnson, Satish Murthy, Nicole Jones, and Michael Mayer | [repo](https://github.com/posit-conf-2026/r-pharma-regulated) |

## Keynotes

### Correct, reproducible, and transparent data agents 

💬 Speaker(s): Sara Altman; Simon Couch 

 📝 Abstract: 

How do we build competent data analysis agents? Data analysis requires a willingness to pause, question conclusions, dig into subtleties, and sit with uncertainty. Frontier LLMs, however, are optimized to push tasks toward completion rather than refraining from answering unanswerable questions. Drawing on our experience building data analysis agents, we'll share evaluations that expose where LLM-driven analysis goes wrong and design patterns that keep analyses correct, transparent, and reproducible. 

📁 [Slides](https://skaltman.github.io/conf-26/) | 📹 [YouTube Link](https://youtu.be/UJeSOJ5wj6E)

    

### How to Be Clear When You Can’t Be Certain 

💬 Speaker(s): Christine Zhang 

 📝 Abstract: 

Sometimes, data visualization is about using charts to illustrate a key point or conclusion gleaned from analyzing the data. But what if you’re not sure what the conclusion is? Presenting examples from news reporting on the topics of elections, polling and economics, I will talk about how I have grappled with uncertainty and how to communicate it to the public. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/OLnLiTqemKE)

    

### Navigating the Agentic Future 

💬 Speaker(s): Wes McKinney 

 📝 Abstract: 

Agents are taking over a growing share of day to day coding work. As models and harnesses continue to improve, where are we still needed? What skills must we develop to be effective and successful in this agent-powered future? In this talk I'll share my perspective after more than a year of using agents to create many large new codebases for software engineering and data work. I'll make the case that the things that have always mattered—human agency, good taste, and architectural thinking—are still what will determine whether we succeed or fail. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/IeGGdMRDv9A)

    

### Pint Sized Presentations from Posit People 

 📝 Abstract: 

Quick note on the schedule: our closing keynote speaker is under the weather, so we're closing things out a little differently, lightning talks from the Posit team. Still great content, just more voices! 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/RaGVJf44_oo)

    

## Talks

### A Grammar of Graphics for SQL 

💬 Speaker(s): Thomas Lin Pedersen 

 📝 Abstract: 

SQL has been with us for many years, but despite its age it is still a cornerstone of data-analysis everywhere. The quick success of DuckDB shows this more than ever. However,  SQL is often used as the first step to extract data, delegating any search for insight to a different programming language or environment. I would like to present ggsql, an extension of SQL that provides a grammar of graphics on top of SQL and allows you to create visualisations directly within your query. ggsql is a modular tool, build to interface directly with your data source and optimised for use by an LLM based data analysis workflow due to its lack of runtime. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/XMDb0m8u3r8)

    

### A Shiny App for Generating Appraisal Reports 

💬 Speaker(s): Michael Morales 

 📝 Abstract: 

Where I work, one of the teams used to write property appraisal reports in a spreadsheet. Each one had to do the edition, formatting, calculations, pictures, in a file saved locally in their computers.
We wanted to design an app that helped them to create the report, to just enter the parameters and pictures, and let the program do the formatting, the calculations, download the report, and saving the information into the cloud facilitating the data extraction.
And this is how we came out with PAO, which can be translated as Platform for appraisals Online, an app written in R via shinyapps, that uses officeR, flextable, bslib, etc, connects to AWS’ S3 and RDS, to save pictures and data into databases, facilitating their daily work. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/dAWhYI1Ss1g)

    

### ADBC: A Faster Foundation for Database Connectivity in R, Python, and Beyond 

💬 Speaker(s): Ian Cook; Bryce Mecum 

 📝 Abstract: 

dplyr was a revolution for R, and dbplyr was a smaller but important revolution for those of us who wanted to use databases without leaving behind the powerful and familiar syntax of dplyr. The arrow R package was another revolution of its own, letting us work with larger-than-memory data while still using dplyr syntax. Apache Arrow, the larger project of which the arrow R package is a part, also has a standard for database access: ADBC. In this talk, I’ll introduce ADBC, which works with R, Python, and other languages and is coming to dbplyr. I’ll give an intro to Arrow and ADBC, and show how to use a new command line tool, dbc, along with dbplyr, for fast, larger-than-memory database access that works seamlessly across R and Python. 

📁 [Slides (Keynote)](https://github.com/amoeba/positconf2026/blob/b752d6ccd74f6b3563c35356df3144c4ae74d5e9/slides.key) | [Slides (PDF)](https://github.com/amoeba/positconf2026/blob/b752d6ccd74f6b3563c35356df3144c4ae74d5e9/slides.pdf) | 📹 [YouTube Link](https://youtu.be/8tQEtBmdQPY)

    

### Agentic AI Tutoring: Instant Feedback, Robust Evals with blendtutor 

💬 Speaker(s): Michael Mullarkey 

 📝 Abstract: 

What if every open source data science resource included practice coding problems with immediate feedback? I made blendtutor and blendtutor-py so educators can hand-craft coding lessons installed as an R package or Python module. Learners then get immediate agentic AI-powered feedback on their code. And we don’t have to just hope the LLMs provide useful pointers. These packages give scaffolding to create custom LLM evals for every lesson. No matter the learning goal, educators can create lessons where LLMs steer learners in a helpful direction. The best version of these packages involves co-evolution with the community. I’m excited to figure out together how this active learning can support other open source resources. 

📁 [blendtutor repo](https://github.com/mcmullarkey/blendtutor) | [Data Dash newsletter](https://buttondown.com/datadash) | 📹 [YouTube Link](https://youtu.be/iLBpRRBMyt4)

    

### AI Agents Deserve R 

💬 Speaker(s): James Wade 

 📝 Abstract: 

R users have deep domain knowledge and finely-tuned workflows. You should not have to abandon them to use AI. The R ecosystem already has incredible building blocks: ellmer, shinychat, ragnar, and more. This talk will cover some new entrants such as deputy, dsprrr, and shinymcp that grow the stack. Built on ellmer, deputy adds agentic workflows. This includes agents that plan, use tools, and solve multi-step tasks. dsprrr lets you program, not prompt, your LLM pipelines. Compose modules and let data-driven optimization tune for you. With coding agents making it easier than ever to port innovations across languages, R's AI story has never been stronger. Stay in an ecosystem you love and bring agents with you. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/lnVl6J8hXzk)

    

### AI Agents for Data Science: Posit Assistant, Commons, and Beyond 

💬 Speaker(s): Joe Cheng 

 📝 Abstract: 

Last year at posit::conf, we at Posit unveiled two new data science agents: Positron Assistant and Databot. Your feedback was loud and clear: having two Posit agents was confusing. So this year we’re back with three new Posit agents!

In all seriousness, last year’s two agents merged their strengths to become Posit Assistant, which is now available in both Positron and RStudio, on the desktop and in Posit Workbench, and supports lots of different LLM providers and models. I’ll explain why we think the design choices we made in Posit Assistant make it the best agent for both data work and for coding.

I’ll give you an up close look at Commons, which lets you create data-oriented AI agents for others in your organization to use, and includes our latest ideas for making data agents as trustworthy as possible, even for non-experts.

And finally, I’ll give you a sneak peek at [REDACTED], our most AI-forward data science tool yet. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/AXgak98jOvI)

    

### AI Governance: Bringing Posit Assistant to the enterprise 

💬 Speaker(s): Tom Mock 

 📝 Abstract: 

As data science teams rapidly integrate AI, the challenge lies not merely in achieving correct analysis, but in demonstrating that results are trustworthy and compliant. While tools like Posit Assistant bring powerful, code-first, and session-aware data science assistance to RStudio and Positron, many organizations struggle with implementation by retrofitting governance as a separate, friction-heavy layer.
This presentation explores a shift toward architectural governance, integrating oversight directly into the infrastructure rather than applying it as an external control. We will demonstrate a model built on four core pillars: code-first design, human-in-the-loop workflows, session-aware data privacy, and governed environments. By leveraging unified infrastructure, we can align the needs of data scientists with the requirements of IT, compliance, and security teams. Attendees will learn how to move governance from an administrative burden to a seamless, inherent feature of the data science lifecycle. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/u7rETf7M7IU)

    

### AI Governance in Posit Team: getting better results from agentic helpers 

💬 Speaker(s): Elliot Murphy 

 📝 Abstract: 

AI agents like Posit Assistant, pi, Claude Code, and Codex are here to stay. Ensuring the results you deliver are trustworthy when agents do some of the work can be daunting. In this talk, we’ll explore how Governance done well is not bureaucracy but is empowering for the individual as well as the organization, offer some useful definitions of Risk and Compliance, and take a tour through emerging governance capabilities including open source desktop agentic tools, Posit.AI Pass Zero Data Retention access to curated models, and upcoming Posit Team features for putting supervision and guardrails around your agents. 

📁 [Slides](https://github.com/user-attachments/files/32475769/Elliot.Murphy.Posit-Conf2026-AI.governance.zip) | 📹 [YouTube Link](https://youtu.be/vn7TT_Imf0o)

    

### AI/ML SOS IDK 

💬 Speaker(s): Olivia Hebner; Kathryn Cronquist 

 📝 Abstract: 

Many data scientists working in R are comfortable with regression but feel overwhelmed when getting started with machine learning. Often the challenge isn’t the algorithms, it’s knowing how to structure a clean, reproducible workflow. In this session, we’ll provide a beginner-friendly on-ramp to machine learning using tidymodels within Posit tools. Through a simple random forest example, we’ll demonstrate how data splitting, preprocessing, model specification, and evaluation fit together. Attendees will leave with a clear starting framework they can immediately apply to their own ML projects in R. 

📁 [Repo](https://github.com/summitllc/posit-ai-ml) | 📹 [YouTube Link](https://youtu.be/72QFyAVlozI)

    

### Another one writes the code 

💬 Speaker(s): Mine Cetinkaya-Rundel 

 📝 Abstract: 

Generative AI can now write code across the data science lifecycle and produce plausible interpretations, challenging core assumptions about what beginners should learn and how they should be assessed. This talk examines the redesign of an introductory data science course at Duke University in response to these shifts. Some changes were made because of AI, including new in-class assessments; others were made thanks to AI, such as integrating just-in-time feedback in the IDE. I will discuss what changed, what failed, what improved, and how student feedback—ranging from enthusiasm to skepticism—is shaping an evolving approach to teaching data science in the age of generative AI. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/NIpOSsMxgp8)

    

### Better Python Notebooks with Marimo 

💬 Speaker(s): Tom Shafer 

 📝 Abstract: 

Interactive notebooks are foundational to applied data science, but notebook-based workflows can be plagued by out-of-order execution, difficult storage formats, and unwanted input-output mixing. Marimo is a modern, batteries-included Python notebook system that tackles these problems head-on, and this talk will discuss how some of Marimo’s core features make notebook workflows safer and more productive. We’ll highlight features that make notebooks both safer to use and fit more naturally into data science workflow, from Marimo’s reactive execution model to its script-based format and native support for sandboxed environments. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/-VA3gziEQuw)

    

### Between Code and Conclusions: An Evaluation Layer for LLM-Generated Analysis 

💬 Speaker(s): Nicky Bell 

 📝 Abstract: 

LLMs quickly analyze data, but they routinely violate statistical assumptions, ignore missing data patterns, and misinterpret what variables actually measure. In this talk, I'll show how Circuit, an evaluation layer for LLM-generated data analysis, catches these mistakes before they reach users. We built an API and semantic layer that sits between code execution and output, using R as a first-class language to detect both statistical errors (assumption violations, selection bias, ignored uncertainty) and ontological errors (misunderstanding what data means). You'll see real examples of failures Circuit prevents, learn how the architecture works, and leave with patterns for building guardrails into your own AI-assisted workflows. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/_4Ozo40VJkw)

    

### Beyond Bootstrap: Building Custom Shiny UI Packages with AI 

💬 Speaker(s): Barret Schloerke 

 📝 Abstract: 

Shiny developers have long been limited to Bootstrap and a handful of pre-built UI frameworks. But what if you could use Material UI, Ant Design, or any modern react.js web framework you love?

This talk demonstrates how AI can generate production-ready R packages that wrap your favorite UI frameworks for Shiny. We'll walk through using AI to translate JavaScript components into R bindings, handle dependencies, and create idiomatic interfaces—no JavaScript expertise required.

You'll see live examples, learn effective prompting patterns, and discover how to maintain AI-generated packages. Whether you want Material Design or Web Components, AI makes it possible to bring any UI framework into your Shiny apps. 

📁 [Slides](https://schloerke.com/presentation-2026-09-15-posit-conf-shinyreact/) | [Repo](https://github.com/schloerke/presentation-2026-09-15-posit-conf-shinyreact) | 📹 [YouTube Link](https://youtu.be/pY9WIei61Ig)

    

### Beyond Packages: Governing the AI Toolchain with Posit Package Manager 

💬 Speaker(s): Joe Roberts 

 📝 Abstract: 

Posit Package Manager started as a way to govern R and Python packages — mirroring, curating, and controlling what makes it into your environments. That job hasn't gone away, but it's no longer the whole story.
As AI agents become part of everyday data science work, teams need the same governance discipline applied to a new set of artifacts: VS Code extensions, AI plugins, and the growing ecosystem of tools that agents use to get work done. In this talk, we'll look at how Package Manager is expanding to meet that need.
We'll start with a practical overview of AI plugins — what they are, what capabilities they expose, and why curating them matters as much as curating packages. From there, we'll show how PPM acts as a private marketplace for these plugins, and how Posit Assistant and other AI agents can connect to that marketplace directly. Finally, we'll get hands-on with PPM's MCP server, showing how it makes agent-to-PPM integration straightforward, and how AI plugins themselves can define MCP servers hosted on Posit Connect and elsewhere — turning your governed package repository into a governed tool repository.
You'll leave with a clear picture of where package management is headed as AI agents join the data science workflow, and concrete ideas for how to keep that expansion safe, curated, and useful. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/RjSeOqiZQlo)

    

### Beyond Prediction: A Causal Framework using R for solving real world problems 

💬 Speaker(s): Kimberley Isabel Orozco Cornejo 

 📝 Abstract: 

Standard machine learning excels at prediction, but often fails to answer strategic questions like: "What caused this?" or "What if we intervened?". Stakeholders need causal answers, not just correlations. In "Beyond Prediction, A Causal Framework using R for solving real world problems" we'll tackle a churn scenario where predictive models give wrong advice due to Simpson's Paradox. I will demonstrate how to build a reproducible causal framework in R. Using dagitty to map assumptions and other R packages to orchestrate data simulation, attendees will learn to build an in silico laboratory. People will leave knowing how to disentangle true effects from spurious correlations to drive reliable decision-making using R. 

📁 [Repo](https://github.com/isa229/causal-decision-framework) | 📹 [YouTube Link](https://youtu.be/AeeWvGzTOFY)

    

### Bridging the Gap: Custom Catalogs to Connect End Users with Data Products 

💬 Speaker(s): Malosree Maitra 

 📝 Abstract: 

For data scientists today, creating stellar apps and reports is not enough without proper dissemination to the end users. Our team has created dozens of Shiny apps and Quarto reports which can be useful to the wider organization. Now, to bridge the gap between our users and data products, we have developed an interactive catalog with Quarto Dashboard, the connectapi R package, and a content tags hierarchy on Connect. We aim to help end-users explore our offerings and quickly find the tools they can most benefit from. My talk will demonstrate how any data analytics team can easily build their own custom catalog to better communicate with their end users. 

📁 [Slides (PPTX)](https://github.com/user-attachments/files/33260452/Posit.2026.Malosree.Maitra.pptx) | 📹 [YouTube Link](https://youtu.be/8UeKvG4N4e4)

    

### Building a Custom Version of GeoGuessr in R 

💬 Speaker(s): Jay Westreich 

 📝 Abstract: 

This is about using R creatively for non-traditional tasks, with an example of building a custom version of the game GeoGuessr in R. Attendees at this session will learn not only about the tools to build this, but how to innovatively solve problems in R. The process starts by taking a non-technical idea: a version of GeoGuessr just for New York City. Then breaking it down into smaller parts that R can handle: developing a Shiny dashboard frontend for players to interact with, encoding gameplay into data structures in Google Sheets for easy access for players, and building a backend to collect and process data from APIs. Attendees can play the live game with locations from the host city, Houston, to see R powering real-time gameplay. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/pxPkYHBnz8c)

    

### Building Confidence, Not Bugs: Internal Packages for Empowered Data Teams 

💬 Speaker(s): Kelly Pisane 

 📝 Abstract: 

This talk details how I moved the team's core business logic from scattered scripts into a robust, version-controlled internal package to prevent recurrence. I will cover the transition from copy-paste to package maintenance and testing, and the importance of demystifying tool-building for non-engineers.
I will cover:
- Identifying when code needs a function, and when a function needs a package.
- Strategies for consistently hard-coding domain knowledge (e.g., categorizations, identifiers, offsets).
- Reduced onboarding time and increased confidence for junior team members—a major cultural win.
You will receive a roadmap for building their first internal package and the confidence to treat analysis code as the software product it is. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/9g0Px8FOzrw)

    

### Building Posit Connect for Two Very Different AI Organizations 

💬 Speaker(s): Kelly O’Briant; Matt Leary 

 📝 Abstract: 

As product managers of Posit Connect, we get to talk to a lot of different kinds of organizations about how they’re using AI. 

Some have AI everywhere. Every department has its own assistants. There are dozens of chat applications, hundreds of prototypes, and new tools appearing faster than anyone can keep track of. Success has created a lot of questions: Who owns these applications? Which models are they using? What data can they access? Who is monitoring them?

Others are still struggling to get started. People want to build AI-powered tools, but security, IT, and legal can't agree on how to move forward. The most ambitious employees find consumer AI tools on their own, while the most cautious wait for solutions or decisions that may never arrive. 

These organizations look completely different. What they need, however, is remarkably similar.

In this talk, I'll show how we're building Posit Connect to support both of these organizations. The details differ, but the destination is the same: a platform where anyone can publish useful AI-powered work, regardless of language or framework, while giving administrators the visibility and control they need to make AI sustainable across the organization. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/T6tYiZFjnuI)

    

### Cairn: From notebooks to logbooks 

💬 Speaker(s): Eric Thompson 

 📝 Abstract: 

Notebooks let you rewrite history. Logbooks don't. In logbook-mode analysis, history is a first-class citizen: cells, commentary, and AI exchanges are only ever appended so that the document becomes a chronological record of every step performed in a data analysis. I'll show why notebook software doesn't fully accommodate this style, and introduce Cairn, my attempt at supporting it properly: a Neovim plugin for stacking your analysis one stone at a time. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/raBPI7sybz0)

    

### Can I offer you a nice IDE in this trying time? 

💬 Speaker(s): Luis D. Verde Arregoitia 

 📝 Abstract: 

Adopting new tools means overcoming a learning curve, motivated by familiarity with added benefits or by new and worthwhile capabilities. This happens with IDE use in research and education, where RStudio can be synonymous with R itself. Since Positron's release as a multilingual data science IDE, experienced users quickly saw its potential, but many others remained hesitant. Missing RStudio features caused resistance, while capabilities like multiple R installations, fast exploration of large datasets, and spreadsheet extensions drove wider adoption. This talk highlights how incremental, user-centered improvements can lower the barriers to entry. Switching IDEs depends not just on novel features, but on addressing unspoken frustrations.` 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/hvaoPJTullg)

    

### CancerTrialsBR: Improving Access to Cancer Clinical Trials in Brazil with R, Shiny and Large Language Models 

💬 Speaker(s): Felippe Lazar Neto 

 📝 Abstract: 

A lack of timely, accessible information is a major barrier to cancer trial recruitment. We present CancerTrialsBR, a Shiny app. that combines R, Google Maps, and LLM to improve access to trial information in Brazil. A daily R pipeline retrieves data from ClinicalTrials.gov, uses LLM to generate Portuguese summaries and descriptors, and standardize facilities with Google Maps. This enriched database can be accessed through a Shiny app., and users interact to suggest status alterations which are validated before integration. This project has partnered with the Brazilian Society of Clinical Oncology since Nov. 2025 and had 4,030 visits from 220 Brazilian cities. User feedback resulted in 34/57 updated status incorporated in the database. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/NT223nXBunc)

    

### Clinical data harmonization with LLMs 

💬 Speaker(s): Leslie Emery 

 📝 Abstract: 

Clinical trial data formats differ across studies and over time, even within an organization. After years of wristing bespoke R code to harmonize data for cross-study analysis, my team is developing LLM-assisted automation. First, we use an LLM to develop a data model for the output, describing a format and content that accommodates all input studies. Then an LLM evaluates each study’s data files and documentation to determine how to wrangle each input file to fit the data model. The LLM generates yaml configuration files for programmatically transforming each study into an interoperable format for combined analysis. Our LLM prompts, data model, configuration files, and pipeline code are all version controlled and reproducible. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/IorJLj4hSGo)

    

### Combining Agentic Python Applications with R Workflows Using Posit Connect 

💬 Speaker(s): Luis Wirth 

 📝 Abstract: 

Companies rely on R for their analytical workflows, while Python now supports agentic LLM-based systems, motivating architectures that combine both ecosystems. 
This talk presents a system where a Python application acts as a frontend and an agentic orchestrator and delegates code execution to an R backend. Both applications are deployed on Posit Connect via an automatic git deployment workflow. The apps communicate via API calls, allowing the agent to trigger R-based tasks such as data wrangling, plotting, and statistical calculations. Using a real system with demo data, we focus on presenting architecture and deployment patterns and discuss benefits and tradeoffs compared to all-Python or all-R designs. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/aIGCm1werhQ)

    

### Crying, Caching, and Compiling: The Five Stages of R Optimization 

💬 Speaker(s): Sierra Johnson 

 📝 Abstract: 

Is slow code giving you grief? Try working through the five stages:
1. Denial: My code WORKS. My tests are PASSING. Fine, I’ll try profiling.
2. Anger: dplyr::mutate() is that slow?!
3. Bargaining (aka caching): If I just store more in memory, then I don’t have to deal with compute time.
4. Depression: R is an interpreted language. Sometimes those are just slow. emo::ji(“sad”)
5. Acceptance: I’ll rewrite one critical function in Rust. Hope I don’t have to edit it later.
This presentation will guide non-programmers through speeding up their R code ranging from simple programming principles to incorporating Rust. Using examples from optimizing our tidywater package, you’ll learn to make code faster without sacrificing readability (too much). 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/kPj9EWcgGFc)

    

### data-dict & data-diff: two tools supporting AI-human data science collaboration 

💬 Speaker(s): Hadley Wickham 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/KcjzCG9B2UY)

    

### Delivering Automations at Scale: {rtemplate} for High‐Throughput Biomarker Analytics 

💬 Speaker(s): Nick Giangreco; Erica Chio 

 📝 Abstract: 

Supporting hundreds of biomarker focused clinical and exploratory studies requires fast, standardized, and reproducible early stage analyses in the biopharma industry. After exploring approaches and needs of analysts and scientists, our team converged on {rtemplate} - an R based automation framework that easily delivers structured data via {arrow}, an orchestrated analysis pipeline via {targets}, consistent figure standards via {ggplot2}, and Quarto powered {shiny} viewers. With by AI assisted feature development, {rtemplate} enables teams to meet tight timelines while shifting analyst time toward the deep, high impact scientific work that matches the reality of clinical and exploratory biomarker workloads. Developed in collaboration with Peter Ehmann, previously with Regeneron, now with Merck & Co., Inc. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/0Ciip-XrGt0)

    

### Designing Reproducible Learning Ecosystems with R and Quarto 

💬 Speaker(s): Christian Martinez 

 📝 Abstract: 

Reproducibility in data science is often taught as a final requirement rather than as a workflow that evolves over time. This talk presents a reproducible learning ecosystem built with R and Quarto that moves learners from one-off assignments to durable, public work—and ultimately into contributors. Learners iteratively refactor their analyses into portfolio books, contribute to a shared research volume built on real civic data, and engage with open tooling that lowers barriers to authentic analysis. The session focuses on design decisions, lessons learned, and practical patterns for teaching reproducibility through iteration, ownership, and real-world data. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/0cEndkbhhEM)

    

### Do This Instead: 4 Alternatives to Common Charts 

💬 Speaker(s): Zan Armstrong 

 📝 Abstract: 

Even in “good” charts, it’s easy to miss or misinterpret key patterns in the data. Common best practices — continuous color scales, equally spaced gridlines, month-level aggregation, etc — leave critical leaps from numbers to meaning up to visual perception and unexamined assumptions. “Do This Instead” offers 4 specific before/after replacements for common analysis situations. For example, grouping continuous values into meaningful categories lets us use facet_wrap to create small multiples instead of relying on color perception. And, explicitly defining what counts as “high” creates a shared, expertise-grounded interpretation. Techniques are tool-agnostic. 

📁 [Slides (Figma)](https://www.figma.com/deck/aENM9bKVFhgj3VsBYguhDf) | [Zine (PDF)](https://github.com/user-attachments/files/33169513/Zine_DoThisInstead_ZanArmstrong.pdf) | 📹 [YouTube Link](https://youtu.be/lUT_N4eEAkM)

    

### Enterprise Data Science, Minus the Overhead: Posit Team Native App on Snowflake 

💬 Speaker(s): Chetan Thapar 

 📝 Abstract: 

If you're a data scientist at an enterprise running Posit's pro products, the odds are you aren't on a recent version. The products keep improving; the environment you actually work in updates once a year, if that.
If you're the platform admin, you know why. Every upgrade is a project: infrastructure, coordination, downtime, security review. And standing the platform up in the first place was a bigger project still - infra, software, role provisioning - before a single data scientist ran their first analysis.
The Posit Team Native App runs Workbench, Connect, and Package Manager natively inside your own Snowflake account. Access is instant: install from the Marketplace, start a self-service trial, and be working in minutes. Ops headaches go away: it's a fully managed service, upgrades arrive automatically and typically monthly, roles are inherited from Snowflake rather than provisioned twice, and your data never leaves your perimeter. And productivity compounds: your data scientists get the latest releases without the platform overhead; all three are wired to work together out of the box; and Posit Assistant runs on Cortex-hosted LLMs with semantic model awareness, no configuration required.
Instant access, no ops headache, accelerated productivity. This session is what we've delivered against each of these recently, where we still have work to do, and what's coming next: a private preview program for teams whose Workbench usage has outgrown a single node, and an early look at R MLOps on Snowflake. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/axcFhyYBHR8)

    

### Environmental Stressors and Healthcare: Lessons from Scaling a Posit/R Pipeline That Connects Environmental Data to Emergency Department Visits 

💬 Speaker(s): Neil Rosenbaum 

 📝 Abstract: 

Emergency departments see the downstream effects of environmental stress like heat, humidity, and poor air quality, but the data describing those exposures lives outside the hospital in public feeds the health system doesn't own. At Houston Methodist, what began as a single-hospital pilot connecting emergency department visits to environmental data from EPA and NOAA has grown into an R pipeline running across 19 facilities. Scaling it up is where the real work showed up, and almost all of it was in the outside data: sources that publish on their own schedule and format, and that were never built to match hospital records. This talk shares the lessons from that scale-up, centered on what it takes to work reliably with data you don't control. Attendees will leave with practical strategies for bringing external environmental data into a clinical dataset. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/VyoIpvS3zuU)

    

### Fake it Til' You Make It: Mocking Reality So Your Tests Can Run 

💬 Speaker(s): Meghan Harris 

 📝 Abstract: 

As data scientists mature in their work, many move from analysis scripts to larger codebases and packages, bringing unit testing into the workflow. For some, a handful of basic tests is enough. For others, as code grows more complex, familiar testing patterns may start to break.

We’ll explore testing in isolation as a practical way to handle more challenging programming scenarios. We’ll cover the core ideas behind mocking and controlling your code’s environment while focusing on when, where, how, and why these techniques help in real projects. The talk is intended for anyone already comfortable with unit testing who wants to explore strategies for isolating behavior, reducing test fragility, and expanding test coverage for complex systems. 

📁 [Repo](https://github.com/Meghansaha/fake_it_til_you_make_it) | 📹 [YouTube Link](https://youtu.be/O4yzbTzpXJI)

    

### First Impressions Matter: Styling Data Products That People Actually Want to Use 

💬 Speaker(s): Shelby Level 

 📝 Abstract: 

Professional styling isn't a luxury for data products—it determines whether users engage with our insights or click away. But for data scientists already managing complex code, mastering CSS to achieve polished results can feel overwhelming. This talk demonstrates how Bootswatch and brand.yml help you create professionally styled HTML-based products without CSS expertise. You'll learn to leverage ready-made themes with pick-and-choose YAML-based customization, taking your data products from functional-but-forgettable to professional and memorable tools people trust and rely on. Whether building internal dashboards or public-facing applications, you'll leave with practical examples and techniques to implement immediately. 

📁 [Materials](https://shelbylevel.org/talks/styling-data-projects/) | 📹 [YouTube Link](https://youtu.be/PuTpai_vGXg)

    

### Flipping the Switch 

💬 Speaker(s): Ben Arancibia 

 📝 Abstract: 

Open source adoption is widely discussed, yet few enterprises complete a full digital transformation using only open source tools and languages. GSK R&D flipped the switch, moving 3,000+ colleagues from proprietary stacks to an open source. This session explains how we built a leadership-ready cost, risk, and productivity model; secured executive sponsorship; and planned the migration in waves without disrupting research delivery. We will cover governance, training, internal champions, and metrics that kept teams productive, plus what we would do differently. Attendees will learn how to take small organizations and experiments to full enterprise digital transformation so they can make the case to their own leaders. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/MBTZMHCl5Wk)

    

### Friends Till the End(to End): Moving R and Python Projects into Pipelines with targets and Hamilton 

💬 Speaker(s): Cory Adkins 

 📝 Abstract: 

Using R and Python within the same project liberates data scientists to work with whoever and whatever (software) they want. But moving these projects from notebooks into production can feel like picking a favorite child: which language should control the pipeline? 

I want to empower polyglot data scientists to face this choice head-on by sharing my experience building mixed language pipelines with R's 'targets' package and Python's 'Hamilton' package. Because these packages share similar, "functional" syntax to define pipelines, data scientists can use the same logic in both languages! I demonstrate the pros and cons of each choice by showing how I moved a ‘targets’ pipeline into ‘Hamilton’ to solve collaborative and technical challenges. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/aDjHwSGZKOE)

    

### From ABC to AI: Applying Language Acquisition to R and Technical Mastery 

💬 Speaker(s): Tiger Tang 

 📝 Abstract: 

The world’s most spoken language isn’t Python. It is English. As a second language learner who struggled before later teaching English and authoring a book on R, I discovered that learning both followed a surprisingly similar path: imitate, internalize, transfer. In the age of AI, when models can generate code instantly, how should we use AI if mastery is the goal? This talk explores how AI can play a different role at each stage: providing patterns to imitate, creating practice that makes us think, and generating new challenges that require us to transfer what we know. By connecting language acquisition, R, and AI-assisted learning, this talk offers a practical framework for building technical mastery. 

📁 [Materials](https://tigertang.org/posit_2026/) | 📹 [YouTube Link](https://youtu.be/0lTxObDioLk)

    

### From, "Can you Just Make Us a Dashboard" to Enterprise Systems in R 

💬 Speaker(s): Aaron Bogan 

 📝 Abstract: 

Over the past five years, Mayo Clinic’s Data Visualization Lab has grown from three statisticians building simple dashboards in R into an enterprise team delivering production Shiny systems that support real clinical and operational decision-making. This talk shares lessons learned from scaling open-source tools in a highly regulated healthcare environment, where data are siloed, workflows are complex, and trust matters. I’ll discuss how we moved from ad-hoc dashboards to governed, maintainable applications using R, Shiny, REDCap, and Posit Connect, and what it took organizationally to make the shift succeed. Attendees will leave with concrete patterns for building credibility and responsibly scaling R-based systems in high-stakes settings. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/iKbzqYUEzMg)

    

### From chats to workflows to “agents”: Demystifying LLM jargon by example 

💬 Speaker(s): Timothy Keyes 

 📝 Abstract: 

If the phrase "agentic AI" has ever made you scratch your head (or roll your eyes), this talk is for you. The AI field is awash in jargon that sounds precise but isn't—and when every technology is branded as an "agent" or "agentic," it’s pretty hard to know what anyone is talking about. So, let's fix that. In this gentle, no-experience-required introduction to LLM systems, I'll demystify the jargon by building up from first principles. Using a single running example—turning messy clinical notes into a structured summary—we'll walk through three levels of LLM system design: conversations, workflows, and agents. You'll leave with a better understanding of agentic design patterns and how to try them out for yourself. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/GizZ2d0ZUC4)

    

### From Dplyr to Polars: Migrating Tools & Languages While Maintaining the Tidy Model 

💬 Speaker(s): Tyler Riccio 

 📝 Abstract: 

Many data practitioners who learned analysis through R’s dplyr, discover that moving to Python can feel like losing a native language. I certainly felt that way, and my colleagues tend to echo the same sentiments. Learning new syntax is easy, but porting the mental model the tidyverse provides was the real challenge. In this talk I describe my personal migration from dplyr to Polars and how I rebuilt the mental model in a new ecosystem. I draw on my personal opinions and experience, the thoughts of colleagues, and the objective differences in technical goals and specifications. The goal of this talk is to show data practitioners how to preserve the workflows they loved in dplyr with the execution model of polars in python. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/iSZzO4YhHo4)

    

### From internal scripts to public portfolios: building an open source program at Dow 

💬 Speaker(s): Anatoliy Sokolov 

 📝 Abstract: 

Dow's Citizen Data Science community is putting R and Python into the hands of chemical researchers across the company. As these data science workflows matured, we saw an opportunity: share our general-purpose tools with the broader community through an open source release program. This talk walks through how we built that program -- the policy, the legal review process, the release checklist -- and piloted it with six R packages for statistical analysis and experimental design. Attendees will leave with a practical playbook for standing up an open source release program at organizations where one doesn't yet exist. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/z40ArbpIxCg)

    

### From Programming Alone to Programming and Prompting: Teaching Bilingual AI-Enabled Data Science with Positron and Quarto 

💬 Speaker(s): Derrick Cogburn 

 📝 Abstract: 

Most courses teach R or Python. I teach both—in the same Quarto documents, using Positron. Students start with parallel tracks (bag-of-words, NLP in both languages), then shift mid-semester to integrated workflows: R for preprocessing, Python for transformers. But I've moved beyond programming alone. Prompt engineering starts week two. GitHub Copilot and Positron Assistant are available from day one, with prompting exercises in every lab. These bilingual, AI-augmented skills are essential. One surprise: students with no prior programming experience end up more bilingual than those who arrive knowing one language. No home base to retreat to. I'll share what's working, what's not, and how Positron and Quarto make this practical. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/WaISaMciSmw)

    

### From Tribal Knowledge to Trusted AI in Pharma 

💬 Speaker(s): Tanya Cashorali 

 📝 Abstract: 

This talk showcases how to build a defensible competitive intelligence platform for pharma by turning LLM outputs into governed, auditable, reusable insights. The pipeline runs natively in Snowflake and is exposed through REST APIs, making it language agnostic so R, Python, or any client can connect. We cover LLM classification, domain entity extraction, semantic caching with embeddings, knowledge graph execution, and source-aware retrieval from PubMed and ClinicalTrials.gov. A Shiny app on Posit Team demonstrates how governed apps sit cleanly on shared services while remaining flexible and scalable. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/MyLthvogWhU)

    

### Hello, robot: Introducing humans to LLM’s 

💬 Speaker(s): Kristin Bott 

 📝 Abstract: 

You know that AI can be transformative when used correctly, but how do you train your team – or organization – to be effective AI users? Last year we tackled this problem through a course that built foundational LLM skills for staff at Posit. By focusing on learner curiosity, personal experience and experimentation, we helped teams across the organization develop relevant skills with AI tools. In this talk, I'll share some details of our approach, lessons we learned, and ideas on how to scale this type of learning within an organization; I will also debut a publicly-accessible version of the course. 

📁 [Slides](https://github.com/RhoBott/posit-conf-2026) | [Curriculum](https://github.com/posit-dev/ai-intro) | 📹 [YouTube Link](https://youtu.be/vnpVMZjSEIk)

    

### High Quality R/Shiny Apps at Scale: Lessons from DaVinci’s Modular Framework 

💬 Speaker(s): Isabel Glauss 

 📝 Abstract: 

Scaling R/Shiny apps is hard: code gets duplicated, UX becomes inconsistent, and validation is expensive. With DaVinci, a Shiny framework for exploring clinical trial data, we address these issues through a modular approach. DaVinci provides reusable, qualified modules that follow shared standards for structure, interfaces, testing, and performance. This talk shows why modularity works at scale, how it speeds up delivery and improves quality, and how module developers, app creators, and app users work together to build robust apps. Attendees will learn practical patterns to improve consistency, maintainability, and validation effort – applicable to any team building many Shiny apps, not only in pharma. 

📁 [davinci](https://github.com/Boehringer-Ingelheim/davinci) | 📹 [YouTube Link](https://youtu.be/dmZezb4E_IY)

    

### How I Automated My Job, Cashed Out and Developed 6-Pack Abs Using AI! 

💬 Speaker(s): Nate Mockler 

 📝 Abstract: 

It's hard to balance the skepticism that comes from the assault of social media-based AI hype with the fear of missing out and becoming obsolete. Am I falling behind? Can AI do all my coding better than I can? Who is this Lang and why do I keep hearing about their chain? We've all been in meetings where management wants to see ROI from AI investments, and we've all had to navigate vendors promising the world and coming up short. In this talk, I will give some actionable insights for navigating the fast-paced space, some pitfalls that I've experienced and how to extract true value from the perspective of an average data scientist at a pharmaceutical company just trying to level up his kid's college fund. 

📁 [Repo](https://github.com/Nate884/PositPresentation2026) | 📹 [YouTube Link](https://youtu.be/8eJdfCRZW-E)

    

### How Shiny changed data analysis at the Metabolism Center 

💬 Speaker(s): Morten Dall 

 📝 Abstract: 

Scientists in metabolic research increasingly rely on technologies measuring thousands of targets simultaneously, but many are still limited to analyses in spreadsheets Introducing Shiny transformed how our center works with data: an ecosystem of apps now gives researchers tools that once required coding, enabling faster exploration and richer insights. Data can be easily visualized with datasets from other researchers, allowing analysis in a broader context. Junior researchers are building new apps, sharing their analysis pipelines with the world. I will share some of our success stories, and highlight the packages we use to make apps fast, interactive, and intuitive. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/sQ_0EYUcXIw)

    

### I Didn't Abandon R—I Added Python: My Story of Growing Without Starting Over 

💬 Speaker(s): Bilikisu Wunmi Olatunji 

 📝 Abstract: 

I built my consulting career with R. It helped me deliver analyses, dashboards, reports, and models that clients trusted. Then I started seeing opportunities that were a perfect fit for my experience—but they expected Python. Like many people, I told myself I wasn't ready.
This talk is the story of how I stopped letting a programming language define my professional identity and started building on what I already knew. Through a real consulting project—not a code walkthrough—I’ll share the practical playbook that helped me transition confidently: Wrap → Validate → Swap. Along the way, I'll show how lightweight metric contracts and golden datasets helped me keep results consistent while working across R and Python.
You'll leave with practical ideas for expanding your opportunities, navigating mixed-language environments with confidence, and growing your career without feeling like you have to start over. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/8G3UL5mhbdA)

    

### Inbox Insights with ellmer and Posit Connect 

💬 Speaker(s): Tino Ntentes 

 📝 Abstract: 

A demonstration of how to build a reliable workflow for automated metric reporting using AI agents when you don't have access to a formal context management system. The talk details a system designed to prevent AI analysis errors by providing the agent with a context archive, including data dictionaries, business logic through prewritten 'house recipe' functions, and an MCP REPL for safe, unsupervised code execution. Included is a walkthrough of the complete lifecycle: generating an automated report via R Markdown, utilizing a feedback app to correct AI interpretations of data, and providing stakeholders with a Shiny-based chat application for deeper investigation. The entire workflow is orchestrated and scheduled using Posit Connect to ensure consistent delivery of business-critical insights. 

📁 [Repo](https://github.com/ntentes/inbox-insights) | 📹 [YouTube Link](https://youtu.be/dYnHbyyZq4A)

    

### Influence with Quarto: Designing Reports That Drive Decisions 

💬 Speaker(s): Paula Lopez Casado 

 📝 Abstract: 

Most people using Quarto already know how to render documents. This talk focuses on what comes next: elevating Quarto reports through design, layout, and narrative. Using a realistic example report, I’ll show how styling, visual hierarchy, and thoughtful structure can transform a technically correct analysis into a compelling story for decision-makers. The goal isn’t more code, but better communication: using the right data storytelling, CSS, and ggplot to create reports that feel intentional, polished, and impactful. Attendees will leave with concrete ideas to push their own Quarto reports beyond defaults. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/SgrrpsQZsfY)

    

### Interpretable NLP for Clinical Imaging: Using tidymodels and Lasso-Regularized Text Models to Classify Pleural Effusion Impressions in R 

💬 Speaker(s): Kaitlyn Housel 

 📝 Abstract: 

Clinical imaging reports contain critical diagnostic information, but their free-text format limits large-scale analysis. This talk presents an interpretable NLP pipeline built in R using tidymodels and lasso-regularized logistic regression to classify radiology impressions for pleural effusion. To improve clinical usefulness, I developed complementary functions that extract structured signals for effusion size and loculations, reducing ambiguity and strengthening model performance. The workflow emphasizes reproducibility and auditability, combining sparse text features with domain feature engineering. Attendees will learn a practical approach for modeling clinical text and strategies for augmenting statistical models with rule-based logic. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/dnzHurLKzcg)

    

### It Worked Great Until I Left 

💬 Speaker(s): Ben Haffly 

 📝 Abstract: 

Recently I completed a project that I was really proud of. It worked great, and stakeholders were happy. Then I went on paternity leave, and the process I had built proved to be too complex to be handed off: everything broke. The underlying data wouldn't populate and the report wouldn't run. It took me returning to work to get everything back up and running.

This is a cautionary tale of how I let complexity creep in, how defaulting to familiar tools made my system harder to maintain, and how stepping back allowed me to identify the right tool for the job and simplify things. It is a reminder to build for the future maintainer and to always listen to the voice in your head that says "there has to be an easier way to do this." 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/zXwD4a_Pxfg)

    

### Life after R4DS: How to take your R skills to the next level 

💬 Speaker(s): Kelly Bodwin 

 📝 Abstract: 

Picture this: You've taken that difficult first step into learning R, and you've worked your way through a course, workshop, or online textbook like "R for Data Science".  Your foundation is sold - but now what?

This talk will give you the resources you need to take your R skills to the next level.  First, I will discuss the three ABCs of pathways forward to Intermediate R: Analysis of complex data, Building professional deliverables, and Coding/programming.  

Then, I will share a new public course site designed for both classroom use and for self-guided learners. The course takes a "learn by doing" approach, with modular tracks structured around project that is completed progressively through hands-on exercises. 

📁 [Slides](https://kbodwin.github.io/Talks-and-Presentations/Posit_2026/Intermediate_R.html#/title-slide) | [Advanced R course materials](https://atheobold.github.io/advanced-R-website/) | 📹 [YouTube Link](https://youtu.be/OrWzaoLqyys)

    

### LLM-Powered Data Workflows: Structuring Inputs and Accelerating Insight 

💬 Speaker(s): Yasha Kaushal 

 📝 Abstract: 

As organizations scale, the bottleneck is rarely data availability — it’s operationalizing that data reliably. Automation demands structure, yet real-world inputs are inconsistent, and even clean datasets require time-consuming interpretation before decisions can be made. This session presents two production LLM-powered systems: one that semantically standardizes unpredictable raw datasets for downstream automation, and another that transforms structured survey data into executive-ready narratives and interactive insights. Together, they illustrate how LLMs can enable scalable, decision-ready data workflows across the lifecycle. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/mGe6Sghf3Q4)

    

### Lowering Cesarean Rates - Using Quarto to Create Scalable Performance Reports 

💬 Speaker(s): Rebecca Wardrop 

 📝 Abstract: 

Cesarean births can be lifesaving, but overuse carries health risks and financial costs. At the Obstetrics Initiative, we partner with 65+ Michigan hospitals to reduce unnecessary cesareans and improve maternal care. As Analytics Manager, I lead the development of performance reports built on near real-time EHR data to monitor trends, identify opportunities, and guide targeted support. We rely on Quarto to power scalable reporting pipelines and custom, one-off analyses. In this talk, I’ll share practical tips for using Quarto to build impactful analytics tools your stakeholders will actually use—and value. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/xHmfWChgpZo)

    

### Making the Impossible Possible: A Software-First Stack for Resource-Constrained Research 

💬 Speaker(s): Ran Li 

 📝 Abstract: 

At Drexel's Urban Health Collaborative, we study how climate change affects health across US and Latin American cities — complex work run by a small team with no enterprise budget. I'll share how Posit's code-first products took us from ad hoc data management to a software-first organization. Starting from RStudio, Quarto turned pipelines into reproducible notebooks and Positron opened the door to Python tools like dbt-DuckDB. That let us adopt analytics engineering, GitHub-driven development, and Notion for non-technical collaboration — shipping model-ready data fast. This code-first stack is ready for what's next: agentic AI. Attendees leave with a playbook for a lightweight data stack resource-constrained teams can adopt incrementally. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/rFQC9ePSWXw)

    

### MCP, or not MCP 

💬 Speaker(s): Neal Richardson 

 📝 Abstract: 

Model Context Protocol is a standard for defining tools that can be made available to LLMs and AI applications. There’s a lot of noise out there about what you should use to get the best results from AI, so in this talk, I will provide some guidance on when you should use MCP, and when you should reach for some other tool. I will describe cases where MCP is the right tool for the job, and when other things, like skills or other context files, are better. I will also devote attention to questions of security and authentication, which are important for MCP. Some critics of MCP have argued that they are risky, and I’ll discuss why. Then, I will show how you can use MCP in a way that actually improves your security and will delight IT admins. 

📁 [Slides](https://enpiar.com/mcp-posit-conf-2026/#/section) | [Connect MCP user guide](https://docs.posit.co/connect/user/mcp-servers/) | 📹 [YouTube Link](https://youtu.be/8FeioycK5bE)

    

### Never Block, Never Copy: mirai + mori from Shiny to the Cluster 

💬 Speaker(s): Charlie Gao 

 📝 Abstract: 

Most parallel R is batch-and-wait: send off your tasks, wait for the slowest — and you're locked out while it runs. In a Shiny app, every user freezes. There's a quieter cost: eight workers each need their own copy of your data, so a 200 MB data frame becomes 1.6 GB to serialize, move, and hold in RAM. Your laptop habits die at deployment.

This talk shows you how to fix both problems with two CRAN packages, mirai and mori, building a production-ready memory model for event-loop applications. mirai keeps the event loop moving: it processes results as they arrive instead of blocking, and it's first-class in Shiny. When many users show up at once,
mirai can put a hard cap on how much data waits in the queue. When that limit is reached, it hands back control to your app rather than freezing every session. mori, on the other hand, removes the pressure at source: put a dataset into shared memory once and every worker maps the same pages, so 200 MB per worker collapses to a 200-byte reference, with no changes to your downstream code.

The same app runs anywhere you have compute. A new HTTP launcher makes the cloud, Kubernetes, and Posit Workbench as easy to reach as your own servers over SSH or an HPC cluster through its scheduler, and moving between them takes a single line of configuration.

Scale further. Scale safely. Never block, never copy — from your Shiny app to your cluster. 

📁 [Repo](https://github.com/shikokuchuo/posit2026) | 📹 [YouTube Link](https://youtu.be/nGHa8MvyL_o)

    

### Nowcasting Pertussis Case Counts in Washington State 

💬 Speaker(s): Allie Warren 

 📝 Abstract: 

Pertussis is a highly contagious respiratory infection, but pertussis surveillance can lag by weeks due to delays between symptom onset and reporting and the need for case investigations, limiting timely outbreak response. Nowcasting—forecasting the present from incomplete data—addresses this gap by estimating the final case count for a given onset date.  At the Washington State Department of Health, we implemented a process to track the pertussis reporting delays and used the epinowcast R package to model current pertussis case counts. Nowcasting reduced the timeframe from 9 weeks for complete data to 2 weeks for reliable estimates, improving real-time awareness of pertussis trends, which allows for earlier interventions during outbreaks. 

📁 [Materials](https://github.com/DOH-PXL1303/DOH-ConferencePosters/tree/main/2026_Posit_Conference) | 📹 [YouTube Link](https://youtu.be/MO4EITa0St8)

    

### One Report, Many Audiences: Role‐Based Views in Posit Connect 

💬 Speaker(s): Inger Bergom 

 📝 Abstract: 

Harvard University’s decentralized structure creates diverse data needs across its many schools. Our central institutional research office uses Posit Connect to share data and reports, but not every person should see the same content. To address this, we published a Shiny app on Posit Connect that detects the logged‑in user and dynamically tailors what they see. This means that a single report can securely serve many audiences. This talk will walk through how the pieces fit together and offer a model for organizations seeking scalable, user‑aware reporting. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/W50iLDPyi9Q)

    

### Open Source Routing Analysis at Scale 

💬 Speaker(s): Gabriel Morrison; Aaron R. Williams 

 📝 Abstract: 

Routing analysis is critical for understanding access to government services. My colleagues and I researched how access to Social Security Administration offices might change if some offices were to close, which the federal government proposed last year. However, nationwide routing analysis presents challenges: Google Maps API is prohibitively expensive, and open source OSRM's online server is for demonstration only. In this talk, we'll share how we used R, bash, and Docker to deploy a local OSRM server for nationwide routing analysis, present our findings on office closures, and explain how we're leveraging this infrastructure to enable future research on service accessibility. 

📁 [Related research](https://www.urban.org/stories/mapping-drive-time-to-social-security-field-offices) | [Background](https://datacatalog.urban.org/data-at-urban/how-we-used-routing-analysis-map-access-social-security-offices) | 📹 [YouTube Link](https://youtu.be/GqSNPbQtVQY)

    

### ORCA: a collaboratively-built AI-powered Shiny app built on Posit Team 

💬 Speaker(s): Keaton Wilson; Michael Thomas 

 📝 Abstract: 

ORCA is KS&R’s internal Shiny application for AI-assisted coding of open-ended survey responses. Designed in concert with Ketchbrook Analytics, ORCA combines an intuitive front-end for job submission, response review, and code editing with a modular backend built on the Posit ecosystem. The system integrates a {golem}-based Shiny app, a plumber API for asynchronous processing, pins for versioned metadata, and scheduled batch workflows for logging and delivery. This talk showcases how thoughtful UI/UX design and Posit-based infrastructure work together to operationalize AI in a transparent, reproducible research environment. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/9ay5pcpNz8w)

    

### Outgrowing Spreadsheets: Rebuilding Research Data Collection with Shiny and Posit Connect 

💬 Speaker(s): Kelsey Chalmers 

 📝 Abstract: 

I’ll share how our nonprofit research team transformed a fragile, spreadsheet-based data collection process into a sustainable system using Shiny and Posit Connect. We publish a data set on 2,500 hospital financial assistance programs and how they collect medical debt from patients. Our team collected this data using Google Forms and sheets. It technically worked, but it was fragile, slow, and completely dependent on one person (me). When we finally got Posit Connect, we rebuilt the system based on three principles: structured data entry, automated validation, and recorded updates. This talk shares the before-and-after architecture and practical lessons for teams ready to outgrow spreadsheets and design sustainable workflows. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/jXfI-ueu2DA)

    

### Package Your Judgment, Keep Your Intent 

💬 Speaker(s): Mirian Lima 

 📝 Abstract: 

Judgment is the capacity; your creative process is its observable trace. Every conversation with your agent is exactly that — a trace. You're already sharing your expertise, every day, with an audience of one. The alternative: package your judgment, keep your intent. This talk shows what that means in practice. At the UN we packaged our methodological judgment as a portable kit: a Python package, an MCP server, and a skill set that turns a generic coding agent into an opinionated pair-analyst for self-service analytics. You'll leave with a simple framework for what to package and what to keep, a structural answer to 'won't this replace me?' (it doesn't), and two public-good reasons to share your judgment." 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/jidZyqZo3HY)

    

### Positron and the Three Bears: Teaching Python with Positron 

💬 Speaker(s): Marc Dotson 

 📝 Abstract: 

For polyglot data science, RStudio is too specific, VS Code is too general, but Positron is just right. However, it’s not without friction. With two years of experience teaching Python with Positron, I’ll discuss how Positron fits in the data stack and how it helps address the “three bears” of teaching Python:

1. Installing Python and managing virtual environments
2. Creating GitHub-friendly notebook workflows
3. Accessing scalable compute resources

I hope my experience with Positron can help other attendees in their professional and personal efforts as instructors and mentors. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/nD4aAgfc8OA)

    

### Positron Everywhere All At Once 

💬 Speaker(s): Isabel Zimmerman 

 📝 Abstract: 

A modern data science IDE has to feel the same wherever someone opens it. Data scientists move constantly between personal laptops, shared servers, containerized workflows, and the mix of cloud and on-prem environments that shape day-to-day work. The tools they rely on need to travel with them.

Positron, a next-generation data science IDE, is one of those tools. Deploying it means meeting people on the platforms they already use. In this talk, I'll share strategies for bringing Positron to academic settings, where instructors and students juggle personal machines, course JupyterHub deployments, and department servers. I'll walk through real examples of running Positron Server through JupyterHub via jupyter-server-proxy, configuring it for classroom use, and weighing the tradeoffs of each approach. You'll leave with practical techniques for common academic deployment scenarios and a clearer sense of where Positron fits today. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/2tiWQm6sjIw)

    

### Positron for Everyone: Organization-Wide Posit Tooling on Amazon SageMaker 

💬 Speaker(s): James Blair; Subodh Kumar 

 📝 Abstract: 

Unlock the full potential of your analytics team by deploying Positron as a managed, organization-wide environment within Amazon SageMaker Studio. This joint session with Posit and AWS explores how to provide analysts with a browser-based, scalable IDE equipped with R, Python, and Quarto, all while maintaining seamless AWS integration. We will detail the analyst experience, including built-in AI assistance via Bedrock-powered Posit Assistant, and provide technical insights for platform teams on managing deployments, licensing, and security at scale. Eliminate local environment friction and empower your organization with a unified, cloud-native workspace. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/AioAAR0IRSc)

    

### Positron Notebooks: Built Around How You Actually Work 

💬 Speaker(s): Nick Strayer 

 📝 Abstract: 

At this conference you will find no shortage of presentations on what Positron does, but I want to focus on the why of the Positron Notebook Editor. We talked to data scientists across a variety of data science teams about how they work in notebooks day to day. Those conversations shaped how we built the Positron Notebook Editor.
The goal is the feeling you loved in RStudio, where everything you need is right at your fingertips, extended into notebooks: the features you need where they feel natural. IDE features like the interactive data explorer and kernel-aware AI assistant live right inside your notebook workflow. We'll demo the full loop live: exploring data, visualizing it, and sharing results out to stakeholders. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/5hI-n8k9oiA)

    

### Prepare locally, run remotely: Easily scale Tidymodels on Databricks with sparklyr 

💬 Speaker(s): Edgar Ruiz 

 📝 Abstract: 

Historically, accelerating large grid searches meant moving to expensive grid computing or complex "do-it-yourself" Spark clusters. Even with the infrastructure, it usually required changing R code significantly to make it work. These barriers make it hard for a practitioner to justify the cost of money and effort in their daily work.

Today, Databricks has made high-performance Spark clusters easy to manage. In this session, we demonstrate how to off-load tuning jobs from a local R session to Databricks. Using the exact same Tidymodels objects, sparklyr automatically performs model evaluation in a parallel and distributed manner. Practitioners can now easily accelerate large grid searches at scale without refactoring. 

📁 [Article](https://spark.posit.co/deployment/databricks_tune_tidymodels.html) | 📹 [YouTube Link](https://youtu.be/UDHNZYEHVBM)

    

### Principles for Effective Interactive Visualizations 

💬 Speaker(s): Ryan Yen; Dylan Wootton 

 📝 Abstract: 

Many interactive visualizations start from what libraries make easy like allowing hovering, brushing, and zooming rather than what analysis actually needs. The result is dashboards that look interactive but rarely change how people think about their data. This talk presents principles for designing meaningful interaction: how to identify which dimensions reward interactivity, how affordance design shapes user behavior, and how interactive composition can deepen exploration. We ground these ideas in live notebook examples and introduce vibewidget, an open-source Python library built on anywidget, that uses natural language to rapidly prototype interactive visualizations, making it practical to test and refine interaction ideas in real time. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/SzgWksao03c)

    

### Public Policy in the Age of Demographic Uncertainty 

💬 Speaker(s): Aditya Gadkari 

 📝 Abstract: 

This talk showcases a dashboard that creates demographic projections for regions across the United State of America to help drive impactful policies aimed at creating better human outcomes. The tool leverages the power of spatial statistics in R, Shiny, and the Apache Arrow ecosystem to efficiently provide regionally specific insights.

Forecasts and projections are always challenging, however federal policy uncertainty and an ongoing erosion to data quality are impeding our ability to plan for the future. This talk discusses the headwinds to demographic data creation and dissemination at the federal level and the implications this could have for local jurisdictions to provide key services to their communities. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/SlZCDPCT2lQ)

    

### Quack to the Future: Building Traceable Data Lakehouses with DuckLake in R 

💬 Speaker(s): Travis Gerke 

 📝 Abstract: 

Modern data pipelines need more than clean outputs: they need a paper trail. This talk introduces two R packages to help you build a lakehouse stack using DuckLake for transactional storage and dplyneage for column-level lineage tracking. We'll walk through a medallion architecture (bronze → silver → gold) built with dplyr familiar workflows, where every table write is versioned with author and commit message. You'll see how to visualize lineage flows across pipeline layers, time-travel back to earlier table versions, and audit exactly how your data changed and why, all without leaving R. 

📁 [Materials](https://tgerke.github.io/quack-to-the-future) | 📹 [YouTube Link](https://youtu.be/6WXJiozlzS4)

    

### Quarto + Accessibility + You 

💬 Speaker(s): Charlotte Wickham 

 📝 Abstract: 

New accessibility requirements from your organization might feel like a barrier between you and the tools you rely on. The irony? Accessibility is about removing barriers between your work and the people who need it. Fortunately, the landscape for Quarto users is rapidly improving.

In this talk, I'll share what's new in Quarto and related tools that make producing accessible documents easier than ever. You'll learn what you need to know as a Quarto user to ensure your work reaches everyone who needs it. 

📁 [Slides](https://charlottewickham-quarto-accessibility-you.share.connect.posit.cloud/#/title-slide) | 📹 [YouTube Link](https://youtu.be/O_e5zjmKoRg)

    

### Quarto Hub: Collaboratively edit, create, and share documents 

💬 Speaker(s): Carlos Scheidegger 

 📝 Abstract: 

Quarto Hub is a new open-source and hosted platform from Posit. In Quarto Hub, you can create, edit, comment on, and publish your Quarto projects (single documents, presentations, websites) collaboratively. In this talk, we will give an overview of how it works, and how Quarto Hub interacts with existing code-first practices and text-based workflows. We will show how the architecture of Quarto Hub allows a variety of use cases, including (if time permits) integration with RStudio, Positron, and Posit AI.

(And yes, this is me playing both guitar parts in this, cf Hadley house rules) 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/HCClJdFoRaA)

    

### Quarto Notebooks and Literate Programming in Positron 

💬 Speaker(s): Jonathan McPherson 

 📝 Abstract: 

Quarto Notebooks, a new Positron feature, give you access to Jupyter's literate programming features without losing any of the benefits of working with plain text for editing, versioning, and collaborating. They are a natural evolution of the R Markdown Notebooks feature in RStudio into the modern, multi-lingual environment of Quarto and Positron. In this talk, I'll introduce this new way of working, and describe both its similarities and differences to its predecessor in RStudio. Finally, we'll spend some time comparing the different tools for literate programming in Positron, their tradeoffs, and how to choose the right one. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/SXHbFk3ZXWc)

    

### Quarto Wiki Chatbot 

💬 Speaker(s): Aliza Samad; Sofia Lendahl 

 📝 Abstract: 

After a year of compiling onboarding, technical, and other documentation into a centralized Quarto Wiki, NASA’s People Analytics team still struggled to quickly search for needed information. We developed an integrated chatbot, which surfaces and cites relevant content to answer user questions - processing QMD files into a vector database, developing a Python RAG pipeline, and embedding an R Shiny chat window into the Quarto site’s interface. To reduce latency and long-term LLM costs, DuckDB caches and scores prior query-response pairs for selective reuse. The system can be deployed on Posit Connect or run locally, illustrating a reproducible workflow for interactive, AI-assisted documentation. Presented by: Aliza Samad and Sofia Lendahl. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/IX2gAgYnfrw)

    

### Repotting and propagating my Shiny houseplant 

💬 Speaker(s): Libby McKenna 

 📝 Abstract: 

My Shiny app started out as a single seed: one app.R. Its quick growth became restricted by its tiny pot as features tangled together. So, I repotted my app.R file into 11 modules to organize my UI and server logic. My Shiny plant kept growing, but with better structure. To share my thriving plant with friends and clients, I learned how to propagate cuttings to create new, similar apps by turning it into a package. This let me reuse the core code across apps, while making pieces customizable. To update calculations or aesthetics, I now update the package code once, rather than editing 10 different apps. This talk will walk through the app growth cycle, what triggers each step, and how to repot and propagate without killing your Shiny plant. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/nB7_GxeK_Vg)

    

### Reusing 'ggplot2' code: how to design better plot helper functions 

💬 Speaker(s): Cynthia Huang 

 📝 Abstract: 

Creating 'ggplot2' helper functions can help avoid repeatedly copying and pasting long and complex 'ggplot2' code chunks. However, if helper functions are not carefully designed, the initial convenience can often turn into frustration. While helper functions can reduce the amount of code needed to remake a complicated plot, they often mask the underlying layered grammar of graphics, complicating further customisation and tweaking of the plot. This talk addresses how to design effective 'ggplot2' plot helper functions that maximise reuse convenience whilst preserving access to the elegant flexibility of layered plot composition. 

📁 [Repo](https://github.com/cynthiahqy/positconf2026) | 📹 [YouTube Link](https://youtu.be/pmRyb2ns2Dc)

    

### Roll for Wisdom: What AI Gets Wrong About Data Analysis 

💬 Speaker(s): Max Kuhn 

 📝 Abstract: 

AI tools have been excellent for writing software. We can turn an agent loose and feel relatively confident that we can achieve a good result since we can verify changes via unit tests. 

However, it often falls flat for some types of data analysis. I think the reason is a lack of understanding of what a bad idea is and other aspects of common sense. The situation is similar to D&D's conceptions of intelligence versus wisdom: raw facts versus reason. 

I'll give some examples of: poor data analysis choices, information leakage, and overfitting to its training set. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/mQtkfm5Ba3g)

    

### Running a software department in times of agents 

💬 Speaker(s): Wojciech Gajewski 

 📝 Abstract: 

This abstract might be written by some LLM tool. The majority of the work we used to do is different right now. The challenges my team faces in February might be quite different in September.

I'm the Head of Delivery at Appsilon, which means that I take care of a team including Delivery Managers, R and Python devs across dozens of projects. My daily work is heavily affected by the AI revolution: I react to the expectations that "vibe-coding" will do the job, handle recruitment fraud attempts, and oversee building complex-packages-specialized AI agents.

The audience will have the opportunity to hear my experiences on how AI works on scale, from the front-line perspective of a company for which leveraging AI properly is an existential challenge. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/GkkDkRRRrHA)

    

### Say Yes to the Request - From Helping One to Empowering Many 

💬 Speaker(s): Becca Krouse 

 📝 Abstract: 

R adoption surged when we embraced one rule: say yes to every question and turn each insight into something that lasts. To hit GSK’s 50% R-by-2026 goal, STARburst—a small team of R experts—opened a helpdesk focused on high-touch support. Each interaction followed a deliberate user journey: we met people where they were, unblocked the immediate task, then used that same moment to teach reusable habits for open-source ways of working. In parallel, we logged every learning and gap, turning recurring issues into R and Quarto assets: daily blogs and FAQs first, then example libraries, hardened guidance, and improved R packages. Attendees will see how bite-sized, one-to-one help compounds into organization-wide R capability for the long haul. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/IVJys_aeX3A)

    

### Shift-left for more accessibility 

💬 Speaker(s): Björn Fisseler 

 📝 Abstract: 

Quarto lets authors produce reports, slides, and dashboards from plain-text source files, but these outputs aren’t accessible by default. This talk presents practical workflows, tools, and design guidelines to build accessible Quarto content from the start. I cover the POUR principles, semantic document structure, accessible tables and figures, alt-text strategies for plots, and comparisons of R packages and AI-assisted approaches for generating descriptions. Attendees will leave with a checklist, examples, and methods for manual and automated accessibility testing to integrate into reproducible workflows. 

📁 [Slides](https://2026positconf.bfisseler.de/#/title-slide) | 📹 [YouTube Link](https://youtu.be/EimkFQ8knuQ)

    

### Shiny design: Where humans and AI disagree 

💬 Speaker(s): Karan Gathani 

 📝 Abstract: 

AI can generate Shiny dashboards, grade visual quality from screenshots, and tweak their own code. But do they actually like the same designs people do? We pitted automated visual scores against blind human rankings across dashboards built by different models, frameworks, and prompts. I'll share where machine taste matches human judgment, where it completely falls off, and what these gaps tell us about visual design. Finally, we'll look at how human input can spot the flaws in automated scoring so we can build far better AI evaluators. 

📁 [Repo](https://github.com/karangattu/shinygen) | [Slides](https://canva.link/64jrxv5w33a9dts) | 📹 [YouTube Link](https://youtu.be/DqLB6ae6lSo)

    

### Slideware Is Dead - Long Live Quarto 

💬 Speaker(s): Emil Hvitfeldt 

 📝 Abstract: 

There have been, over the years, many reasons why one would use PowerPoint, Canva, and Keynote over Quarto for making slides.

Despite many of the core features from quarto, such as code results and humanly readable file formats, there are still some tactile elements that 
makes slideware favourable to the code-focused Quarto slides.

This will go over the changes in Quarto itself and the slide-specific features that make the experience of creating slides in Quarto just as nice as in any other software.

This includes, but is not limited to: allowing you to move and center images, add arrows, and fix typos directly in the slides. 

📁 [Slides](https://emilhvitfeldt.github.io/talk-quarto-editable/#/section) | [Repo](https://github.com/EmilHvitfeldt/talk-quarto-editable) | 📹 [YouTube Link](https://youtu.be/eOrS_Krc0iU)

    

### SQL as a first-class language in your data science IDE 

💬 Speaker(s): Julia Silge; Brian Lambert 

 📝 Abstract: 

Data scientists spend a lot of time and effort writing SQL, yet most data science environments treat it as an afterthought or a separate workflow, forcing you to switch tools, copy results between windows, and lose context along the way. In this talk, learn how Positron brings SQL into the same environment where you write Python and R code. We’ll walk through connecting to databases, writing queries with intelligent code completion, executing SQL in a dedicated console, and exploring results in the Data Explorer. You’ll see how keeping SQL alongside your other data science work reduces friction and errors. This talk is for data scientists and analysts who regularly query databases and want to stop context-switching between tools. 

📁 [Materials](https://juliasilge.github.io/posit-conf-2026-sql-in-positron/) | 📹 [YouTube Link](https://youtu.be/1588ST2Ew5E)

    

### SQL Without Writing SQL: dbplyr for Serious Shiny Apps 

💬 Speaker(s): Brendan Broderick 

 📝 Abstract: 

You don't need to be an SQL expert or a DBA to build high-performance Shiny apps on large datasets. With dbplyr, you can write familiart dplyr code while it translates your pipelines into optimized SQL beind the scenes. In this talk we will explore how integrating Shiny with Postgres SQL and how the dplyr you write today can translate to better performing applications. We will cover practical patterns to keep computation in the database to create production-ready apps without leaving R. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/DIIVV3PPVBA)

    

### Staying Organized Across Machines: Practical Workflows for Data Scientists with Busy Brains 

💬 Speaker(s): Morgana Kinlan 

 📝 Abstract: 

Data science work can be chaotic even on a good day — and when you’re juggling multiple clients, multiple machines, and an ADHD brain, organization becomes mission‑critical. In this talk, I’ll share a cognitive‑friendly workflow built around Obsidian, Git, and reproducible R and Python projects that helps me stay focused and consistent across contexts. I’ll walk through how I manage cross‑machine notes, secure client information, integrate Obsidian tasks with Outlook calendars, and use Templater and backlinks to keep fast, messy notes connected to long‑term structure.Attendees will leave with lightweight, copy‑ready templates and habits they can use to stay organized — even when balancing complex projects, clients, and busy brains. 

📁 [Repo](https://github.com/mkinlan/Staying-Organized-Across-Machines) | 📹 [YouTube Link](https://youtu.be/5wckGVW3Kxs)

    

### Teach Once, Use Often: Building AI Skills for Data Analysis 

💬 Speaker(s): Tyson Barrett 

 📝 Abstract: 

AI tools are increasingly part of the modern analyst's workflow—but generic prompting only gets you so far. Skills are structured prompts that teach an AI how to operate within a specific analytical context. In this talk, I'll walk through what skills are and why they matter, how to build one from scratch, and where to find community skills across Posit and other repositories. Along the way, I'll argue that developing a skill isn't just about configuring an AI—it's a valuable exercise in clarifying your own priorities, best practices, and standards for success. Rather than removing the analyst from the process, it can put them front and center. This talk will focus on the analyst and how they can use these tools to improve their work. 

📁 [Slides](https://tysonbarrett.com/assets/posit26/posit2026.pdf) | 📹 [YouTube Link](https://youtu.be/k8pna0BlHGU)

    

### Template → Package → App: Meeting Users Where They're At 

💬 Speaker(s): Jadey Ryan; Tanya Shapiro 

 📝 Abstract: 

We built a reporting workflow to help farmers turn complex soil health data into useful management decisions. What started as a Quarto template for one specific project became the {soils} R package for other coders, and eventually Dirt Data Reports, a Shiny app for people who don't code. This talk is about what we learned while lowering barriers at each step. Building for the user means choosing the right level of flexibility, abstraction, and complexity for the people you're trying to reach. The goal isn't to create one perfect tool; it's to meet users where they're at. 

📁 [Slides](https://jadeynryan.github.io/posit-conf-2026/#/title) | [Repo](https://github.com/jadeynryan/posit-conf-2026/) | [{soils} R package](https://wa-department-of-agriculture.github.io/soils/) | [Dirt Data Reports Shiny app](https://wsda.shinyapps.io/dirt-data-reports/) | [Jadey's posit::conf(2023) talk on parameterized Quarto templates](https://jadeyryan.com/talks/2023-09-25_posit_parameterized-quarto/) | 📹 [YouTube Link](https://youtu.be/EIFKJiT8Fu0)

    

### The Design of Everyday R Functions 

💬 Speaker(s): Jon Harmon 

 📝 Abstract: 

You might think "design" only applies to physical objects or visual interfaces like Shiny apps. But as Don Norman noted in The Design of Everyday Things, "all artificial things are designed." If users struggle with your code, it's a design flaw, not human error. Fortunately, good design isn't just for designers.

In this talk, I'll show you how to make your R functions easier to use. You'll learn how to better signify what a function does, how to be forgiving when users are a bit sloppy, and how to clearly explain what to do when your code can't fix a problem for them. I'll also equip you to teach AI agents to follow these principles, making your R functions easier to use even if you're the only user. 

📁 [Slides](https://stbl.wrangle.zone/slides/everyday.html#/title-slide) | 📹 [YouTube Link](https://youtu.be/Fj-CXU6O7jw)

    

### The modern tool builder: CLIs, agents, and PEP 723 

💬 Speaker(s): Jeroen Janssens 

 📝 Abstract: 

Being able to write R or Python scripts is an incredibly useful skill, allowing you to automate nearly any task imaginable. However, with a bit of extra effort, those brittle scripts can be transformed into robust, reusable tools. In particular, tools that you can run from the command line or that can be run by coding agents. Future-you will thank you for making the extra effort.

In this talk, we will explore why you should graduate from writing scripts to building tools, particularly command-line interfaces (CLIs).

CLIs have been around for over 50 years. Thanks to the rise of coding agents, being able to understand and use the command line is now more important than ever. I'd say there are three reasons for this. First, coding agents rely on CLI tools such as find, grep, and git (and maybe yours!). Second, some coding agents, such as Claude Code, are themselves CLI tools that you can incorporate into your scripts. Third, agents are actually really good at helping you to build your own tools, so if you use them there's really no excuse anymore. 

📁 [Repo](https://github.com/jeroenjanssens/peek) | 📹 [YouTube Link](https://youtu.be/a9gMucC9wF8)

    

### The NASA Earthdata Cloud Cookbook: A Quarto Collaboration Story 

💬 Speaker(s): Andy Teucher 

 📝 Abstract: 

A shared problem can help unite people to work together for a common solution, which they can then adapt to address further needs. NASA Earthdata staff manage over 100 petabytes of data and create tutorials to help scientists access these data with code. Since 2021, Quarto has helped NASA Openscapes mentors solve a shared problem by being a place to unite and build tutorials together, creating a “Cookbook” of Python and R tutorials with less redundancy – and help establish open source practices across a government agency. We'll share how over 5 years of Cookbook collaboration and governance have shaped these mentors' workflows, letting them focus on what matters: helping scientists work with NASA Earthdata efficiently. 

📁 [Slides](https://andyteucher.ca/nasa-cookbook-posit-conf-2026/#/title-slide) | [Repo](https://github.com/ateucher/nasa-cookbook-posit-conf-2026) | 📹 [YouTube Link](https://youtu.be/pjQeUTvKcio)

    

### The Shiny AI Stack: shinychat, querychat, and the LLM Plumbing Beneath 

💬 Speaker(s): Garrick Aden-Buie; Carson Sievert 

 📝 Abstract: 

LLM-powered chat is becoming a core pattern in modern Shiny apps, but building a good chat experience (i.e., streaming, history, file attachments, editing, cancellation, etc) — is harder than it looks. In this talk, we'll tour the Shiny AI stack: shinychat's new getting-started API, which gives you a polished chat UI with all of these niceties out of the box, and the lower-level plumbing beneath it (ellmer and chatlas) that handles the connection to the LLM. We'll also see how these building blocks power domain-specific applications like querychat, and why they're designed to be general enough for essentially any LLM-powered Shiny app. Examples in R, with Python equivalents available for everything we'll cover. 

📁 [Slides](https://talks.cpsievert.me/20260914/) | 📹 [YouTube Link](https://youtu.be/pKkFdzqRakE)

    

### The Tableau Plateau: From Dashboards to AI-Ready Data Products 

💬 Speaker(s): Blake abbenante 

 📝 Abstract: 

At Suffolk, we hit a “Tableau plateau.” Our team had split into two tribes: point-and-click dashboard builders and code-first data scientists. BI tools felt faster - but capped our technical ceiling. By standardizing on Shiny, using Git-backed deployment for Posit Connect, and leveraging AI coding agents like Positron Assistant, we flipped the equation. With Shiny modules and brand.yml providing guardrails for developers and agents, we standardized structure, styling, and patterns. Code not only surpassed point-and-click tools in speed - it produced extensible products built for ML and AI integration. This shift unified our team and transformed dashboards from reporting artifacts into AI-ready data products. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/CxKvqLoUAgQ)

    

### The Unreasonable Effectiveness of Quarto 

💬 Speaker(s): John Paul Helveston 

 📝 Abstract: 

Quarto markets itself as a publishing framework. But at its core, Quarto is an abstraction layer separating *content* from *format* — a distinction that turns out to be remarkably powerful in the era of AI agents. When an LLM generates a document, content and structure emerge together in a single probabilistic pass, but nothing in that output is guaranteed. Quarto's code-at-render-time model solves this by letting the LLM build the structure while allowing the content that must be exact to be rendered deterministically from data files. The result is reproducible and auditable output that stays correct as your content changes, without needing to re-prompt models. This talk brings the agent + Quarto workflow to life with concrete examples, from a simple one-page PDF to a fully interactive multi-page dashboard integrating JavaScript libraries, Shinylive, and React, showing how asking an LLM for a qmd file instead of a finished document dramatically reduces token overhead while producing more dynamic, trustworthy, and maintainable output. 

📁 [Slides](https://jhelvy.github.io/2026-posit-conf-quarto/#/) | [Source](https://github.com/jhelvy/2026-posit-conf-quarto) | [Vehicle Trends dashboard](https://github.com/vehicletrends/dashboard) | [Penguins dashboard](https://github.com/jhelvy/quarto-dashboard) | [vehicletrends.us](https://vehicletrends.us/) | 📹 [YouTube Link](https://youtu.be/7A30QYjtkJo)

    

### Three Agents, Two Mistakes, or Designing for LLM-Assisted Data Analysis 

💬 Speaker(s): Sam Clark 

 📝 Abstract: 

We've built three data science agents at Posit over the last eighteen months, each one a correction of the last. Positron Assistant was focused just on writing code itself, and so was too rigid to keep up with the iterative work of data science. Databot lacked the depth needed for start-to-finish workflows because it was an expert in one thing, exploratory data analysis. Posit Assistant is what we built once we understood what we needed both: a fast, flexible coding agent that is also an expert in data science.
This talk is about the design decisions in between each iteration, and why the harness around a model matters more than the model inside it. Each mistake taught us part of why: every data science feature we added to a generic coding agent made that agent harder to change, and an agent's autonomy is only as good as what it has access to.
The demos are in Positron; the principles aren't. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/gPQrykjh58U)

    

### Trust in the Cloud: Secure Deployments and Effortless AI Access 

💬 Speaker(s): Alex Chisholm 

 📝 Abstract: 

Data science professionals and their teams face growing governance questions. What's been deployed, where the data lives, and which models have seen it. At the same time, they - and the system admins watching over it all - want the ease and speed that cloud deployments promise. Too often, speed and governance get treated as opposing goals, but they don't have to be.
In this talk, we'll show how Connect Cloud and a Posit AI subscription are built to deliver both. Connect Cloud, now through its first SOC 2 Type 1 audit, lets you publish from RStudio, Positron, GitHub, or the command line, with scheduling and custom domains that empower everyone without the infrastructure overhead. A Posit AI subscription powers Posit Assistant and Next Edit Suggestions with a curated set of validated models, plus Zero Data Retention coverage and full control over your data so that speed and trust don't have to be a tradeoff.
Not every organization can operate entirely in the cloud for every use case. But for the teams who can, we want to offer the easiest, safest choice possible. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/QTHsr2Gfm_E)

    

### What context do your AI agents actually need? 

💬 Speaker(s): Sharon Wang 

 📝 Abstract: 

Context window! AGENTS.md! Custom instructions! Agent skills! Max tokens??

If you use AI agents in your data science work, you've probably heard tips about these things and already use some of them. But does it actually feel like your agents have the context they need about your data, packages, and analysis? Or do you find yourself re-explaining your data, spending more time editing agent output than doing the actual task, or using up tokens faster than you'd like?

Drawing on experience building Positron's agent features, this talk covers how to manage context: what kinds matter (from data to project structure), how to include them (files you write in advance vs. fetching info on the fly), and how to get results you don't have to rewrite. 

📁 [Slides](https://sharons.site/speaking/slides/posit-conf-2026) | [Blog post](https://blog.sharons.site/what-context-do-your-ai-agents-actually-need) | [Links](https://sharons.site/links/) | 📹 [YouTube Link](https://youtu.be/c6bGnfZYfII)

    

### When English Is Second, R Comes First 

💬 Speaker(s): Hamid Shafiezadeh 

 📝 Abstract: 

English is my second language, and for years that meant hesitation in professional settings. I often had strong ideas but not always the words. In R, I found fluency. Through tools like ggplot2, Shiny, and Quarto, I discovered a language of precision where data visualization and interactive workflows communicate ideas clearly. This talk explores how the R ecosystem becomes more than a toolkit — it becomes a platform for confidence, community, and expression, showing how code can serve as a powerful medium for communication, not just computation. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/Vc08hSAxqgo)

    

### When the data doesn’t fit the question 

💬 Speaker(s): Kelli Goggans 

 📝 Abstract: 

As the largest public funder of biomedical research worldwide, the National Institutes of Health has a responsibility to track the impact of its funding. An important metric for impact is research publications; however, publication databases are used across the scientific community without consideration of their integrity. These publication databases were often created prior to the development of fair data practices; therefore assessment of their current data integrity is critical. I assessed the data integrity of these databases using R and the tidyverse. I developed techniques for defining limitations, identifying standards, and refining analysis to ensure these databases are reviewed with integrity and used to their fullest potential. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/73cr063KsQs)

    

### Where Do Notebooks Come From? 

💬 Speaker(s): Wasim Lorgat 

 📝 Abstract: 

Quarto and Jupyter are two of the most widely used tools in computational notebooks, but they offer very different experiences. Why is that?
This talk traces two threads of development that led to where we are today, from Donald Knuth's vision of writing code as narrative, a tradition that eventually led to Quarto, as well as John McCarthy's interactive LISP paradigm whose legacy inspired the scientific Python tools that led to Jupyter.
These threads are now converging, with the Positron IDE at the intersection, bringing the literate program and the interactive notebook together in one environment.
I hope this talk gives you a new way to think about the tools you use every day, and the confidence to try the ones you don't. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/uJ89B7SyXU0)

    

### Why is AI costing me so much money? 

💬 Speaker(s): Winston Chang 

 📝 Abstract: 

A year ago, the bill for your AI usage may have been low tens of dollars in a month. Today it may be several hundred, or even several thousand dollars a month. What happened?
I’ll explain tokens and caching, and why the use of coding agents can increase your token use and bills by a hundred times or more. I’ll also show you tools and techniques you can use to increase your awareness of costs and reduce them, while still getting the same or more of work done with AI. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/F2lp7maYelA)

    

### Yes And...AI in Your IDE 

💬 Speaker(s): Allissa Dillman; Padmashri Saravanan 

 📝 Abstract: 

Large language models are now embedded in our IDEs, shaping how we code. Research suggests assistants don’t respond “neutrally”: how you ask and even cues about who is asking can shift what the model says. In this session, we’ll explore what that looks like with Posit’s AI tools that draw on IDE context. We’ll run simple “paired prompts”: same problem, different asker then compare their agreement, and whether the assistant challenges assumptions or amplifies them. This talk is about using LLMs while involving the user, and bringing in the decision-making before the result. Bring curiosity, your critical thinking, and a healthy suspicion of anything that agrees with you a little too easily. 

📁 [Repo](https://github.com/BioDataSage/yesand) | 📹 [YouTube Link](https://youtu.be/v2tUNUSLKAQ)

    

## Lightning Talks

### Debugging Is a Nightmare: Meaningful Metaphors for Data Science Education 

💬 Speaker(s): James Clawson 

 📝 Abstract: 

Metaphor and analogy are often treated as rhetorical flourishes, but they play a real role in how we learn technical concepts. In data science education, metaphors help make invisible processes visible and support transfer from familiar experience into abstract reasoning. This talk treats “debugging is a nightmare” as more than a phrase, using it to guide concrete practices like “dream journaling” (minimal reproducible examples), “lucid dreaming” (stepping through code), and “magic apples” (capturing state). It then steps back to reflect on how such frames shape learners’ reasoning, where they help, where they break down, and what educators should be deliberate about in choosing appropriate metaphors. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/Usc95_g1r7s)

    

### Finding Care Fast: An R Shiny App for Infectious Disease Exposure Response 

💬 Speaker(s): Imari Genias 

 📝 Abstract: 

Local public health agencies must rapidly coordinate testing and vaccination for people who have been exposed to infectious diseases. At DeKalb Public Health, epidemiologists previously relied on manual Google Maps searches to identify the closest of four health centers for each patient. To address this complicated and time-consuming process, I developed an R Shiny app that ranks centers by driving distance using ZIP code centroids to preserve privacy. I utilized the openrouteserve API to calculate the distances and used the leaflet package to create interactive maps. The app supports single and batch address workflows, reduces coordination time, and demonstrates how open-source tools can have real-world impact in public health. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/XSBr7Js_TR4)

    

### Finding Common Language between Data Scientists and Non Data Scientists 

💬 Speaker(s): Michael Hausinger 

 📝 Abstract: 

Data scientists need to communicate effectively with stakeholders who do not have a programming background but do have detailed technical knowledge in an area where the data scientist is not an expert. Finding the right shared language helps minimize wasted work, especially early in a project. For example: cooking recipes can serve as an analogous data set understood by synthesis chemists and data scientists working on chemical reaction data. Use of a common language reduces the amount of brainpower spent interpreting terminology and allows everyone to focus on design goals – data visualizations, search interfaces, data sources, etc. This talk will provide advice for finding a shared language topic and examples of how they can be used. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/f2Pgk1G5tHo)

    

### For the community, by the community: The 10-year journey of R Weekly powered by open-source 

💬 Speaker(s): Eric Nantz 

 📝 Abstract: 

For a decade, R Weekly has highlighted the innovations, creativity, and novel resources tailored to the R language across data science. Built and sustained by a small, volunteer curator team, the project demonstrates how open-source values—transparency, collaboration, and shared ownership—can power a lasting community initiative. This talk explores how R Weekly evolved, the workflows and infrastructure that keep it running, and the lessons learned from ten years of amplifying innovation. This talk will demonstrate how community-driven curation can strengthen ecosystems and inspire sustainable open-source contributions. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/2dmh2dYQ-vc)

    

### Great Docs: Beautiful Documentation Sites for Python Packages 

💬 Speaker(s): Rich Iannone 

 📝 Abstract: 

Documentation is one of the most impactful things you can do for your Python package (and one of the most tedious to set up). Between manually cataloging your API, wrestling with configuration, and keeping everything in sync as your code evolves, many projects ship with incomplete docs (or none).

Great Docs eliminates this friction. A single command auto-discovers your package's public API and generates a complete, professionally styled documentation site. It also auto-generates llms.txt files, creates license and citation pages, and gives you a polished landing page, organized API reference, and User Guide section.

In this talk, I'll introduce Great Docs, walk through its workflow, and demo sites I've built for several Python projects. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/8KwL9vzC6gw)

    

### Interdependent Filters in Shiny Made Simple 

💬 Speaker(s): Josh Livingston 

 📝 Abstract: 

Developing interdependent filters in Shiny has always been tedious, requiring 
developers to rewrite custom ui and server logic for each new app. The new R 
package shinyfilters exists to eliminate this boilerplate. shinyfilters lets 
anyone create interdependent filters directly from data.frames. I am excited to 
show attendees how shinyfilters uses S7 to simplify interdependent filter logic, 
how to replace repetitive ui and server code with simple function calls, and 
how to extend shinyfilters for their own use cases. 

📁 [Slides](https://shinyfilters-conf2026.netlify.app/#/title-slide) | 📹 [YouTube Link](https://youtu.be/z8UoT5VoZHI)

    

### Less to decide, more to reuse: the block in blockr 

💬 Speaker(s): Nicolas Bennett 

 📝 Abstract: 

We present blockr, a framework for interactively building data workflows, developed in collaboration with Bristol-Myers Squibb. Implemented as a modular set of R packages, blockr suits applications from interactive dashboards to static reports. The break-down into well-defined steps, along with AI assistance, provides a natural, no-code interface to complex problems. A block is a deliberately restricted unit of computation, and this is what lets the same blocks be reused across very different applications. We show what it takes to write a block. We then look at a production app built almost entirely from general-purpose blocks, with domain-specific ones only where the problem demands them, and an AI assistant to assemble them. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/bT2dT27lo3Q)

    

### SELECT instance FROM cloud WHERE workload = ? ORDER BY cost_efficiency 

💬 Speaker(s): Gergely Daroczi 

 📝 Abstract: 

Selecting the right cloud instance for DS/ML/AI workloads is still mostly guesswork. Pricing and hardware specs exist, but fragmented across providers and hard to compare, especially when real workload performance matters.

We introduce Spare Cores Navigator, an open dataset covering thousands of cloud instance types across vendors with standardized performance and cost-efficiency metrics. We show how instance choice becomes a simple data task in R or Python: filter by workload, hardware, compliance, or budget, then rank candidates by price-performance to identify the most efficient option for your workload. 

📁 Materials Not Available | 📹 [YouTube Link](https://youtu.be/chZDW1L87Ww)

    
