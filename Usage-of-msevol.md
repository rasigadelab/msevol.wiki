<br>
In this section, we will demonstrate how to use *msevol* with a simple toy model that includes at least one instance of each type of admissible agent and edge, in order to illustrate how to configure a model with R. The corresponding R script can be found in the script [msevol_toy_example.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_basics/msevol_toy_example.R) of the GitHub repository. 

Running a simulation involves the following steps:
1. [Set up](#Pre-simulation-instructions)
2. [Model initialization](#Configure-a-new-model)
3. [Check configuration](#Checking-the-validity-of-a-configuration)
4. [Run the simulation]


# Toy scenario

Briefly, the toy model simulates a bacterial strain being either sensitive or resistant to two antibiotics.  Moderate resistance to the first antibiotic is conferred by a chromosomal resistance gene, while near-complete resistance to the second antibiotic is encoded by a conjugative resistance plasmid carrying a resistance gene. 

This multi-drug resistant bacterial cell can circulate between two interconnected patches (or metapopulations), each exposed to a different antibiotic.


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






