This wiki page provides a high-level introduction to key concepts and tools, with most of the material drawn from a series of presentations by [rmcelreath](https://github.com/rmcelreath). Specifically:

* [Science Before Statistics: Causal Inference](https://www.youtube.com/watch?v=KNPYUVmY3NM) (3 hr workshop)
* [Statistical Rethinking 2023 Lecture Series](https://www.youtube.com/watch?v=FdnMWdICdRs&list=PLDcUM9US4XdPz-KxHM4XHt7uUVGWWVSus) (20 lectures of 1-2 hours each)

*Note: there are several alternative terminologies around these concepts and methods. For this wiki entry we generally stick with the terms used in these presentations, but point out alternatives where needed to make sense of a referenced materials (e.g., DAGs vs. Bayesian Networks, types of pathways).*

## Key Concepts

These concepts and the statistical pitfalls associated with them apply to all analyses. However, they are especially important when we are exploring potential environmental covariates that interact with each other and with salmon at different scales of space and time, and through poorly understood pathways.

* *Science Before Statistics*: Need to carefully think through causal relationships and potential confounding factors before zooming in on specific statistical analyses of the particular data sets you have available. The first step is to build a detailed causal model at a conceptual level. With that clear picture of what you currently think about the mechanisms you then design the appropriate data collection and statistical analyses. 
* what else do we highlight here?


## Conceptual/Scoping Tools


### Directed Acyclic Graphs (DAGs)

DAGs are a diagram tool for mapping how variables affect each other. DAGs focus on pathways and directions, setting aside specific relationships for subsequent step in the analysis. 

DAGs have two basic components:

* *Variables* (a.k.a nodes, vertices): These are quantities for which we have data, or could theoretically get data. Unobserved variables are shown with dashed lines (i.e., confounding variables in the background that we don't have a good handle on).
* *Arrows*: These show the causal direction.

[This presentation](https://www.youtube.com/watch?v=KNPYUVmY3NM) identifies 3 key types of pathways between variables:

* *Pipes*: One variable affects another, which in turn affects a third variable
* *Colliders*: One variable is affected by several other variables.
* *Forks*: One variable affects several other variables

Very simple illustrations of these pathways in a salmon context are:

<img src="https://github.com/user-attachments/assets/9f2a78e3-7b6f-4509-a88a-a9249d400b19" width="300" height="790">


![Screen Shot 07-27-24 at 02 26 PM](https://github.com/user-attachments/assets/9f2a78e3-7b6f-4509-a88a-a9249d400b19)







Published examples of DAGs for salmon models include:

* Figure 7 in [Oliveira et al. (2021)](https://www.researchgate.net/publication/353333437_Factors_associated_with_baseline_mortality_in_Norwegian_Atlantic_salmon_farming), which looked at factors affecting baseline mortality in Norwegian Atlantic salmon farming. A notable feature of this DAG is the clear distinction between observed and unobserved factors.
* Figure 2 in [Pihlajamäki et al. (2020)](https://onlinelibrary.wiley.com/doi/full/10.1111/faf.12461), which looked at long-term changes in Baltic herring and salmon fisheries. Note that this paper calls it an *influence diagram* and uses some different graphical conventions, but the basic concepts and purpose are the same. In this case, the diagram is also the basis for a type of quantitative model called a *Bayesian Belief Network* (BNN).  This influence diagram has some key difference from the DAG in Oliveira et al. (2021): (1) it distinguishes between driving forces, decisions, and outcomes; (2) it does not include unobserved factors.





## Statistical Tools

*What's a good structure for this section?*

