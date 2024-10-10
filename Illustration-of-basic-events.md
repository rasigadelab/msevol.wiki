The script [msevol_basics.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_basics/msevol_basics.R)  provided with the source codes of the simulator contains 11 basic models illustrating the behavior of each individual, independent events. Users seeking to familiarize themselves with simple model configurations can refer to the following models included the R script: 

1. **Basic birth** ([here](#1-Basic-birth)): Logistic growth of 1 isogenic cell line (no natural death) in a single abiotic patch.
2. **Natural cell death** ([here](#2-Natural-cell-death)): Dynamics of 1 isogenic, non-growing cell line in a single abiotic patch.
3. **Antibiotic-killing** ([here](#3-Antibiotic-killing)): Dynamics of 1 isogenic, non-growing, sensitive cell line in a single patch under one selective pressure 
4. **Cell resistance to antibiotics** ([here](#4-Cell-resistance-to-antibiotics)): Dynamics of 2 non-growing cell lines (sensitive or resistant) in a single patch under selective pressure. Both cell lines share the same chromosome, except an additional resistance gene carried by the resistant line only
5. **Random plasmid loss** ([here](#5-Random-plasmid-loss)): Dynamics of a non-growing cell line initially carrying 5 copies of the same plasmid. This scenario illustrates the gradual loss of plasmids (with a maximum of one plasmid lost per cell per step) and the resulting cellular diversification, in a single, abiotic patch.
6. **Plasmid transfer** ([here](#6-Plasmid-transfer)): Dynamics of two non-growing cell lines sharing the same chromosome, with one carrying a conjugative plasmid that can be transmitted to all bacteria with the same chromosome (single, abiotic patch)   
7. **Within-patch plasmid transfer** ([here](#7-Within-patch-plasmid-transfer)): Same scenario as model 6, with an additional abiotic patch containing only the plasmid-free cell line, illustrating that plasmid transfer requires cell-to-cell contact within the same patch
8. **Plasmid range** ([here](#8-Plasmid-range)): Same scenario as model 6, with two additional cell lines from different species (i.e. carrying different chromosomes). One of this new strain can accept the plasmid, whereas the other cannot. 
9. **Plasmid limitation** ([here](#9-Plasmid-limitation)): Dynamics of four non-growing cells lines from the same species (i.e. same chromosome), each carrying a different plasmid. The plasmids are divided into two groups (i.e. backbones), with one representative from each group carrying a resistance gene. This scenario illustrate how plasmids can co-exist depending on their backbone and the 'max_count' parameter.
10. **Patch-to-patch bacterial transmission** ([here](#10-Patch-to-patch-bacterial-transmission)): Symmetric diffusion of a non-growing cell between two connected, abiotic patches
11. **Fitness costs induced by resistance gene and plasmids** ([here](#11-Fitness-costs-induced-by-resistance-gene-and-plasmids)): The growth dynamics involve four cell lines: one carrying a wild-type (WT) chromosome with no plasmid, one with a WT chromosome and a gene-free plasmid, one with a WT chromosome and a resistant plasmid, and one with a resistant chromosome. The cell lines evolve in their own abiotic patches and share resources in an additional shared patch. This scenario illustrates the transitive modulation of growth induced by gene and/or plasmid costs


# 1. Basic birth

The first model simply simulates the logistic growth of one bacterial strain in a single ecological patch without selective pressure.

```
## Logistic cell growth : model configuration

prm <- emptymodel() %>%
  chromosomeArchetype(0, fitness = 0.05, survival = 1.0) %>%
  chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>%
  patchArchetype(0, capacity = 1E9, pressure = c(0.0, 0.0)) %>% patch(0, 0) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Cell", 0, "Patch", 0,  10) 

```

![msevol_basic_growth](https://github.com/user-attachments/assets/a1f0d5b9-2586-4c1f-ad5c-a0685ebfbf18)


# 2. Natural cell death

The second model simulates the natural death of one bacterial strain in a single ecological patch without selective pressure.


```
## Natural cell death : model configuration

prm <- emptymodel() %>%
  chromosomeArchetype(0, fitness = 0, survival = 0.95) %>%
  chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>%
  patchArchetype(0, capacity = 1E9, c(0.0, 0.0)) %>% patch(0, 0) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Cell", 0, "Patch", 0, mult = 1E9)

```

![msevol_basics_2_death](https://github.com/user-attachments/assets/4079dbec-c320-4e9e-a262-1e397ae21ecf)



# 3. Antibiotic-killing

The third model illustrates the combined effect of natural cell death, occuring independently of the selective pressure imposed by the patch, and antibiotic killing induced by the selective pressure. It corresponds to the same model as the model 2, with an additional pressure in the patch. 


```
## Total cell death : model configuration

prm <- emptymodel() %>%
  chromosomeArchetype(0, fitness = 0, survival = 0.95) %>%
  chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>%
  patchArchetype(0, capacity = 1E9, pressure = c(0.1, 0.0)) %>% patch(0, 0) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Cell", 0, "Patch", 0, mult =1E9)

```

> Note that the cell line now disappears more rapidly, i.e. in ~150 time steps compared to ~400 time steps without pressure, due to the additional antibiotic killing rate.

![msevol_basics_3_killing](https://github.com/user-attachments/assets/26a7f0da-72a2-4a56-b903-807e60265c61)


<br>


# 4. Cell resistance to antibiotics

The fourth model illustrates how the resistance carried by a gene modulates the antibiotic killing. It extends the third model, initially containing only one sensitive strain, by adding in the same selective patch a resistant cell line carrying a chromosomal resistant gene.

```
## Resistance to antibiotic killing : model configuration

prm <- emptymodel() %>%
  geneArchetype(0, susc = c(0.1, 1.0), 1.0) %>% gene(0, 0) %>%
  chromosomeArchetype(0, fitness = 0, survival = 0.95) %>%
  chromosome(0, 0) %>%chromosome(1, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>% cell(1,0)%>%
  patchArchetype(0, capacity = 1E9, pressure = c(0.1, 1.0)) %>% patch(0, 0) %>%
  assign("Gene", 0, "Chromosome", 0) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Chromosome", 1, "Cell", 1) %>%
  assign("Cell", 0, "Patch", 0, mult = 5E8)%>%
  assign("Cell", 1, "Patch", 0, mult = 5E8)

```

> Note in the initial graph configuration that both chromosomes (respectively both cell lines) point to the same archetype, and thus share the same basal properties. The only difference is the addition of an ARG on one chromosome, due, for instance, to a mutation or horizontal gene acquisition. Note also that while the survival time of the resistant cell line is prolonged compared to the sensitive strain, it still remains shorter than the survival time without antibiotics (~300 time steps) due to incomplete resistance.

![msevol_basics_4_resistance](https://github.com/user-attachments/assets/ee9d2626-c603-469d-b20f-90c80d582a25)



# 5. Random plasmid loss

The fifth model illustrates the dynamics of the random loss of plasmid. It simulates the time evolution of a single cell line, containing initially 5 copies pf the same plasmid.

```
## Plasmid random loss : model configuration

prm <- emptymodel() %>%
  plasmidArchetype(0, loss = 0.05, transfer = 0.0, max_count = 10, fitness = 1.0) %>% plasmid(0, 0) %>%
  chromosomeArchetype(0, fitness = 0.0, survival = 1.0) %>% chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>%
  patchArchetype(0, 1E9, c(0.0, 0.0)) %>% patch(0, 0) %>%
  assign("Plasmid", 0, "Cell", 0, mult = 5) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Cell", 0, "Patch", 0, 1E9)

```

> Note in the graph evolution that only one plasmid per cell per time step can be lost. 

![msevol_basics_5_plasmidLoss](https://github.com/user-attachments/assets/e9783e94-c440-4ae4-ad7d-3e740eeba3b0)


# 6. Plasmid transfer

The sixth model illustrates the dynamics of plasmid conjugation. It simulates the time evolution of a cell line fully occupying a patch, where approximately 1% of the cells also contain one copy of a plasmid. Cells can accept until 5 copies of the plasmid.

```
## Plasmid transfer : model configuration

prm <- emptymodel() %>%
  plasmidArchetype(0, loss = 0.0, transfer = 0.01, max_count = 5, 1.0) %>%
  plasmid(0, 0) %>%
  chromosomeArchetype(0, fitness = 0.0, survival = 1.0) %>% chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>% cell(1,0) %>%
  patchArchetype(0, 1E9, c(0.0, 0.0)) %>% patch(0, 0) %>%
  assign("Plasmid", 0, "Cell", 1, mult = 1) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Chromosome", 0, "Cell", 1) %>%
  assign("Cell", 1, "Patch", 0, 1E7) %>%
  assign("Cell", 0, "Patch", 0, 1E9 - 1E7) %>%
  plasmidRange(0, 0)

```

> Note that the frequency of transfer depends on the cell density in the patch (using the carrying capacity as a volume). Reducing the initial proportion of donnor and/or recipient cells may strongly affect the rate of transfer. 

<br>

![msevol_basics_6_conjugation](https://github.com/user-attachments/assets/84d8b135-bed0-470f-b601-b91627aef5f2)

<br>



# 7. Within-patch plasmid transfer

The seventh model is very similar to model 6. It includes an additional patch containing only recipient cells without plasmid. While the cells can accept the plasmid, they are unable to acquire it as they are not in direct contact with it.


```
## Within-patch plasmid transfer : model configuration

# model parameters
plasmid_transfer <- 0.01
plasmid_maxcount <- 5
capacity <- 1e9
popsize_plasmid <- 1e7


prm <- emptymodel() %>%
  plasmidArchetype(0, loss = 0.0, transfer = 0.01, max_count = 5, 1.0) %>%
  plasmid(0, 0) %>%
  chromosomeArchetype(0, fitness = 0.0, survival = 1.0) %>% chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>% cell(1,0) %>%
  patchArchetype(0, 1E9, c(0.0, 0.0)) %>% patch(0, 0) %>% patch(1, 0) %>%
  assign("Plasmid", 0, "Cell", 1, mult = 1) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Chromosome", 0, "Cell", 1) %>%
  assign("Cell", 1, "Patch", 0, 1E7) %>%
  assign("Cell", 0, "Patch", 0, 1E9-1E7) %>%
  assign("Cell", 0, "Patch", 1, 1E9-1E7) %>%
  plasmidRange(0, 0)

```
<br>

![msevol_basics_7_withinTransfer](https://github.com/user-attachments/assets/4dec87cb-4f61-4e8d-8b9e-9f224a2761b3)

<br>



# 8. Plasmid range

The eighth scenario aims to illustrate the notion of plasmid range. The initial configuration is similar to the sixth model (i.e. one cell line carrying or not a plasmid, evolving into one single patch), but it includes two additional cell lines from different species (i.e. carrying different chromosomes). One of this new strain can accept the plasmid, whereas the other cannot. Both new cells lines are initially plasmid-free. Max number of plasmid per cell is limited to 1.

```
## Plasmid host range for conjugation : model configuration

prm <- emptymodel() %>%
  plasmidArchetype(0, 0.0, transfer = 0.01, max_count = 1, 1.0) %>%
  plasmid(0, 0) %>%
  chromosomeArchetype(0, fitness = 0.0, survival = 1.0) %>% chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>% cell(1,0) %>%
  chromosomeArchetype(1, fitness = 0.0, survival = 1.0) %>% chromosome(1, 1) %>%
  cellArchetype(1) %>% cell(2, 1) %>%
  chromosomeArchetype(2, fitness = 0.0, survival = 1.0) %>% chromosome(2, 2) %>%
  cellArchetype(2) %>% cell(3, 2) %>%
  patchArchetype(0, 1E6, c(0.0, 0.0)) %>% patch(0, 0) %>%
  assign("Plasmid", 0, "Cell", 0, mult = 1) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Chromosome", 0, "Cell", 1) %>%
  assign("Chromosome", 1, "Cell", 2) %>%
  assign("Chromosome", 2, "Cell", 3) %>%
  assign("Cell", 0, "Patch", 0, floor(1E6/4)) %>%
  assign("Cell", 1, "Patch", 0, floor(1E6/4)) %>%
  assign("Cell", 2, "Patch", 0, floor(1E6/5)) %>%
  assign("Cell", 3, "Patch", 0, floor(1E6/5)) %>%
  plasmidRange(0, 0)%>%
  plasmidRange(0, 1)

```

<br>

![msevol_basics_8_plasmidRange](https://github.com/user-attachments/assets/666dbd19-d3f6-4ddc-b7ca-d0c580147941)

<br>

# 9. Plasmid limitation

*msevol* introduces a limitation on the number of plasmids a cell can accumulate. This limitation applies to the number of plasmids with a given archetype, regardless of their specific content. For example, two plasmids with the same backbone but different resistance genes cannot coexist in a cell if the max_count for that backbone is set to 1. This functions similarly to an incompatibility group, though under the strong, unrealistic assumption that plasmids from the same incompatibility group share identical characteristics in terms of host range, loss rates, and conjugation rates.

The ninth model aims to illustrate this limitation. It simulates the co-circulation of four different plasmids within a single cell line evolving in a single patch without selection:
* Two plasmids with backbone 0 (i.e., the same archetype), one carrying an ARG and the other not.
* Two plasmids with another backbone, backbone 1, one carrying the ARG and the other not.

Backbone 0 is limited to one copy per cell, while backbone 1 is limited to two copies per cell. Initially, four types of cells, each containing one copy of one of the plasmids, are present in the patch. Note that plasmid loss is set to 0.



```
## Plasmid limitation : model configuration

prm <- emptymodel() %>%
  geneArchetype(0, susc = c(1.0, 1.0), fitness = 1)%>% gene(0, 0)%>%
  plasmidArchetype(0, 0.0, 0.01, max_count = 1, 1.0) %>%
  plasmid(0, 0) %>% plasmid(1,0)%>%
  plasmidArchetype(1, 0.0, 0.01, max_count = 2, 1.0) %>%
  plasmid(2, 1) %>% plasmid(3,1)%>%
  chromosomeArchetype(0, fitness = 0.0, survival = 1.0) %>% chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>% cell(1,0) %>%
  cell(2,0) %>%cell(3,0) %>%
  patchArchetype(0, 1E6, c(0.0, 0.0)) %>% patch(0, 0) %>%
  assign("Gene", 0, "Plasmid", 0) %>%
  assign("Gene", 0, "Plasmid", 2) %>%
  assign("Plasmid", 0, "Cell", 0, mult = 1) %>%
  assign("Plasmid", 1, "Cell", 1, mult = 1) %>%
  assign("Plasmid", 2, "Cell", 2, mult = 1) %>%
  assign("Plasmid", 3, "Cell", 3, mult = 1) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Chromosome", 0, "Cell", 1) %>%
  assign("Chromosome", 0, "Cell", 2) %>%
  assign("Chromosome", 0, "Cell", 3) %>%
  assign("Cell", 0, "Patch", 0, floor(1E6/4)) %>%
  assign("Cell", 1, "Patch", 0, floor(1E6/4)) %>%
  assign("Cell", 2, "Patch", 0, floor(1E6/4)) %>%
  assign("Cell", 3, "Patch", 0, floor(1E6/4)) %>%
  plasmidRange(0, 0)%>%
  plasmidRange(1,0)

```

![msevol_basics_9_plasmidLimitation](https://github.com/user-attachments/assets/a4e1e87c-31e4-4c4a-85d6-6d5b04724cca)


The following table represents the diversity of cells generated during a single run. Note that cells carrying both plasmid 0 and plasmid 1 are never observed, due to the limitation of their backbone to one copy per cell. Similarly, cells with more than two plasmids of backbone 1 (ie. plasmid 2 and plasmid 3) are also not observed. However, plasmids from different backbones can coexist in the same cell as long as their respective limits are respected.


|Cell |first| last | CellArchetype |Chromosome_0 |Plasmid_0 |Plasmid_1 |Plasmid_2 |Plasmid_3 |CellPrototype|
|-----|-----|------|---------------|-------------|----------|----------|----------|----------|-------------|
|    0|     0|  638|             0 |           1 |        1 |        0 |        0 |        0 |            0|
|    1|     0|  746|             0 |           1 |        0 |        1 |        0 |        0 |            1|
|    2|     0|  504|             0 |           1 |        0 |        0 |        1 |        0 |            2|
|    3|     0|  442|             0 |           1 |        0 |        0 |        0 |        1 |            3|
|    4|     1|  809|             0 |           1 |        1 |        0 |        1 |        0 |            4|
|    5|     1|  756|             0 |           1 |        1 |        0 |        0 |        1 |            5|
|    6|     1|  747|             0 |           1 |        0 |        1 |        1 |        0 |            6|
|    7|     1|  956|             0 |           1 |        0 |        1 |        0 |        1 |            7|
|    8|     1| 1306|             0 |           1 |        0 |        0 |        2 |        0 |            8|
|    9|     1| 1326|             0 |           1 |        0 |        0 |        1 |        1 |            9|
|   10|     1| 1500|             0 |           1 |        1 |        0 |        2 |        0 |           10|
|   11|     1| 1500|             0 |           1 |        1 |        0 |        1 |        1 |           11|
|   12|     1| 1500|             0 |           1 |        0 |        1 |        2 |        0 |           12|
|   13|     1| 1500|             0 |           1 |        0 |        1 |        1 |        1 |           13|
|   14|     1| 1384|             0 |           1 |        0 |        0 |        0 |        2 |           14|
|   15|     1| 1500|             0 |           1 |        1 |        0 |        0 |        2 |           15|
|   16|     1| 1500|             0 |           1 |        0 |        1 |        0 |        2 |           16|




<br>


# 10. Patch-to-patch bacterial transmission

The tenth model illustrates the patch-to-patch bacterial migration of one single cell initially occupying one single patch. Cell can migrate between two connected patch with symmetrical diffusion. 

> Note that the diffusion probability is set per cell per time step. If needed, it must be adjusted to the carrying capacity of the donor patch.


```
## Patch-to-patch bacterial migration : model configuration

prm <- emptymodel() %>%
  chromosomeArchetype(0, fitness = 0.0, survival = 1.0) %>% chromosome(0, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>%
  patchArchetype(0, 1E9, c(0.0, 0.0)) %>% patch(0, 0) %>% patch(1, 0) %>%
  diffusion(0, 1, diffusion = 0.005, symmetric = TRUE ) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Cell", 0, "Patch", 0, 1E9)

```

<br>

![msevol_basics_10_cellDiffusion](https://github.com/user-attachments/assets/19d2dc04-208e-4792-aee7-91033f1e83e5)

<br>



# 11. Fitness costs induced by resistance gene and plasmids

Finally, the eleventh model illustrates the fitness growth penalization imposed by ARG and/or plasmids to the cell. This scenario simulates the competitive growth of four cells with the same basal growth probability (i.e. encoded by the same chromosomal archetype, with a basal growth probability of 0.1) but differing in ARG and plasmid contents : 
* the first cell is free of plasmids and ARGs (i.e. no growth penalization); 
* the second cell contains a chromosomal ARG (i.e. growth penalization of 0.8); 
* the third cell carries one copy of an ARG-free plasmid (i.e. growth penalization of 0.95, corresponding to the fitness of the plasmid backbone); 
* the fourth cell contains  one copy of an ARG-bearing plasmid (i.e. combined growth penalization for both ARG and plasmid, 0.8 × 0.95). All other parameters (e.g. survival, pressure, plasmid loss, or transfer) were set to neutral values to isolate the effects of growth. 

Cells are assumed to grow independently from each other in their own patch, or together is one additional patches in which they compete for resources.


```
## Fitness modulation : model configuration

prm <- emptymodel() %>%
  geneArchetype(0, c(1.0, 1.0), fitness = 0.8) %>% gene(0, 0) %>%
  chromosomeArchetype(0, fitness = 0.1, survival = 1.0) %>%
  chromosome(0, 0) %>% chromosome(1,0)%>%
  plasmidArchetype(0, 0.0, 0.0, 1, fitness = 0.95) %>%
  plasmid(0, 0) %>% plasmid(1, 0) %>%
  cellArchetype(0) %>% cell(0, 0) %>% cell(1,0)%>% cell(2,0)%>%cell(3,0) %>%
  patchArchetype(0, 1E9, c(0.0, 0.0)) %>%
  patch(0, 0) %>% patch(1, 0) %>% patch(2, 0) %>%patch(3, 0) %>%
  patch(4, 0) %>%
  assign("Gene", 0, "Chromosome", 1) %>%
  assign("Gene", 0, "Plasmid", 1) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Chromosome", 1, "Cell", 1) %>%
  assign("Chromosome", 0, "Cell", 2) %>%
  assign("Chromosome", 0, "Cell", 3) %>%
  assign("Plasmid", 0, "Cell", 2) %>%
  assign("Plasmid", 1, "Cell", 3) %>%
  assign("Cell", 0, "Patch", 0, 1E3)%>%
  assign("Cell", 1, "Patch", 1, 1E3)%>%
  assign("Cell", 2, "Patch", 2, 1E3)%>%
  assign("Cell", 3, "Patch", 3, 1E3)%>%
  assign("Cell", 0, "Patch", 4, 1E3/4)%>%
  assign("Cell", 1, "Patch", 4, 1E3/4)%>%
  assign("Cell", 2, "Patch", 4, 1E3/4)%>%
  assign("Cell", 3, "Patch", 4, 1E3/4)

```

> Note that exclusion of cells by the fittest is not observed here in the shared resource environment because the death rate is set to 0. Reducing cell survival to below 1 would lead to exclusion of all cell lines except the fittest carrying no ARG nor plasmid. 

<br>

![msevol_basics_11_FitnessCost](https://github.com/user-attachments/assets/9f4f5337-f860-4811-8d5b-69ba6df516b7)

<br>
