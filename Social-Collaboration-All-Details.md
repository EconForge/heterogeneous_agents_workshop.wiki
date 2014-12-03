# Social Collaboration: Detailed Topics

Scheduled Time:  16:00-17:15

We will be doing two things at once: brainstorming each of the topics, and fleshing out further important topics for a future conference.

* Intro: survey/preview topics for which we will have roundtable discussions. Two main questions here.  [Nathan]
    1. How do we incentivize people broadly to use modular code, participate, and give back?
        * Both professional level and graduate students
        * platforms for collaboration
        * Getting citations and peer review for code
        * Collaborative events

    2. How to identify next round of modules/topics needed?
        * "Building the plane"
        * drive everything with examples
    * Time: 16:00-16:05

* TOPIC: What is list of models we'd like to see, now or in next 9-36 months, produced with a toolkit? [MC: Chris and Nathan]
    * everyone likes wishlists.
    * poll research organizations: "what are current toolkit implementation needs? What would be useful to have?"
    * poll researchers: models/ideas which would be good to see in same framework? (eg. bequests)
    * Garner a list beforehand of models for which we'd like examples
    * Our contribution: two models in progress now: MicroDSOP lecture notes estiamtion, and Krusell-Smith with realizstic income processes and death. Additional models which may be useful at CFPB
    * Time: 16:05-16:20


* TOPIC: Platforms for collaboration? Issues with Uptake? The CFPB experience.  [Bill Shelton]
    * What tools to foster collaboration here? What infrastracture?
    * Bill talks about general topics and experiences at CFPB
    * Open-source issues with uptake and collaboration
    * various collaboration efforts -- econforge, quant-econ, replication-wiki. What interactions might look like.
    * Time: 16:20-16:35


* TOPIC: How to incentivize professional participation?  Options include:         [Chris and Nathan]
    * Getting a strong early showing of good models (eg at "public launch" -- quant-econ, stackexchange as good example)
        * A theme will be, "examples drive development" -- replication, new research (incl. dissertations, current research, policy models)

    * A lesson from StackExchange: get people to make specific, time-limited contributions.
        * What might these look like for professional economists? Egs:
            * mentoring commitment, as below
            * posting code: advisers commit to make it a condition of dissertation acceptance that students post code in particular form.
            * commit to posting HW code archives
            * Nominate selves as "gurus"  for topics (eg interpolation)
            * Q: what are others?

    * Graduate students are the great "natural resource" here - How to attract/encourage their participation?
        * Advisors
        * Student awards (SCE/CEF)-style awards for particularly useful/desired models
        * Mentoring of model areas by experienced researchers (*not* advising)
                * Experienced researchers adopt code areas, agree to "mentor" graduate students who build out tools in this area. Mentors are not responsible for dissertation, but rather final integrity of code -- act as expert reference for when something particularly unsolvable
        * Partner with replication wiki to encourage replication with toolkit

    * Peer review and citations of code -- next topic. "If you cite it they will come."
    * Time: 16:35-16:50


* TOPIC: Citations and peer review of code [MC: Pablo]
    * example of JSS: open journal with citations for code via "vignettes" posted to CRAN
    * idea of "computational appendix" or "computational letters" as low-cost e-jounral.
    * discussion of IPython and IJulia as tools to do this.

    * Peer review and citations are the currency of research. If we can establish a channel for peer review and citation of code for toolkits, contribution may follow naturally. Any channel should be low-cost to implement, low-cost to execute, and employ a medium that is natural to the subject matter.
        * For example, a "Computational Letters" appendix in JEDC (or related) with IPython or IJulia notebooks.
        * low-cost implementation: add 1-2 pages to end of issue: title, two-line abstract, and link to a notebook "code vignette" (a la JSS)
        * low-cost execution: establish simple code comment and testing conventions (docstrings, simple unit tests) to lower review costs
        * establish permanent place to host e-publications [github, internet archive, arxiv.org]
        * establish simple formatting conventions
        * Thus peer review and citations happen in familiar way -- essentially "hacking"/piggy-backing on the traditional publication model.

        * Simpler approach: establish permanent place to host code online, and get top journals to agree that hosting here will fulfill their code-posting requirements. Thus models which use toolkit inherit a lot of pre-done work as far as commenting, testing, documenting, formatting.

        * Time: 16:50-17:05


* TOPIC: How to make toolkit universally available?       [MC: Sylvain / Spencer / Chase / Pablo]
    * We would like the tools to be quickly usable by anyone. One suggestion is to build a Python stack organized with conda, and explicitly outline the requirements.
    * Another approach is to build out a virtual machine a la Michael Creel
        * One option here would be to create a docker image for local installation as well as aws/gcloud images for cloud-based execution (can also be built on docker images).


* TOPIC: What about data?       [Spencer]
    * Code for modeling is important, but so is code for data
    * Could IMF contribute some API to a public subset of their data (more a question for the IMF guys, not really an item for discussion here)? World bank is a good example of success here
    * We could provide convenient/idiomatic (i.e. lean on `pandas` in python, `DataFrames.jl` in Julia) interfaces to this API in chosen languages.
    * Provide similar API for other data sources (FRED, World-Bank, Fama-French, ect.) -- mostly just very small wrappers around existing code to provide unified interface across data sources


* TOPIC: Licenses for code?       [Bill]
    * We don't want to discourage usage.


* Topic: Events to foster participation?     [Pablo]
    * Hackathons, Google Summer of Code, "EconExchange"
    * [Pablo and / or Bill]


* Topic: Stackoverflow for Economists?        [Nathan]
    * "Conspiring" for success of the official SE economics
    * Private options if official one fails
    * Private options for govt / researchers


* Nature of next steps          [Nathan]
    * eg. connect with SCE
    * S.E. collaboration

    * Time: 17:05-17:20
