# Toy scenario

In this section, we will demonstrate how to use *msevol* with a simple toy model that includes at least one instance of each type of admissible agent and edge, in order to illustrate how to configure a model with R. The corresponding R script can be found in the script 
[msevol_toy_example.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_basics/msevol_toy_example.R) of the GitHub repository. 

Briefly, the toy model simulates a bacterial strain being either sensitive or resistant to two antibiotics.  Moderate resistance to the first antibiotic is conferred by a chromosomal resistance gene, while near-complete resistance to the second antibiotic is encoded by a conjugative resistance plasmid carrying a resistance gene. This multi-drug resistant bacterial cell can circulate between two interconnected patches (or metapopulations), each exposed to a different antibiotic.

Running a simulation involves the following steps:
1. [Set up](#Pre-simulation-instructions)
2. [Model initialization](#Configure-a-new-model)
3. [Check configuration](#Checking-the-validity-of-a-configuration)
4. [Run the simulation](#Running-a-single-simulation)  (if repeated runs are needed, see [Running several simulation in parallel](#Parallel-simulations))
5. [Output analysis](#Analyzing-the-simulation-R-output)
6. [Starting a new simulation from the output ("Hot restart")](#Hot-restart)

(see resulting outputs at the [end](#Outputs) of this tutorial)


# Pre-simulation instructions

Before any R simulations with msevol, you must : 
1. Set the working directory to the "Rmsevol" root folder containing a "bin" subdirectory with the "msevolcli.exe" executable file in it. 
2. Load all relevant packages, including Rmsevol, data.table, bit64, tidyr, ggplot2 and visNetwork.  

```
##----------------------------------------------------------------------------##
## Options, packages and generic functions
##----------------------------------------------------------------------------##

## WORKING DIRECTORY
## Make sure the the working directory is a  root folder that directly contains 'bin' (with the msevolcli.exe executable in it)
## e.g. replace "C:/Users/Lenuzza/Desktop/git_msevol" with the path of the folder where you cloned the msevol repository

setwd("C:/Users/Lenuzza/Desktop/git_msevol/Rmsevol/")


##  LOAD PACKAGES

library(data.table)
library(tidyr)
library(ggplot2)
library(visNetwork)
library(bit64)
library(Rmsevol)

```


# Configure a new model

##  Initializing an empty model

The first step is to create an empty model, using the function `emptymodel()` without argument. It creates a list containing the 22, initially empty, data tables composing the model. 

``` 
prm <- emptymodel() 

```

## Creating archetypes

Next step is to declare which vertices to include, including agents and archetypes. Archetypes are created using a set of functions named `xxxArchetype`,  where *xxx* is the name of the archetype (e.g. `geneArchetype`, `plasmidArchetype`, `chromosomeArchetype`, `cellArchetype` or `patchArchetype`). 

These functions take as inputs :
* a model to which the archetype will be added (via the *prm* argument), 
* an ID to assign to the archetype (argument *id*); and 
* additional arguments defining the attributes of the archetype. 

The functions add a row to the corresponding *Vertex_aaaArchetype* table of the *prm* model object. 

> Note that managing identifiers is the user's responsibility: user must ensure that  identifiers are unique within each type of archetype.

```
## Gene archetypes with 'id', 'susc' (= sensitivity to antibiotics) and
## 'fitness' (= cost limiting cell birth)

prm <- prm %>%
  geneArchetype(id = 0, susc = c(0.5, 1.0), fitness = 0.95)%>%
  geneArchetype(id = 1, susc = c(1.0, 0.01), fitness = 0.95)


## Chromosome archetype with 'fitness' (= basal growth probability) and 
## 'survival' (= basal survival probability) of the bacteria carrying the 
## chromosome

prm <- prm %>%
  chromosomeArchetype(id = 0, fitness = 0.1, survival = 0.95)


## Plasmid archetype with 'loss' (= random loss probability),
## 'transfer' (= probability of that a recipient cell can accept the plasmid 
## during a donor-recipient cell contact), 'max_count' (= maximum copy number 
## of plasmids from this archetype per cells), and 'fitness' (= cost of the 
## plasmid backbone, limiting cell birth basal probability) 

prm <- prm %>% 
 plasmidArchetype(id = 0, loss = 1e-3, transfer = 1e-4, max_count = 1,
                   fitness = 1.0)


## Cell archetype (no attribute)
prm <- prm %>% 
  cellArchetype(id = 0)


## Patch archetypes with 'capacity' (= carrying capacity) and 'pressure' (=
## probability that a sensitive cell in this patch dies due to the effect of
## each individual antibiotics)

prm <- prm %>%
  patchArchetype(id = 0, capacity = 1e6, pressure = c(0.01, 0.0))%>%
  patchArchetype(id = 1, capacity = 1e6, pressure = c(0.0, 0.01))

```


##  Creating agents
Agents with a label and intrinsic properties (i.e. archetype) are created using functions `gene()`,  `chromosome()`, `plasmid()`, `cell()` or `patch()`. These functions all take as arguments:
* a model to which the archetype will be added (prm argument);
* an ID to assign to the agent (argument id); and 
* the ID of the corresponding archetype defining the agent intrinsic properties (type argument). 

Each call to one of these functions automatically creates a row in the corresponding *Vertex_aaa* data table (=creation of the agent's vertex) and in the corresponding *Edge_aaaArchetype_aaa_Multiplicity* (=creation of the archetype $`\rightarrow`$ agent inclusion edge with multiplicity of 1). 

> At this stage, there must be one entry per unique agent, i.e. per unique combination of content and archetype, even though the content has not yet been assigned. 

> As for the archetypes, it is important to note that managing identifiers  is the user’s responsibility: the user must ensure that agent identifiers are unique within each type of agent, and that the associated archetype actually exists.

```
## All the agents were created using the same structure (id, type)
## without any additional attributes. These are automatically 
## managed by their contents, including archetypes.

prm <- prm %>%
  gene(id = 0, type = 0) %>%
  gene(id = 1, type = 1) %>%
  plasmid(id = 0, type = 0) %>%
  chromosome(id = 0, type = 0) %>%
  chromosome(id = 1, type = 0) %>%
  cell(id = 0, type = 0)%>%
  cell(id = 1, type = 0)%>%
  patch(id = 0, type = 0)%>%
  patch(id =1, type = 1)

```


##  Containee/container assignation (i.e. declaration of inclusion edges)

Declaration of inclusion edge between agents is set by a generic function `assign(prm, from, source, to, target, mult = 1)`, where :

* *prm* is the model in which to add the edges
* *from* is a string specifying the type of the containee agent (e.g. "Gene", "Chromosome", "Plasmid" or "Cell")
* *source* is the typed ID of the containee agent (integer)
* *to* is a string specifying the type of the container agent (e.g.  "Chromosome", "Plasmid", "Cell" or "Patch"
* *target* is the typed ID of the container agent
* *mult* is the number of containee to include in the container. Default is set to 1

Each call to `assign` adds a row in the corresponding *Edge_from_to_Multiplicity* data table of the *prm* object.  

> As previously, it remains the user’s responsibility to ensure that agent identifiers of sources and edges actually exist in the vertices data tables.

```
## Creation of inclusion edges

prm <- prm %>%
  assign("Gene", 0, "Chromosome", 1, mult = 1) %>%
  assign("Gene", 1, "Plasmid", 0, mult = 1) %>%
  assign("Chromosome", 0, "Cell", 0) %>%
  assign("Chromosome", 1, "Cell", 1) %>%
  assign("Plasmid", 0, "Cell",  1) %>%
  assign("Cell", 0, "Patch", 0, mult = 100)%>%
  assign("Cell", 1, "Patch", 0, mult = 100)

```


## Declaration of other edges [optional]

The final step is to configure optional diffusion and plasmid range edges.

**Diffusion edges** are created through a call to the function `diffusion(prm, source, target, diffusion, symmetric = T)` where:
* *prm* is the model in which to add the edge
* *source* is the typed ID of the donor patch
* *target* is the typed ID of the recipient patch
* *diffusion* is the probability that a cell from the donor patch migrates to the recipient patch during a simulation time step
* *symmetric* is a Boolean that indicates whether the diffusion is identical in both directions (i.e. from source to target and from target to source). If set to TRUE,  the function adds two rows to the `Edge_Patch_Patch_Diffusion` table with inverted source and target IDs but the same diffusion attributes. If set to FALSE, it adds only one row corresponding to the declared edge.

```
## Creation of “diffusion” edges

prm <- prm %>% diffusion(0,1, diffusion = 1e-4, symmetric = TRUE)

```


**Plasmid range edges** are created through a call to the function `plasmidRange(prm, source, target)` where:
* *prm* is the model in which to add the edge
* *source* is the typed ID the plasmid archetype 
* *target* is the typed ID of the chromosome archetype

This edge means that any cell agent carrying a chromosome with archetype *target* (whatever its content in term of resistance genes) can accept plasmids with archetype  *source* (whatever its content in term of resistance genes) during a plasmid transfer event. 

Each call to the  `plasmidRange` function adds a row in the *Edge_PlasmidArchetype_ChromosomeArchetype_PlasmidRange* data table (note the order of 'plasmid' and 'chromosome' in the table name, which helps to easily remember the correspondence between the 'source' and 'target' arguments.)


```
## Creation of “PlasmidRange” edges

prm <- prm %>% plasmidRange(source = 0,target = 0)

```

<br>


# Checking the validity of a configuration

All configuration except the declaration of the empty model can be performed in any order. Each function modifies a data table without validating the modification. It is the user's responsibility to ensure that there are no duplicate archetypes, agents, or edges, and that all 'source' and 'target' IDs in the 'edge' tables correspond to declared vertices.  It is therefore strongly advised to check the validity of your configuration using both visualization (via the `mse1.plot_graph` function) and the `mse1.diagnose_model` function, which checks for common configuration errors.

##  Visualization

The function `mse1.plot_graph` allows to visualize the configuration of a R *msevol* model object as an interactive "visNetwork" graph. This graph offers an intuitive and dynamic representation of the MDAG structure, making it easier to identify potential errors in the configuration setup. This function takes as input :

* A model configuration (*mseprm*): the main input that defines the structure of the model to plot;
* A vector specifying which categories of agents to display (*vertices_type*): the default includes all agent types, i.e., `vertices_type = c("Patch", "Cell", "Chromosome", "Plasmid", "Gene")`. All selected vertices are displayed as round nodes, labeled with their typed ID, and colored according to their type. 
* A Boolean specifying whether archetypes should be displayed (*add_archetype*): by default, this is set to TRUE. Only archetypes of selected *vertices_type* are represented, as rectangular nodes colored according to their types. They are labelled with their typed ID and the values of their attributes.
* A vector specifying which categories of edges to display (*edges_type*): the default includes all edge types, i.e. `edges_type = c("inclusion", "plasmid_range", "diffusion")`. Note that plasmid range edges are only shown if archetypes are explicitly represented, and diffusion edges are displayed only when patches are visualized.
* A vector specifying the color for each vertex type (*color_map*): by default, patches are orange, cells are yellow, chromosomes are green, plasmids are blue, and genes are red. Colors must be provided as hexadecimal codes (e.g. #FF7043 for patches) so that transparency can be applied when plotting archetypes in the same color.
* A string specifying the layout of the graph (*layout*): this can be "hr" (hierarchical layout), "fr" (Fruchterman-Reingold layout), or "free" (no specified layout). Note that default "hr" layout merges all edges between two nodes into a single edge, which can obscure proper visualization of unbalanced bidirectional patch-to-patch diffusion. 

The function plots the network in the R viewer and returns the "visNetwork"  graph for further display customization if desired.

```
## Default visualization of the graph
mse1.plot_graph(prm)
```


## Non-exhaustive diagnosis
The function `mse1.diagnose_graph` examines a model configuration for common errors that may prevent the simulator from running correctly. It checks for: 
* duplicated typed IDs; 
* duplicated edges (i.e. edges with identical type, source, and target, regardless of their attributes); and 
*  the actual existence of 'source' and 'target' vertices for every declared edge. Additionally, it verifies that a 'plasmidRange' edge exists for any declared plasmid archetype with a non-zero transfer rate. 

```
## Diagnosis of a configuration
mse1.diagnose_model(prm)

```

This function displays warnings directly in the R console when an issue is detected. Examples of common errors in configuration can be found in the R script [msevol_frequent_configuration_errors.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_basics/msevol_frequent_configuration_errors.R).

<br>


# Running a single simulation

Once the model is configured, the simulation is launched using the R function `mse_run` with the arguments :
* *prm* that specifies the initial configuration.
* *path* that defines the name used by the simulator to create folders for storing input (`bin/path_in`) and output (`bin/path_out`) .csv files. If these folders already exist, they will be overwritten without warning.
* *n_steps* and *n_writes* that specify, respectively, the number of steps to run between each intermediate save of the evolving model state and the total number of saves. For example, with n_steps = 100 and n_writes = 2, the simulation will run for a total of 200 time steps and model states will be saved at t = 0, 100, and 200.
* *s1* and *s2* that represent two random seeds used for random number generation.


```
# Performing a single simulation

res <- mse_run(prm, path = "toy_example", n_steps = 1,
               n_writes =5000, 
               s1 = sample(1e9, 1),
               s2 = sample(1e9, 1))
```  

The `mse_run` function converts the initial R *prm* configuration into a format readable by the executable. Specifically, it writes the 22 .csv data files into the folder "bin/toy_example_in". The C++ core simulator then reads these files and generates 22 corresponding output .csv files in the folder "bin/toy_example_out", which append the `n_writes` intermediate configurations, along with an additional 'step' column indicating the save time. Finally, the R simulation function parses the output folder and creates the R res object, that can be handled by R to analyze the simulations.

<br>

The function `mse1.cleanup_csv` can be called after a run to delete all .csv files if they are no longer needed, to prevent the accumulation of multiple small files.

```
## delete input and output .csv tables generated in the 'bin' folder by the
## execution of the simulator

mse1.cleanup_csv("toy_example")

```

<br>

# Analyzing the simulation R output

## Following the size of the unique populations of agents (= element count)

The simulation output captures the ecosystem dynamics as a series of appended MDAG graph configurations, stored in data tables formatted like relational databases. This representation enables tracking the population size of agents with a given typed ID over time, within their various direct or higher-level containers.

The total count of all agents of a given type (e.g. cells) **within their direct containers** of a fixed type (e.g. patches) can be obtained using the function `count_from(left, right, mgraph)`. Here, *left* refers to the type of the contained agent, while *right* specifies the type of the direct container agent. *mgraph* is the multigraph R object resulting from the simulation. This function simply returns the table *Edges_left_right_Multiplicity*, where the number of agents in a direct container corresponds to the edge multiplicity.

The total count of all agents of a given type (e.g. genes) **within an indirect container** of a fixed type (e.g. patches) can be obtained through successive calls to the function `count_in(l, right, graph)`. In this case,   *l* is a table that provides the number of agents in a type of container L (e.g. the results from `count_from("Plasmid", "Cell", res)`,  or any result of previous call of `count_in`), and *right* specifies the type of the direct containers of L (e.g. 'Patch'). 

```
##----------------------------------------------------##
## Examples of count_from and count_in usages 
##----------------------------------------------------##


## Number of cells in patches (direct estimation)
n_cells_in_patches <- count_from("Cell", "Patch", res)


## Number of plasmids in patches (indirect estimation)
n_plasmids_in_patches <- 
  count_from("Plasmid", "Cell",  res) %>%
  count_in("Patch", res)


## Number of genes in patches (indirect estimation)
## Genes can be located on either chromosomes or plasmids, allowing for multiple 
## pathways from genes to patches. Note that in this case, the user must combine 
## both plasmidic and chromosomal gene results, either at the cell level
## or directly at the patch level (see code below).

n_genes_in_chrom_in_patches <-  
  count_from("Gene", "Chromosome",  res) %>%
  count_in("Cell", res) %>% 
  count_in("Patch", res)
  

n_genes_in_plas_in_patches <-
  count_from("Gene", "Plasmid",  res) %>%
  count_in("Cell", res) %>%
  count_in("Patch", res)


n_genes_in_patches <-
  rbind(n_genes_in_chrom_in_patches,
        n_genes_in_plas_in_patches)[
          ,
          .(multiplicity = sum(multiplicity)),
          by = list(Gene, Patch, step)]

```

The output consists of tables where the first column (named after the type of the containee agents) contains a set of containee’s typed IDs, the second column (named after the type of the container agents) contains a set of container’s typed IDs, the third column (named ‘multiplicity’) contains the number of containee IDs nested in each container ID, and the fourth column (named ‘step’) contains the time step. Note that, except in a few specific cases, the tables only include entries with non-zero multiplicity (i.e., not all possible combinations of containee ID, container ID, and step are included), so direct computation of summary statistics may be biased without prior table completion (with the function `mse1.add_zero_step(dt)` for instance).


## Fusion of Cell IDs representing the same cell population

During a simulation, any agent whose total count in the ecosystem drops to zero after an event is removed. If the same agent reappears later, a new agent is created with a different index (note that a previously used type index is never reused). Consequently, it may be necessary to group the indices representing the same populations in order to track the complete dynamics of a given agent population. 

With the current biological model, this phenomenon only concerns cells that can lose plasmids and then reacquire them. The diversity of cells can be explored  using the function `mse1.describe_cells(res)`, which returns a data table with the following columns:
* **Cell**, containing the cell IDs recorded during a simulation
* **first**, containing the first recorded time step of detection
* **last**, containing the last recorded time step of detection
* **CellArchetype**, containing the typed ID of the associated cell archetype
* **Chromosome_idx** (where idx is a chromosome type ID) and **Plasmid_idy** (where idy is a plasmid type ID), describing the direct content of the cell in a wide format
* **CellPrototype**, defining indexes based on content (including the archetype). 

> Note that different cell IDs with the same prototype cannot overlap in time.

```
## Cells diversity observed during the simulation
cells_description <- mse1.describe_cells(res)

```

> Remark : User that would like to combine several individual runs is advised to manually add a label instead of keeping directly the 'CellPrototype' information. Indeed, although the grouping does not change between different run, the integer used as prototype depends on the apparition time of the agent, that may differ from run to run.

```
## Example of manual annotation for further use (plot color, between-run comparison)

cells_description[Chromosome_0== 1 & Plasmid_0 == 0, cell_label:= "Ch0"]
cells_description[Chromosome_0== 1 & Plasmid_0 > 0, cell_label:= paste0("Ch0 + ", Plasmid_0, " plas", sep = "")]
cells_description[Chromosome_1== 1 & Plasmid_0 == 0, cell_label:="Ch1"]
cells_description[Chromosome_1== 1 & Plasmid_0 > 0, cell_label:= paste0("Ch1 + ", Plasmid_0, " plas", sep = "")]

```



##  Visualizing the dynamics

The resulting 'count' and 'cell' description data tables can then be used to plot the dynamical behavior of any given simulated agents. The following examples demonstrate how to visualize cell dynamics from a single simulation of the toy example, using the R visualization package ggplot2.

```
##------------------------------------------------------------------------
## Within-patch cell dynamics
##------------------------------------------------------------------------

## Data formatting : merging n_cells_in_patches and cell_dynamics

n_cells_in_patches <- merge(n_cells_in_patches, 
                            cells_description[, c("Cell", "cell_label")], 
                            by = "Cell")


## Plotting within patch cells dynamics
p1 <- ggplot(data = n_cells_in_patches , 
               mapping = aes(x = step, y = multiplicity, 
                             group = interaction(cell_label, Patch),
                             color = cell_label))+
    geom_line(linewidth = 1.2)+
    xlab("Time (in step)")+
    ylab("Cell count")+
    theme_bw()+
    facet_wrap("Patch")+
    scale_colour_manual(name = "Cell type",
                        values = RColorBrewer::brewer.pal(4, "Dark2"))

plot(p1)


##------------------------------------------------------------------------
## Total cell dynamics (sum on all patches)
##------------------------------------------------------------------------
## Please refer the data.table package documentation to manipulate
## “count” tables (https://cran.r-project.org/web/packages/data.table/index.html)


## computing 

n_cells <- n_cells_in_patches[, .(multiplicity = sum(multiplicity)),
                              by = list(cell_label, step)]

## plot
p2 <- ggplot(data = n_cells , 
               mapping = aes(x = step, y = multiplicity, 
                             group = cell_label,
                             color = cell_label))+
    geom_line(linewidth = 1.2)+
    xlab("Time (in step)")+
    ylab("Cell count")+
    theme_bw()+
    scale_colour_manual(name = "Cell type",
                        values = RColorBrewer::brewer.pal(4, "Dark2"))

```

<br>


# Hot restart

It may be advantageous to design modeling scenarios where parameters evolve over time, such as fluctuating selective pressures across different patches. Currently, this type of scenario cannot be directly simulated using one single C++ run. However, it can be implemented in R with some adjustments to the regular output, including (1) the formatting the new configuration based on the final state from a run with fixed parameters, and (2) the merge of the successive outputs into one single output.

The function `mse1.extract_prm_from_mseres(mseres, step)` takes as input a single run output from R (which includes the graph state at multiple time points) and a specified step to extract. It returns a well-structured graph state for that specific time step. The tables in this object can then be updated either directly (e.g. by modifying intrinsic features of certain archetypes or adjusting the edge multiplicity) or via configuration functions, allowing the creation of new agents or new edges.

The new simulation run, based on the updated configuration, starts at time zero. The function `mse1.shift_step(mseres, shift_in_step = 0)` adjusts all the time steps in the new result so that this output can be seamlessly appended to previous runs using the function `mse1.merge_res(first, second)` without creating temporal overlaps, excepting the time of "restart". The resulting object can  then be analyzed as a single run result using the previously described `count_in`, `count_from` and `mse1.describe_cells` functions. 


Using the toy example as a starting point, the code below simulates the scenario in which a second antibiotic is introduced into the first patch after 5000 time steps (i.e. at the end of the previous run).

```
## Extraction of the new input
new_prm <- mse1.extract_prm_from_mseres(res, step = 5000)

## modification of the pressure of patch ID = 0
new_prm$Vertex_PatchArchetype[id ==0, pressure.1:= 0.01]

## Verification of the new configuration
mse1.plot_graph(new_prm)


## Re-run the simulation with clean_up
new_res  <- mse_run(new_prm, 
                    path = "toy_example_run2", 
                    n_steps = 1,
                    n_writes =5000, 
                    s1 = sample(1e9, 1),
                    s2 = sample(1e9, 1))

mse1.cleanup_csv("toy_example_run2")


## Merging results
res <- mse1.merge_res(res, 
                      mse1.shift_step(new_res, 5000))

```


# Parallel simulations
*msevol* is a stochastic framework, thus running simulations in parallel can be useful to rapidly perform multiple repetitions accounting for the inherent randomness. Below is a basic, repetitive run of the toy example: the parallel execution is easily managed using R packages (specifically `foreach` and `doParallel`). The only points the user needs to be mindful of are:
* during the run, ensure that each core is assigned a different storage directory to avoid conflicts between runs.
* during the analysis, ensure the correct correspondence between the Cell IDs (e.g. common label based on cell's contents).

```
##---------------------------------------------------------
## Example of parallel, repeated runs of the toy example
##---------------------------------------------------------


## Load R package for parallel computing
library(foreach)
library(doParallel)


## Initialize cluster (here max 5)
n_cores <- min(c(5, detectCores()[1]-1))
cl <- makeCluster(n_cores)
registerDoParallel(cl)


## Parallel execution of the same model
N_repetition <- 10
results <- foreach(i = 1:N_repetition, 
                   .packages = c("data.table", "tidyr")) %dopar% {
                     
                     ## Specify the 'res' temporary folder
                     csvres_folder_i <- paste("toy_example_parallel_", i, sep = "") 
                     
                     ## run the simulation (with cleaning !!!!)
                     res_i <- mse_run(prm, csvres_folder_i, 1, 5000, s1 = sample(1E9,1))
                                          mse1.cleanup_csv(csvres_folder_i)
                     
                     ## Export results
                     res_i
                   }


## stop cluster
registerDoSEQ()
stopCluster(cl)


## Analyse results - Within-patch dynamics

n_cells_per_patches <- rbindlist(
    lapply(results,
           function(mylist){
             
             ## cell count
             n_cells <- count_from("Cell", "Patch", mylist)
             
             ## cell annotation
             cell_desc <- mse1.describe_cells(mylist)
             
             cell_desc[Chromosome_0== 1 & Plasmid_0 == 0,cell_label:= "Ch0"]
             
             cell_desc[Chromosome_0== 1 & Plasmid_0 > 0, 
                       cell_label:= paste0("Ch0 + ", Plasmid_0,  " plas", sep = "")]
             
             cell_desc[Chromosome_1== 1 & Plasmid_0 == 0,cell_label:="Ch1"]
             
             cell_desc[Chromosome_1== 1 & Plasmid_0 > 0, 
                       cell_label:= paste0("Ch1 + ",  Plasmid_0, " plas", sep = "")]
             
             
             n_cells  <- merge(n_cells,cell_desc [, c("Cell", "cell_label")],by = "Cell")
             return(n_cells)
           }),
    idcol = "repetition")

## Plot
ggplot(data = n_cells_per_patches, 
       mapping = aes(x = step, y = multiplicity, 
                     group = interaction(cell_label, Patch, repetition),
                     color = cell_label))+
  geom_line()+
  xlab("Time (in step)")+
  ylab("Cell count")+
  theme_bw()+
  facet_wrap("Patch", ncol = 1, nrow = 2)+
  scale_colour_manual(name = "Cell type",
                      values = RColorBrewer::brewer.pal(4, "Dark2"))

```

<br>


# Outputs

Let us recall that the model simulates the dynamics of two cell lines: one strain fully sensitive to antibiotics (carrying chromosome 0 with no ARGs or plasmids; represented by the green, solid line) and one strain resistant to two antibiotics (carrying chromosome 1 with an ARG responsible for resistance to antibiotic A, and a plasmid with an ARG providing resistance to another antibiotic B; represented by the pink, solid line). Initially, both cell lines evolve in a patch with selective pressure from antibiotic A only (Patch 0) and can migrate from Patch 0 to another patch with selective pressure from antibiotic B only (Patch 1). 

Figure [D] illustrates the result of the first single run (left = temporal dynamics of the cells across the entire environment, right = within-patch dynamics). It can be observed that both cell lines initially grow but are progressively replaced by two new cell lines derived from the original ancestors: one cell line resistant only to antibiotic A (i.e. carrying chromosome 1 with the A-resistant ARG), derived from the multi-resistant cells by losing the costly, unnecessary plasmid in Patch 0 (blue, solid line); and one cell line resistant only to antibiotic B (i.e. carrying the sensitive chromosome 0 and the B-resistant plasmid), derived from the sensitive cells through acquisition of a resistant plasmid in Patch 1 (maroon, solid line). 

Figure [E] illustrates the results of 10 parallel run of the same initial configuration. Same dynamics are observed.

Figure [F] illustrates the result of the "hot restart", in which simulation [D] was used to start a new run in which a pressure B was introduced at time = 5000 to patch 0 (in addition to pressure A initially present in this patch).  One can observe that in patch 0,  cells with chromosomal A-resistance were progressively replaced by cells carrying the B-resistance, the winner being the strain carrying both the A-resistant chromosome and the B-resistant plasmid.

<br>

<u> Figure: Toy example </u>

> _The following figure illustrates the simulated ecosystem, including the nested view of the initial configuration [A] its msevol MDAG representation [B], and the cells observed during the run [C]. [D] represents results of a single run; [E] = results of 10 repeated runs; [F] = addition of the second pressure in patch 0 at t= 5000)._

![msevol_toy_example](https://github.com/user-attachments/assets/0ebf78a9-b9f9-4c56-9433-87b45180c726)


<br>




