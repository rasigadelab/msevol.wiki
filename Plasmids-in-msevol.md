# Persistence of costly plasmids in abiotic environment

This scenario aims to illustrate the persistence of a conjugative plasmid in a patch without selective pressure, as a function of its features in terms of fitness cost, random segregation rate and conjugative transfer rate. This model is similar to the model of Lopatkin et al. (2017) <sup>[1](#Lopatkin2017)</sup> which demonstrated that costly plasmids can persist in the environment as soon as it transfer rate is above a critical threshold roughly approximated by $`\alpha (loss + D)-D`$  where  $`\alpha`$ is the ratio between the growth rate of plasmid-free cells and the growth rate of plasmid-bearing cells, $`loss`$ is the random segregation rate of the plasmid and $`D`$ is the natural death rate of both plasmid-bearing and plasmid-free cells.

Briefly, we simulated a cell line encoding a costly plasmid evolving in a patch without selective pressure. Several simulations were performed for various plasmid relative fitness (i.e. costs) and transfer rates. As stated in Loptakin et al, it can observed that plasmid can persist in *msevol* simulations as soon as its transfer probability is high enough (Figure below). Observed *msevol* critical transfers were on the same magnitude of those predicted in [[1](#Lopatkin2017)]. 

<br>

<u> Figure: Plasmid persistence according to transfer probability (fitness = 0.90) </u>

> Cells carrying a costly, conjugative plasmid [Blue, solid line] can persist in abiotic patch as soon its transfer probability is sufficient enough (here, ~0.008 per time step per efficient contact for a fitness cost of 10% and a loss probability of 1E-3 per time step). Similar results of simulation for higher fitness costs are available in the "Plasmid" example [folder](https://github.com/rasigadelab/msevol/tree/master/examples/example_plasmids).

<br>

![msevol_plasmid_abiotic_fitness0 9](https://github.com/user-attachments/assets/25675bd2-48ac-4a87-85d5-943e5117c7c4)

<br> 

<u> Table: Critical transfer probability observed for plasmid persistence according to their relative fitness (i.e. cost)</u>

> The predicted critical transfer is estimated from the Lopatkin’s formula, knowing the following equivalence for a time step of 1 :  (i) plasmid_free_growth_rate ~ log(1+basal_growth); (ii) plasmid_bearing_grow_rate ~ log(1+basal_growth*plasmid_fitness); (iii) loss = -log(1-plasmid_loss); 
(iv) D ~ -log(survival). Observed transfer rates were derived from a single *msevol* run. The differences between predictions and
observations are due to rate/probability conversion and biases caused by the fixed event ordering; however, both are of the same magnitude.

Model | Predicted critical transfer rate | Observed critical transfer probability
-- | -- | --
Relative fitness = 0.9 | 0.006 | ~0.009
Relative   fitness = 0.8 | 0.012 | ~0.017
Relative fitness = 0.7 | 0.020 | ~0.026

<br> 

***

<a name="Lopatkin2017"></a>[1] Lopatkin, A.J., Meredith, H.R., Srimani, J.K. et al. "Persistence and reversal of plasmid-mediated antibiotic resistance." Nat Commun 8, 1689 (2017). doi: [10.1038/s41467-017-01532-1](https://doi.org/10.1038/s41467-017-01532-1)
