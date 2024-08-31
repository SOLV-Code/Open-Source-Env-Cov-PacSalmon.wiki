This wiki page provides a high-level introduction to key concepts and tools, with most of the material drawn from a series of presentations by [rmcelreath](https://github.com/rmcelreath). Specifically:

* [Science Before Statistics: Causal Inference](https://www.youtube.com/watch?v=KNPYUVmY3NM) (3 hr workshop)
* [Statistical Rethinking 2023 Lecture Series](https://www.youtube.com/watch?v=FdnMWdICdRs&list=PLDcUM9US4XdPz-KxHM4XHt7uUVGWWVSus) (20 lectures of 1-2 hours each)

*Note: there are several alternative terminologies around these concepts and methods. For this wiki entry we generally stick with the terms used in these presentations, but point out alternatives where needed to make sense of referenced materials (e.g., DAGs vs. Bayesian Networks, types of pathways).*


## Fundamental Considerations

These concepts and the statistical pitfalls associated with them apply to all analyses. However, they are especially important when we are exploring potential environmental covariates that interact with each other and with salmon at different scales of space and time, and through poorly understood pathways.

* *Science Before Statistics*: Need to carefully think through causal relationships and potential confounding factors before zooming in on specific statistical analyses of the particular data sets you have available. The first step is to build a detailed causal model, focused on the *direction* of effects at a conceptual level. With that clear picture to start from, you can then think more about the mechanisms, and only then do you design the appropriate data collection and statistical analyses. 
* *what else do we highlight here?*


## Directed Acyclic Graphs (DAGs)

### DAG Concepts
DAGs are a diagram tool for mapping how variables affect each other. DAGs focus on major pathways and directions, setting aside specific relationships for subsequent steps in the analysis. 

DAGs have two basic components:

* *Variables* (a.k.a nodes, vertices): These are quantities for which we have data, or could theoretically get data. Unobserved variables are shown with dashed lines (i.e., confounding variables in the background that we don't have a good handle on).
* *Arrows*: These show the causal direction.

Important features of DAGs include :

* *Think about the parts and the whole*: Developing a DAG allows you to systematically work through individual components of a complex system, while keeping the components in their overall context.
* *Help you choose variables to include in your model*: Adding more variables to a model doesn't automatically improve accuracy or precision. Given causal relationships among candidate variables, some added variables can actually introduce severe biases in your estimates. DAGs can help with distinguishing between "good controls" (improve estimates by accounting for a confounding effect) and "bad controls" (introduce bias due to interactions with the other variables). [Melreath presentation at 2:10:00](https://youtu.be/KNPYUVmY3NM?t=7813) has an overview, [Cinelli et al. (2022)](https://journals.sagepub.com/doi/full/10.1177/00491241221099552) work through a series of examples using DAGs.
* *DAGs grow with you*: Initial work focuses on key drivers and the *direction* of effects, based on basic understanding from previous work. Even a high-level DAG capturing only a few key variables and arrows can help you identify likely statistical pitfalls in the data from a system you are trying to understand. Depending on the situation, that may be the end point, or just the beginning. If you dig deeper, the DAG grows to include more detailed components and you start to compile information about potential functional relationships and associated distributions for each arrow in the DAG, and eventually you have the blueprint for a very detailed quantitative model.


### DAG Components

[This presentation](https://www.youtube.com/watch?v=KNPYUVmY3NM) identifies 3 key types of pathways between variables:

* *Pipes*: One variable affects another, which in turn affects a third variable
* *Colliders*: One variable is affected by several other variables.
* *Forks*: One variable affects several other variables

Very simple illustrations of these pathways in a salmon context are:

<img src="https://github.com/user-attachments/assets/9f2a78e3-7b6f-4509-a88a-a9249d400b19" width="450">

These pathways have important implications for the data you are dealing with:

* Forks and pipes generate similar looking data sets and are difficult to distinguish using statistical models alone
* Colliders result in very different behavior of the data set, and create different analytical challenges

### Published Examples of DAGs - Salmon

* Figure 7 in [Oliveira et al. (2021)](https://www.researchgate.net/publication/353333437_Factors_associated_with_baseline_mortality_in_Norwegian_Atlantic_salmon_farming), which looked at factors affecting baseline mortality in Norwegian Atlantic salmon farming. A notable feature of this DAG is the clear distinction between observed and unobserved factors.
* Figure 2 in [Pihlajamäki et al. (2020)](https://onlinelibrary.wiley.com/doi/full/10.1111/faf.12461), which looked at long-term changes in Baltic herring and salmon fisheries. Note that this paper calls it an *influence diagram* and uses some different graphical conventions, but the basic concepts and purpose are the same. In this case, the diagram is also the basis for a type of quantitative model called a *Bayesian Belief Network* (BBN).  This influence diagram has some key difference from the DAG in Oliveira et al. (2021): (1) it distinguishes between driving forces, decisions, and outcomes; (2) it does not include unobserved factors.
* Figure 3 in [Rivot et al. (2004)](https://www.researchgate.net/publication/222658460_A_Bayesian_state-space_modeling_framework_for_fitting_a_salmon_stage-structured_population_model_to_multiple_time_series_of_field_data), which developed a life history model for Atlantic salmon. The paper documents the development steps starting with a conceptual DAG (Fig. 2) and a simple life-history model (Fig 2) to the detailed DAG in Fig. 3
* Figure 2 in [Dauphin et al. 2010](https://www.researchgate.net/publication/223234616_Using_redd_counts_to_estimate_salmonids_spawner_abundances_A_Bayesian_modelling_approach), which looked at estimating Atlantic salmon spawner abundance from redd counts. They demonstrate that including unobserved (latent) variables based on the DAG can improve the precision of the estimates.

### Published Examples of DAGs - Other Fish/Fisheries

*TBI*


### DAG Tools

* The R package *ggdag* ([CRAN](https://cran.r-project.org/web/packages/ggdag/index.html),[github](https://r-causal.github.io/ggdag/)) helps you generate and analyze DAGs. The [Intro to DAGs vignette](https://cran.r-project.org/web/packages/ggdag/vignettes/intro-to-dags.html) for the package uses the same terminology as the [rmcelreath](https://github.com/rmcelreath) presentations linked above. *ggdag* is structured around specifying model forms similar to other R functions (e.g., ```dagify(y ~ x, x ~ a, a ~ y) %>% ggdag()```), so is very efficient for experienced R users, but adds the steep learning curve for R syntax if you just want to explore DAG concepts. Note that *ggdag* is built around the *DAGitty* package.

* *DAGitty* is browser-based graphical tool for building and analyzing DAGs. There is an underlying R package ([CRAN](https://cran.r-project.org/web/packages/dagitty/index.html),[github](https://github.com/jtextor/dagitty)), but the focus is on conceptual explorations using the [online interface](https://www.dagitty.net/dags.html). The [main page](https://dagitty.net/) has background information and updates. [Interactive tutorials and video tutorials](https://dagitty.net/learn/index.html) are also available. The [online interface](https://www.dagitty.net/dags.html) takes a bit of trial and error to figure out, but if you have experience with R model specs you can use the *ggdag* package to create a basic DAG, then copy the DAG model code into the [DAGitty app](https://www.dagitty.net/dags.html) for easy exploration and formatting, then copy the revised model code back into your R script for easy replication. This is the approach used for the worked examples below.

* *ShinyDAG* is another browser-based graphical tool for building and analyzing DAGs. You can use the [online app](https://www.gerkelab.com/project/shinydag/) or [install from github](https://github.com/GerkeLab/ShinyDAG) and run it locally. The interface provide a lot of design flexibility to create publication-quality DAGs.


### Worked Examples of DAGs

* [Environmental Covariates in Spawner-Recruit Model](https://github.com/SOLV-Code/Open-Source-Env-Cov-PacSalmon/tree/main/NOTES/DAGs_WorkedExamples)
* Run Reconstructions: TBI


