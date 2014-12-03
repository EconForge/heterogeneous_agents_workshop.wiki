# Social Collaboration: Detailed Topics

Scheduled Time:  16:00-17:15

We will be doing two things at once: brainstorming each of the topics, and fleshing out further important topics for a projected future conference.

* Intro: survey/preview topics for which we will have roundtable discussions. Two main questions here.  [Nathan]

    1. How to identify current and future modules that a toolset might need?
        * "Building the plane as we fly it."
        * Drive everything with examples
        * Heterogeneous-agent models as the core, starting point
        * Data and code standards

    2. How do we get more people involved? How to promote collaborative development?
        * Platforms for collaboration, licenses
        * Incentives to develop frameworks for how to modularize code (API?), participate, and give back
        * Commitment from researchers and and graduate students

    3. Organizing the Community / Beyond Heterogeneous Agents / Next Steps
        * Reproducible research
        * Publication model :  citations and peer review for code
        * Collaborative events
    * Time: 16:00-16:05


* TOPIC: What is list of models we'd like to see, now or in next 9-36 months, produced with a toolkit? [MC: Chris and Nathan]
    * Everyone likes wishlists.
    * Poll researchers: models/ideas which would be good to see in same framework? (eg. bequests)
    * Poll research organizations: "what are current toolkit implementation needs? What would be useful to have?"
    * What are the modules implied by such examples?
        * Our modules so far:
        * Solving DSOP models (VFI, policy function iteration, etc)
        * Taking expectations across stochastic distributions
        * Representing multidimensional surfaces (policy functions; value functions; etc)
        * Tools for smoothing out lumpy choices (e.g., search)
        * Monte Carlo (integrated with expectations) simulation
        * Indirect inference

    * This is essentially suggesting an API. We need a deliberate intention to represent inputs and outputs broadly. Q: who will work on this?
        * One (repeated) answer: it emerges from examples

    * Note that this applies to data as well as solution code itself. Which brings us to...

    * For data:
        * Data APIs for a public subsets of data? (example: World bank, SF Fed)
        * We could provide convenient/idiomatic (i.e. lean on `pandas` in python, `DataFrames.jl` in Julia) interfaces to this API in chosen languages.
        * Provide similar API for other data sources (FRED, World-Bank, Fama-French, ect.) -- mostly just very small wrappers around existing code to provide unified interface across data sources

    * Our contribution: two models in progress now. MicroDSOP lecture notes with estimation of risk aversion, time discounting, and Krusell-Smith with realistic income processes and death. Additional models which may be useful at the CFPB.
    * Time: 16:05-16:25

--------------------------------------------------------------------------------------------
* TOPIC: Platforms for collaboration? Issues with Uptake? The CFPB experience.  [Moved to lunch] [Bill Shelton]
    * What tools to foster collaboration here? What infrastracture?
    * Open-source issues with uptake and collaboration
    * General topics and experiences at CFPB
    * Licensing issues?
        * We don't want to discourage usage.

--------------------------------------------------------------------------------------------


* TOPIC: How to informally incentivize professional participation?  Options include:         [Chris and Nathan]
    * A lesson from StackExchange: get people to make specific, serious, but time-limited contributions.

    * What might these look like for professional economists? Egs:
        * mentoring commitment, as below
        * posting code: advisers commit to make it a condition of dissertation acceptance that students post code in particular form.
        * commit to posting select HW code archives
        * Nominate selves as "gurus" for topics (eg. interpolation, TD learning) for development sprints
        * Q: what are others?

    * Graduate students are the great "natural resource" here - How to attract/encourage their participation?
        * Advisors
        * Student awards (SCE/CEF)-style awards for particularly useful/desired models
        * "Bounties"  ("micro-funding" - suggests "comp econ clearinghouse" organization tomorrow.)
        * Mentoring of model areas: Experienced researchers adopt code areas, agree to "mentor" graduate students who build out tools in this area. Mentors are not responsible for dissertation, but rather final integrity of code -- act as expert reference for when something particularly unsolvable
        * Q: what are others?

    * Ask people who *use* code from archive to publish paper, re-post code to site after publication
        * gift exchange
        * Collaboration with journals to fulfill code posting/commenting/testing requirements if toolkit is used.

    * Collaborate with Replication Wiki to encourage replication with a toolkit?
    * Peer review and citations of code -- next topic. "If you cite it they will come."
    * Time: 16:25-16:50



* Topic: Next Steps / Organizing the Community / Beyond Heterogeneous Agents    [MC: Pablo]
    * Time: 16:50 - 17:15

    * TOPIC: Citations and peer review of code [MC: Pablo]
        * example of JSS: open journal with citations for code via "vignettes" posted to CRAN
        * idea of "computational appendix" or "computational letters" as low-cost e-jounral.
        * discussion of IPython and IJulia as tools to do this.

        * Peer review and citations are the currency of research. If we can establish a channel for peer review and citation of code for toolkits, contribution may follow naturally. Any channel should be low-cost to implement, low-cost to execute, and employ a medium that is natural to the subject matter.
            * For example, a "Computational Letters" appendix in JEDC or CE (or related) with IPython or IJulia notebooks.
            * low-cost implementation: add 1-2 pages to end of issue: title, two-line abstract, and link to a notebook "code vignette" (a la JSS)
            * low-cost execution: establish simple code comment and testing conventions (docstrings, simple unit tests) to lower review costs
            * establish permanent place to host e-publications [github, internet archive, arxiv.org]
            * establish simple formatting conventions
            * Thus peer review and citations happen in familiar way -- essentially "hacking"/piggy-backing on the traditional publication model.

            * Simpler approach: establish permanent place to host code online, and get top journals to agree that hosting here will fulfill their code-posting requirements. Thus models which use toolkit inherit a lot of pre-done work as far as commenting, testing, documenting, formatting.

    * Topic: Events to foster participation?     [Pablo]
        * Hackathons, Google Summer of Code, "EconExchange"

    * Topic: Umbrella Organizations? How to collaborate with many stakeholders?     [Pablo]
        * Partner who already exists?
        * Much minutia comes into



### Additional Topics if Time Permits:

* TOPIC: How to make toolkit universally available?       [MC: Sylvain / Spencer / Chase / Pablo]
    * We would like the tools to be quickly usable by anyone. One suggestion is to build a Python stack organized with conda, and explicitly outline the requirements.
    * Another approach is to build out a virtual machine a la Michael Creel
        * One option here would be to create a docker image for local installation as well as aws/gcloud images for cloud-based execution (can also be built on docker images).


* TOPIC: What about data?       [Spencer]
    * A natural extension of the indirect inference portion aspect of estimation.
    * Code for modeling is important, but so is code for data
    * Data APIs for a public subsets of data? (example: World bank, SF Fed)
    * We could provide convenient/idiomatic (i.e. lean on `pandas` in python, `DataFrames.jl` in Julia) interfaces to this API in chosen languages.
    * Provide similar API for other data sources (FRED, World-Bank, Fama-French, ect.) -- mostly just very small wrappers around existing code to provide unified interface across data sources


* Topic: Stackoverflow for Economists?        [Nathan]
    * "Conspiring" for success of the official SE economics
    * Private options if official one fails
    * Private options for govt / researchers


* Nature of next steps
    * eg. connect with organizations about prizes, bounties, etc. (Identify organizations)
    * S.E. collaboration
