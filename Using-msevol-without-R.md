# Running a simulation with the pilot *msevol* AMR ecosystem   

## Simulation process

The *msevol* simulator first parses a set of .csv files containing the user-defined, initial configuration of the ecosystem (see [format](#Input-format)). Then it runs one single, stochastic simulation on this run for a user-defined number of steps. At each time step, the graph is evolved through the sequential application of the model [events](https://github.com/rasigadelab/msevol/wiki/Current-Biological-Model#Biological-Events); and *msevol* regularly stores the current graph configuration in output .csv files structured similarly to the input files, with an additional column indicating the corresponding time of saving. 

> It is important to note that each event is applied to agents and/or edges in random order to avoid any bias related to the processing sequence. This ensures that no agent is systematically favored due to its position in the order during the application an event (e.g. the first bacterial cell to experience the birth event have access to more resources than the second). However, to date, the events are applied sequentially in a fixed order, which may slightly bias the occurrence of certain events. For example, cell death systematically occurs after the growth event, which increases the available pool of bacteria for this event, resulting in an apparent mortality rate that is slightly higher than what would expected from the input death probability. Nevertheless, this bias applies uniformly across all agents and should not favor one over the other. 


## Input format

The C++ simulator reads a set of .csv files containing the initial configuration of the ecosystem (i.e. the user-defined sets of unique agents and their hierarchical relationships), organized as a relational database. These files include details about the graph's vertices (such as IDs and optional attributes) and additional files describing the relationships between vertices, i.e. the edges (including source, target, and optional edge attributes like multiplicity). Due to the requirements of our C++ implementation based on metaprogramming, it is necessary to have one table for each type of admissible vertex and one table for each admissible type of edge, resulting in a total of 22 different tables whose names and format are detailed in below.

<br>

<details>
  <summary>  Format of 'Archetype' data tables </summary>

<br>

_Tables of archetypes (i.e. labels) stores the intrinsic properties of all the unique containers._

<br>
 
|Name	|# Column	|Column’s name and types|
|-------|---------------|-----------------------|
|Vertex_GeneArchetype	|4	|id [positive integer] <br> susceptibility.0 [0<numeric ≤ 1] <br> susceptibility.1 [0<numeric ≤ 1] <br> fitness [0 ≤numeric ≤ 1] | 
|Vertex_ChromosomeArchetype	|3	|id [positive integer] <br> fitness [0 ≤numeric ≤ 1]  <br> survival [0 ≤numeric ≤ 1] |     
|Vertex_PlasmidArchetype	|5	|id [positive integer]  <br> loss [0 ≤numeric ≤ 1]  <br> transfer [0 ≤numeric ≤ 1]  <br> max_count [positive integer]  <br> fitness [0 ≤numeric ≤ 1]|
|Vertex_CellArchetype	|1	|id [positive integer]
|Vertex_PatchArchetype	|4	|id [positive integer]  <br> capacity [0<numeric]  <br> pressure.0 [0 ≤numeric ≤ 1]  <br> pressure.1 [0 ≤numeric ≤ 1]|   

</details>

<details>
  <summary>  Format of actual 'Agent' data tables </summary>

<br>

_Agent tables only store identifiers, as the current properties are not user-configurable. These properties depend on the agent's archetype and content and are automatically updated by the simulator during a simulation. It is important to note that the identifiers in each table must be unique (typed IDs)._

<br> 
 
|Name	|# Column	|Column’s name and types|
|-------|---------------|-----------------------|
|Vertex_Gene	|1	|id [positive integer] |
|Vertex_Chromosome	|1	|id [positive integer]| 
|Vertex_Plasmid	|1	|id [positive integer]| 
|Vertex_Cell	|1	|id [positive integer]|
|Vertex_Patch	|1	|id [positive integer]| 

</details>


<details>
  <summary>  Format of 'Edge' data tables </summary>

<br>

_Admissible inclusion edges tables are all named “Edge_**containee**_**container**_Mutliplicity”, where  **containee** and **container** refer to one of possible agent (e.g. Gene, Plasmid, Chromosome, Cell or Patch) or labels (e.g. GeneArchetype, PlasmidArchetype, ChromosomeArchetype, CellArchetype or PatchArchetype). Each table contains three columns identically named ‘source’, ‘target’ and ‘multiplicity’. The ’source’ (resp. ‘target’) points to an identifier in the "Vertex_ containee“ (resp. "Vertex_ containee") table, and `multiplicity` stores the number of containees. Other admissible edges includes patch-to-patch diffusion edges (`Edge_Patch_Patch_Diffusion`) and plasmid host range edges (`Edge_PlasmidArchetype_ChromosomeArchetype_PlasmidRange`). These tables follow the same format as the inclusion edges, with columns for `source`, `target`, and, when applicable, `attribute`. The source and target reference identifiers from the relevant vertex tables, as indicated by the edge table name._

<br> 
 
|Name	 | Source |table	|Target |table	|Attribute |
|--------|--------|-------------|-------|-------|----------|
|Edge_GeneArchetype_Gene_Multiplicity |	GeneArchetype  |	Gene	|multiplicity |
|Edge_CellArchetype_Cell_Multiplicity |	CellArchetype	|Cell	| multiplicity|
|Edge_PlasmidArchetype_Plasmid_Multiplicity |	PlasmidArchetype |	Plasmid	multiplicity |
|Edge_ChromosomeArchetype_Chromosome_Multiplicity	|ChromosomeArchetype	|Chromosome	|multiplicity |
|Edge_PatchArchetype_Patch_Multiplicity	|PatchArchetype	|Patch	|multiplicity |
|Edge_Gene_Plasmid_Multiplicity	|Gene	|Plasmid	| multiplicity |
|Edge_Gene_Chromosome_Multiplicity	|Gene	|Chromosome	|multiplicity |
|Edge_Plasmid_Cell_Multiplicity	|Plasmid	|Cell	|multiplicity |
|Edge_Chromosome_Cell_Multiplicity |Chromosome	|Cell	|multiplicity |
|Edge_Cell_Patch_Multiplicity	| Cell	|Patch	|multiplicity |
|Edge_Patch_Patch_Diffusion	|Patch	|Patch	|diffusion |
|Edge_PlasmidArchetype_ChromosomeArchetype_PlasmidRange	PlasmidArchetype	|ChromosomeArchetype	| - | 

</details>


<u> Figure : Format of a graph configuration input (Example) </u>

![msevol_csv_input_files_examples](https://github.com/user-attachments/assets/d929e2b0-41bd-4f57-9163-b697cd3e4b64)


<br>

## Command to run the simulation

Once a configuration has been created (i.e. input .csv tables stored in a given folder), a simulation can be launched on this configuration using the following command:

```
bin/msevolcli.exe RUN 100 1 bin/myfolder_in bin/myfolder_out 1 2
```

where : 
* `bin/msevolcli.exe` is the relative path to the CLI executable
* `100` and `1` represent respectively the number of intermediate savings (n_writes) and the number of step between interdemiate savings (n_steps)
* `bin/myfolder_in` is the relative path of the folder containing the initial graph input
* `bin/myfolder_ou` is the relative path of the folder where to store the evolved graph states (output)
* `1` and `2` represent the two random seeds used during a run (s1 & s2 arguments)



## Results of a simulation

The *msevol* core C++ simulator does not perform any analysis of the output graph. Please refer to the [companion Rmsevol R package](https://github.com/rasigadelab/msevol/wiki/Using-msevol-with-R) if needed.

<br>


# Editing a new biological model






