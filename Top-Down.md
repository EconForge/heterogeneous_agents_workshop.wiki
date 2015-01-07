
<a name='overview'/>
## Overview

Our long-run Platonic ideal would be a general purpose tool in which any well-defined model could be described using a carefully thought out modeling syntax, and then the provided tools would be able to solve and simulate and estimate that model.

A rough approximation of that ideal already exists in one carefully-delimited domain:  The Dynare language can be used to describe and solve a remarkable diversity of models in which a single representative agent makes optimizing decisions in an environment that is relatively smooth.

The natural first step toward the more expansive vision would be to think about how the Dynare modeling syntax could be extended to rigorously describe models with heterogeneous agents.

Part of the afternoon discussion will consist of a mockup of pseudo-code for how one might think about extending Dynare in this way.

The challenges to formulating a general purpose framework are formidable.  But given the diversity of computer languages created in the last 20 years, it does not seem implausible to imagine that with a few years of work something useful could be constructed.

A natural interaction between the "bottom up" and the "top down" approaches is that when the top down approach reaches the point of needing algorithms to solve specific problems, it is to be hoped that such algorithms might already have been contributed to the bottom up part of the project.


## Presentation

Presentation can be found [here](https://prezi.com/7i7p6dqbsib-/workshop-on-heterogeneous-agents-top-down-approach/). 

<a name='important-questions'/>
## Important Questions

* How can users build out a large model incrementally under such a framework? Many large models do not spring fully formed from a users head, but rather are constructed organically as the user works out each aspect slowly. 
* Researchers need to be able to "lift the hood" and look at the code driving the model easily. 
