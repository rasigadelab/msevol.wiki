The central objective of msevol is to develop a computationally efficient simulator capable of capturing the multi-scale dynamics of antimicrobial resistance. During its development, the events implemented at each scale are intentionally focused on the essentials and will be further refined in more detail depending on specific case studies. With regards to plasmids, their dynamics is focused on essential four features extensively studied in early models <sup>[1](#Stewart1977), [2](#Simonson1990), [3](#Lopatkin2017) </sup>, namely:
* the plasmid-associated fitness cost, that decreases the bacterial growth and consequently affect its competitivity,
* the imperfect plasmid repartition during cell division (random segregation), leading to plasmid loss and the emergence of plasmid-free cells
* the plasmid ability for conjugative transfer mobility into plasmid-free cells 
* the carriage resistance genes, i.e. a benefit trait conferring to carriers some advantages in selective environment.

The following examples aim to illustrate the basics of plasmid dynamics for users unfamiliar with the subject, as well as to demonstrate the compatibility of the msevol simulated  plasmid dynamics with well-known models based on more classical  ordinary differential equations (ODE) frameworks. Briefly, the first example illustrates the persistence of costly plasmids in antibiotic-free environments, i.e. in the absence of beneficial traits, as soon as its transfer rate is sufficient enough (~parasitism).  The second example illustrates the persistence of beneficial plasmid, as soon as the selective pressure becomes sufficient for the plasmid to compensate its growth disadvantage by its enhanced survival under pressure.   


# Persistence of costly plasmids in abiotic environment






This scenario aims to illustrate the persistence of a conjugative plasmid in a patch without selective pressure, as a function of its features in terms of fitness cost, random segregation rate and conjugative transfer rate. This model is similar to the model of Lopatkin et al. (2017) <sup>[3](#Lopatkin2017)</sup> which demonstrated that costly plasmids can persist in the environment as soon as it transfer rate is above a critical threshold roughly approximated by $`\alpha (loss + D)-D`$  where  $`\alpha`$ is the ratio between the growth rate of plasmid-free cells and the growth rate of plasmid-bearing cells, $`loss`$ is the random segregation rate of the plasmid and $`D`$ is the natural death rate of both plasmid-bearing and plasmid-free cells.

Briefly, we simulated a cell line encoding a costly plasmid evolving in a patch without selective pressure. Several simulations were performed for various plasmid relative fitness (i.e. costs) and transfer rates. As stated in Loptakin et al, it can observed that plasmid can persist in *msevol* simulations as soon as its transfer probability is high enough (Figure below). Observed *msevol* critical transfers were on the same magnitude of those predicted in [[3](#Lopatkin2017)]. 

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


# Minimal Selective Pressure for the maintenance of non-parasitic, costly resistant plasmid

We aim to determine the minimal selective stress allowing the persistence of a costly plasmid, as a function of its features in term of fitness cost, resistance, loss and transfer probabilities<sup>[1](#Stewart1977)</sup>. Such a threshold can be easily determined analytically for a non-mobile plasmid (i.e. transfer = 0) using a simple ODE model (see Figure below).   
 
<u> Figure : Theoretical persistence of a single plasmid as a function of antibiotic-induced death rate (i.e. selection)

> Formulas for MPS and MIC were determined using the following ODE system modeling the dynamics of one plasmid in on single lineage : 

$` \begin{cases}
    \frac{dB_{p}}{dt} = \alpha (1-c) (1-\frac{B_{p} + B}{K})B_{p} - \left( \mu_0 +(1-R)\mu_{kill}  + \lambda_{loss} \right) B_{p} \\
    \frac{dB}{dt} = \alpha (1-\frac{ B_{p} + B}{K})B - \left(\mu_0 + \mu_{kill} \right)+ B + \lambda_{loss}B_{p}
\end{cases}`$

> where $`K`$ is the carrying capacity of the environment, $`B_p`$ and $`B`$ are respectively the number of plasmid-bearing and plasmid-free bacterial cells in the environment,  $`\alpha`$ and $`\mu_{kill}`$ are the basal growth and death rates of the cells,  $`\mu_{kill}`$ is the death rate induced by antibiotic, $`c`$ is the growth penalization induced by the plasmid,  $`R`$ its resistance and $`\lambda_{loss}`$ its constant segregation rate.  $`c`$ 
> The stability of the equilibrium point corresponding to plasmid persistence was assessed by analyzing the eigenvalue of the Jacobian matrix at this point, and thresholds were obtained as values rendering this equilibrium unstable.

![msevol_plasmid_MPS](https://github.com/user-attachments/assets/28406c2e-9584-42d0-9108-619c57eba35f)


<br> 

<u> Figure : *msevol* Minimum Persistence Stress according to plasmid features </u>

> We simulated the dynamics of a single lineage carrying a resistant plasmid with varying characteristics. For each plasmid, the order of magnitude of the MSP was first determined using a coarse pressure grid, and then refined around this value (see R code for details : [msevol_MPS.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_plasmids/msevol_MPS.R)).
<br>

![msevol_plasmid_simulated_MSP](https://github.com/user-attachments/assets/e83860d3-a401-4108-9625-09d4dd08b7e5)







***
<a name="Stewart1977"></a>[1] . Stewart, F. M., and Levin, B. R. "The population biology of bacterial plasmids: a PRIORI conditions for the existence of conjugationally transmitted factors." Genetics 87 (1977). doi:[10.1093/genetics/87.2.209](https://doi.org/10.1093/genetics/87.2.209)


<a name="Simonson1990"></a>[2] Simonsen, L., Gordon, D. M., Stewart, F. M., and Levin, B. R. "Estimating the rate of plasmid transfer: an end-point method." Microbiology 136, (1990). doi: [10.1099/00221287-136-11-2319](https://doi.org/10.1099/00221287-136-11-2319)


<a name="Lopatkin2017"></a>[3] Lopatkin, A.J., Meredith, H.R., Srimani, J.K. et al. "Persistence and reversal of plasmid-mediated antibiotic resistance." Nat Commun 8, 1689 (2017). doi: [10.1038/s41467-017-01532-1](https://doi.org/10.1038/s41467-017-01532-1)
