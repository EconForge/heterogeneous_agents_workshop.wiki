# Extending the dolo language

[dolo](https://github.com/EconForge/dolo) uses simple yaml files to represent models that can be solved on a small state-space. Several types of models can be solved with different characteristics (discrete states/continuous states, etc.). The up-to-date classification is available [here](https://github.com/EconForge/dolo/wiki/Model-specification).
A given type of model contains several types of equations (transition and transition equations for instance). See for example the [rbc model](https://github.com/EconForge/dolo/examples/models/rbc.yaml).

One open question is whether an heterogeneous agents model can be described generically by a small number of equation types. For instance there can be equations for the individual optimization program and some others for the aggregate equilibrium equations. If a general enough description can be found (in other words a model API), then it becomes easy to extend the yaml descriptions to a broader class of models and possibly to reuse dolo's compiler logic.

Here are some mock examples of what such a file could look like. Note that the separation `---` is interpreted as a separation between two file streams. All following examples consist in an agent problem and in another file containing the market equilibrium.

- Bewley: https://github.com/EconForge/heterogeneous_agents_workshop/blob/master/examples/consumption_savings_bewley.yaml

- Ayiagari: https://github.com/EconForge/heterogeneous_agents_workshop/blob/master/examples/consumption_savings.yaml

- Krussel-smith: https://github.com/EconForge/heterogeneous_agents_workshop/blob/master/examples/krussell_smith.yaml


# Tentative specification:

A heterogeneous agents model consists in:

- description of heterogeneity
    - idiosyncratic shocks
    - heterogeneous parameters
    - population dynamics (entry, exit, exogenous or endogenous)
- individual choice problems of the DTCSCC sort
    - a way to solve it
- central market conditions
    - need new syntax for indexed variables
    - agregators ?
- solution assumption:
    - invariant equilibrium
    - bounded rationality


