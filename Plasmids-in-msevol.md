# Persistence of costly plasmid in abiotic environment

This scenario aims to illustrate the persistence of a conjugative plasmid in a patch without selective pressure, as a function of its features in terms of fitness cost, random segregation rate and conjugative transfer rate. This model is similar to the model of Lopatkin et al. (2019) <sup>[1](#Lopatkin2017)</sup> which demonstrated that costly plasmids can persist in the environment as soon as it transfer rate is above a critical threshold roughly approximated by $`\alpha (loss + D)-D`$  where  $`\alpha`$ is the ratio between the growth rate of plasmid-free cells and the growth rate of plasmid-bearing cells, $`loss`$ is the random segregation rate of the plasmid and $`D`$ is the natural death rate of both plasmid-bearing and plasmid-free cells.

Briefly, we simulated a cell line encoding a costly plasmid evolving in a patch without selective pressure. Several simulations were performed for various plasmid relative fitness (i.e. costs) and transfer rates. As stated in Loptakin et al, it can observed that plasmid can persist in *msevol* simulations as soon as its transfer probability is high enough (Figure below). Observed *msevol* critical transfers were on the same magnitude of those predicted in [[1](#Lopatkin2017)]. 



***
<a name="Lopatkin2019"></a>[1] Lopatkin, A.J., Meredith, H.R., Srimani, J.K. et al. "Persistence and reversal of plasmid-mediated antibiotic resistance." Nat Commun 8, 1689 (2017). doi: [10.1038/s41467-017-01532-1](https://doi.org/10.1038/s41467-017-01532-1)
