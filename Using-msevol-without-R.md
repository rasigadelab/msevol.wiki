# Running a simulation with the pilot *msevol* AMR ecosystem   

## Input format

The C++ simulator reads a set of .csv files containing the initial configuration of the ecosystem (i.e. the user-defined sets of unique agents and their hierarchical relationships), organized as a relational database. These files include details about the graph's vertices (such as IDs and optional attributes) and additional files describing the relationships between vertices, i.e. the edges (including source, target, and optional edge attributes like multiplicity). Due to the requirements of our C++ implementation based on metaprogramming, it is necessary to have one table for each type of admissible vertex and one table for each admissible type of edge, resulting in a total of 22 different tables whose names and format are detailed in below.

<br>

<u> Table: Format of ‘Archetype’ data tables </u>
> Tables of archetypes (i.e. labels) stores the intrinsic properties of all the unique containers.
 
|Name	|# Column	|Column’s name and types|
|-------|---------------|-----------------------|
|Vertex_GeneArchetype	|4	|id [positive integer] <br> susceptibility.0 [0<numeric ≤ 1] <br> susceptibility.1 [0<numeric ≤ 1] <br> fitness [0 ≤numeric ≤ 1] | 
|Vertex_ChromosomeArchetype	|3	|id [positive integer] <br> fitness [0 ≤numeric ≤ 1]  <br> survival [0 ≤numeric ≤ 1] |     
|Vertex_PlasmidArchetype	|5	|id [positive integer]  <br> loss [0 ≤numeric ≤ 1]  <br> transfer [0 ≤numeric ≤ 1]  <br> max_count [positive integer]  <br> fitness [0 ≤numeric ≤ 1]|
|Vertex_CellArchetype	|1	|id [positive integer]
|Vertex_PatchArchetype	|4	|id [positive integer]  <br> capacity [0<numeric]  <br> pressure.0 [0 ≤numeric ≤ 1]  <br> pressure.1 [0 ≤numeric ≤ 1]|   


<br>



## Command to run the simulation

## Results of a simulation
