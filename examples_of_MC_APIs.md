# Examples and Snippets of Scientific Computing APIs in Python

As a test case, we look for an example of a general Monte Carlo simulation in Python.

Many examples encountered are fairly specialized. A few good (i.e. easily generalizable) examples of APIs for scientific computing are:

* [Apache Commons Math Library](http://commons.apache.org/proper/commons-math/)
    * An open library in Java. The [API](http://commons.apache.org/proper/commons-math/apidocs/index.html) is nearly the entire documentation system. An API such as this is easy to imitate with simpler Python, although the rigid (and extensive) structure imposed by Java may be excessive for our purposes.

* [GNU SciLib](http://www.gnu.org/software/gsl/)
    * The API is embedded in the code;
    * Nice [guidelines](http://www.gnu.org/software/gsl/design/gsl-design.html#SEC3) for API and version numbers:
      >> Use a meaningful version number which reflects the state of development Generally, 0.x are alpha versions, which provide no guarantees. Following that, 0.9.x are beta versions, which should be essentially complete, subject only to minor changes and bug fixes. The first major release is 1.0. Any version number of 1.0 or higher should be suitable for production use with a well-defined API. The API must not change in a major release and should be backwards-compatible in its behavior (excluding actual bug-fixes), so that existing code do not have to be modified. Note that the API includes all exported definitions, including data-structures defined with struct. If you need to change the API in a package, it requires a new major release (e.g. 2.0).

* [Emcee]() is a toolkit for Bayesian Markov Chain Monte Carlo estimation procedures. They have a nice example of a technical API published [here](http://dan.iel.fm/emcee/current/api/).

* The [Thuban](http://thuban.intevation.org/) project has nice documentation for [writing extensions](http://thuban.intevation.org/doc/users_manual_for_thuban_1.0/html/x753.html); the sample code therein is close to what a Python API will likely look like.

* [OpenOpt](http://openopt.org/) develops generalized optimization routines for Python. They do not have an explict API but do have various structures for interfacing with the code. See more details below.

* Our Python API attempts will almost certainly start simple and expand as we produce more examples of projects.


A number of promising project which have varying levels of APIs are noted below.


### Notes on PyMC:

Some examples of it applied to computational problems:

* Nice simple examples which suggest possible api-style approaches:
    * https://github.com/pymc-devs/pymc/wiki/VonMisesFit

* Application to a successful Astrophysics project:
    * http://pyspeckit.bitbucket.org/html/sphinx/example_pymc.html

* Many [Examples](https://github.com/pymc-devs/pymc/wiki) and a [Tutorial](http://pymc-devs.github.io/pymc/tutorial.html)

* Tutorial chapter on model fitting, which contains the "sample" method and others -- key for our possible similar code. The method we care about here appears to be "Sampler:"
    * http://pymc-devs.github.io/pymc/modelfitting.html

* Nice general tutorial on Bayesian MCMC:
    * http://pymc-devs.github.io/pymc/theory.html


### Notes on Emcee:

* Their [actual API](http://dan.iel.fm/emcee/current/api/).

* Technical references:
    * MacKay's [Information Theory, Inference, and Learning Algorithms](http://www.inference.phy.cam.ac.uk/mackay/itila/book.html) -- note that author posts book free online.
    * Paper explaining the process: http://arxiv.org/abs/1202.3665

* examples:
    * http://dan.iel.fm/emcee/current/user/line/


### [NLopt](http://ab-initio.mit.edu/wiki/index.php/NLopt)

"NLopt is a free/open-source library for nonlinear optimization, providing a common interface for a number of different free optimization routines available online as well as original implementations of various other algorithms. Its features include:
* Callable from C, C++, Fortran, Matlab or GNU Octave, Python, GNU Guile, Julia, GNU R, Lua, and OCaml.
* A common interface for many different algorithms—try a different algorithm just by changing one parameter.
* Support for large-scale optimization (some algorithms scalable to millions of parameters and thousands of constraints).
* Both global and local optimization algorithms.
* Algorithms using function values only (derivative-free) and also algorithms exploiting user-supplied gradients.
* Algorithms for unconstrained optimization, bound-constrained optimization, and general nonlinear inequality/equality constraints.
* Free/open-source software under the GNU LGPL (and looser licenses for some portions of NLopt)."

* Their Python API discussed briefly [here](http://ab-initio.mit.edu/wiki/index.php/NLopt_Python_Reference)


### Notes on OpenOpt:

* [Main page](http://openopt.org)
* [OpenOpt framework description](http://openopt.org/OOFramework)
    * [Framework documentation](http://openopt.org/OOFrameworkDoc) (can be hard to ID on main page)
* [FuncDesigner](http://openopt.org/FuncDesigner) description
    * FuncDesigner documentation](http://openopt.org/FuncDesignerDoc) (can be hard to ID on main page)
* Note that this doesn't have a nice clean example of an API.


### In R:

* Stata's "simulate" command in R as [SimpleSim](http://www.econometricsbysimulation.com/2013/07/simulation-of-blackjack-odds-are-not.html), as well as an additional [example of usage](http://www.econometricsbysimulation.com/2013/07/power-analysis-by-simulation-r-rct.html).

* UCLA R FAQ: [R bootstrap library](http://www.ats.ucla.edu/stat/r/library/bootstrap.htm), [Bootstrap examples](http://www.ats.ucla.edu/stat/r/faq/boot.htm)


### Stata Simulate and Bootstrap:

* UCLA Stata FAQ: [Simulate](http://www.ats.ucla.edu/stat/stata/code/simulate.htm)

* UCLA Stats FAQ: [own bootstrap in Stata](http://www.ats.ucla.edu/stat/stata/faq/ownboot.htm)


### A Number of Misc Python Examples:

These are simply a number of examples of Python employed for Monte Carlo simulation.

* https://www.chrisstucchio.com/blog/2013/basic_income_vs_basic_job.html
* [Monte Carlo Simulation with Cython](http://hplgit.github.io/teamods/MC_cython/sphinx/main_MC_cython.html)
* [PySpecKit](http://pyspeckit.bitbucket.org/html/sphinx/index.html), an extensible spectroscopic analysis toolkit for astronomy.
    * application of MC: [Monte Carlo Examples](http://pyspeckit.bitbucket.org/html/sphinx/example_pymc.html)
