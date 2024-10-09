This section describes the biological model implemented in the pilot version of the *msevol* simulator. As explained [here](https://github.com/rasigadelab/msevol/wiki/Basics-of-the-msevol-formalism), this model includes:
* a set of [admissible agents, their associated properties, and the admissible schema graph](#Agents-Properties-and-Admissible-Schema-Graph)
* a set of [stochastic events](#Biological-Events) controlling the dynamics of these agents.

<br> 
<u> Figure : Nested view of the biological model implemented in *msevol* </u> 

![msevol_biological_model](https://github.com/user-attachments/assets/63a2ced6-d759-4f54-a11e-e274f03a337f)


# Agents, Properties and Admissible Schema Graph

We consider five types of agents in the current model.  **Patches** are a set of inter-connected bacterial metapopulations, in which bacterial cells competed for shared resources and are subjected to a same antimicrobial selective pressure. **Bacterial cells** contain in such patches carry some replicons, being either **chromosomes** or  **plasmids**. Replicons contain **antibiotic resistant genes** (ARGs) which reduce the sensitivity of their bacterial host to bactericidal antimicrobials. 

Each unique agent has attributes, also called properties, whose values determine it dynamics (i.e. specifically influence the probability of events affecting the agent). These attributes may depend on both the intrinsic properties of the agent and the agent’s content. For instance, the intrinsic growth rate of a bacterial cell is modulated by the metabolic burden imposed by the ARGs and/or mobile genetic elements it carries. The intrinsic properties are defined by a set of 5 additional agents, called **archetypes**, that can only be contained by actual agents from the same types. 
Consequently, the nesting of model objects can be represented by the graph inclusion pattern (where the symbole $`\rightarrow `$ means "can contain"):  

> (patch) $`\rightarrow `$ (bacterial cell) $`\rightarrow `$ (chromosome|plasmid) $`\rightarrow `$ (ARG)   
> (patch) $`\rightarrow `$ (patch’s archetype) + 
> (bacterial cell) $`\rightarrow `$ (bacterial cell’s archetype) + 
> (plasmid) $`\rightarrow `$ (plasmid’s archetype) +  
> (chromosome) $`\rightarrow `$ (chromosome’s archetype) +  
> (ARG) $`\rightarrow `$ (ARG’s archetype)


<br>
<br>

The properties of archetypes, summarized in tables below, are fixed by the user at the beginning of a simulation. The properties of actual agents are automatically computed by the simulator based on the agent's contents, including archetypes, following a set of predefined propagation rules. The properties and propagation rules are summarized in the [figure](#properties_propagation_figure) below.
<br>


* **Attributes of gene's archetype**

| Attribute      | Definition     | Notation in Events' definitions  |
|----------------|----------------|----------------------------------|
| Fitness        | Metabolic burden imposed by the resistance, viewed as a growth rate reduction. This cost is expressed as a relative fitness (i.e. 1-cost) for easier propagation.    | $1-c_i$ in the "cell birth rule"  |
| Susceptibility | Resistance to antimicrobial pressure provided by the ARG carriage, viewed as a reduction of the antibiotic-induced death rate. The resistance is expressed in term of sensitivity (i.e. S  = 1-R). <br> To date, *Susceptibility* is a vector of size 2. | $s_{l, q}$ in the "cell death rule"|

<br>


 * **Attributes of plasmid's archetype**

| Attribute      | Definition     | Notation in Events' definitions  |
|----------------|----------------|----------------------------------|
| Fitness        | Metabolic burden imposed by the plasmid backbone, viewed as a growth rate reduction. This cost is expressed as a relative fitness (i.e. 1-cost) for easier propagation.    | $1-c_i$ in the "cell birth rule"  |
| Loss           | Random segregation loss probability | $P^{(loss)}_p$ in the "plasmid loss rule" |
| Transfer       | Probability that a contact between a donor and a recipient cell actually results in conjugation | $ρ_p$ in the "plasmid conjugation rule" | 
| Max_count      | Maximum number of plasmids from this archetype that a cell can accept | $maxcount$ in the "plasmid conjugation rule"|

<br>

 * **Attributes of chromosome's archetype**

| Attribute      | Definition     | Notation in Events' definitions  |
|----------------|----------------|----------------------------------|
| Fitness        | Basal growth probability of a cell carrying a chromosome of this archetype. It corresponds to the maximum birth probability without fitness cost nor competition    | $β^0_j$ in the "cell birth rule"  |
| Survival       | Basal survival probability of a cell without antibiotic stress. It corresponds to 1 minus the natural death probability. |$\left( 1-\delta_k \right)$ in the "cell death rule" |

<br>


 * **Attributes of patch's archetype**

| Attribute      | Definition     | Notation in Events' definitions  |
|----------------|----------------|----------------------------------|
| Carrying capacity       | Maximum bacterial population consuming resources in the patch  | $K_k$ in the "cell birth rule" & in the "plasmid conjugation rule" |
| Pressure | Selective, antibiotic pressures, viewed as an additional probability for a sensitivity cell to die. To date, *Pressure* is a vector of size 2 (i.e. same size as the ARG's susceptibility) | $a_{i, k}$ in the "cell death rule"|

<br>

> Note in above tables : (1) that a bacterial cell’s archetype does not have any attributes, meaning that a cell is a membrane whose behavior is entirely determined by its contents; and (2) the identical name of properties which will be combined together to form the current properties of the actual agents.

<br>

<a name="properties_propagation_figure"></a>
<u> Figure : Properties of agents and their associated propagation rules along the inclusion edges </u> 

![msevol_properties_propagation_rules](https://github.com/user-attachments/assets/4040f962-5e7b-4a66-a469-31e5c5834894)

> _The rounded symbols (x) and (+) denote respectively a multiplicative and an additive propagation rule. Multiplicative propagation means that any change δ of the edge multiplicity will be propagated by applying using "Property(Agent) ←  Property(Agent)* Property(Containee)^δ". (respectively Property(Agent)← Property(Agent)+ δ*Property(containee) for additive propagation). Note that the propagation of properties from the archetype to the agent is set to constant (represented by the rounded ‘=’ symbol). This propagation occurs only once when the agent is created (initially without any content) and serves to initialize its properties before any subsequent modulation through content assignment._
<br>
<br>
<br>

# Biological Events

A set of five events has been implemented and is applied sequentially to evolve the model graph at each time step of the simulation: 
1. [Bacterial logistic growth](#Event-1---Cell-birth)
2. [Natural and antibiotic-induced bacterial death](#-Event-2---Cell-death)
3. [Within-patch plasmid conjugation](#Event-3---Plasmid-conjugation)
4. [Plasmid segregation](#Event-4---Plasmid-loss)
5. [Patch-to-patch bacterial migration](#Event-5---Bacterial-migration)

This limited number of carefully selected events and parameters are sufficient to capture a wide array of relevant ecological phenomena, including competition between cells in a patch or between plasmids or ARGs in a bacterial cell; selection by antibiotics in response to treatment habits; and bacterial transmission between patients, influenced by contact precaution measures.  



## Bacterial dynamics (i.e. growth and death)

### Event 1 - Cell birth

A within-patch birth event (i.e. cell division) of a cell $j$ in a patch $k$ occurs with probability $P^{(birth)}_{j,k} = β_j^{eff} (1-N_k/K_k)$, where: 
* $β_j^{eff}$ is the effective birth probability of the cell $j$, 
* $K_k$ is the carrying capacity of the patch $k$, and 
* $N_k$ is the total number of cells in this patch (= occupancy). 

This mimics a logistic growth, where cells compete for the niche resources. The effective birth probability $β_j^{eff}$  depends on their chromosomal nominal birth probability $β^0_j$, weighted by the relative fitness $c_i$ of all the ARGs and plasmids contained by the cell.

The "Birth" event is applied once per multiplicity edge connecting patches and cells (noted $E<Cell_j, Patch_k, m_{j,k} >$) and consists only in a change of the multiplicity following a binomial draw : $m_{(j,k)}  \leftarrow  m_{(j,k)}+ \mathcal{B} \left( m_{(j,k)}, P^{(birth)}_{(j,k)} \right)$.

<br>

<u> Figure : Logistic growth with fitness modulated by contents </u> 
> _We simulated the competitive growth of four cells with the same basal growth probability (encoded by the same chromosomal archetype) but differing in ARG and plasmid contents. The first cell [green, solid line] was free of plasmids and ARGs (no growth penalization). The second cell [brown, dashed line] contained a chromosomal ARG (penalization only for ARG, 0.8). The third cell [blue, dotted line] carried a plasmid (penalization only for the plasmid backbone, 0.95). The fourth cell [pink, dot-dashed line] contained both a plasmid and an ARG (combined penalization for ARG and plasmid, 0.8 × 0.95). All other parameters (e.g., death, pressure, plasmid loss, or transfer) were set to neutral values to isolate the effects of growth. [A] Initial configuration [B] Results of one single run of t = 150 time steps. Corresponding R code can be found [here](https://github.com/rasigadelab/msevol/blob/master/examples/documentation/events_illustration/Base_events_scripts.R)_


![msevol_basic_event_Growth](https://github.com/user-attachments/assets/36fc286a-889b-4b5b-af30-be2bf8aad31e)

<br>

### Event 2 - Cell death

A within-patch death event of a cell $j$ in a patch $k$ occurs with probability $`P^{(death)}_{j,k} = 1-\left( 1-\delta_k \right) \prod_{i=1}^{l} { (1-s_{i,k}a_{i,k}) }`$, where : 

* $\delta_k$ is the cell’s nominal death probability, 
* $a_{i,k} ∈ [0,1]$ is the selective pressure imposed by the  i<sup>th</sup> antibiotic in patch $k$, and 
* $s_{i,k}$ is the j<sup>th</sup> cell’s susceptibility level to this antibiotic. 

Stresses $a_{i,k}$ depend on the niche in which the competition takes place. The cell’s susceptibility to the i<sup>th</sup> antibiotic depends on the set of ARGs held by the cell.  It is obtained as the product of $s_{l,k}= \prod_{q}s_{l, q}^{m_{q,j}}$ where $m_{q,j}$ represents the number of occurrence of the q<sup>th</sup> unique ARG in the cell $j$.  This formulation allows to represent ARGs providing no resistance ($s = 1$) or partial resistance ($0 < s <1$) whose accumulation can increase resistance. Although taking $s$ strictly equal to 0 is not permitted due to calculation constraints, (quasi-)complete resistance can be obtained by taking $s$ as small as computationally possible, so that additional ARGs against the same antibiotic provide no added benefit to the cell. 

Just like the birth event, the death event is applied once per multiplicity edge connecting patches and cells and consists only in an update of its multiplicity following a binomial draw with probability $`P^{(death)}_{j,k}`$ : $`m_{(j,k)}  \leftarrow  m_{(j,k)}- \mathcal{B} \left( m_{(j,k)}, P^{(death)}_{j,k} \right)`$. 

<br>

<u> Figure : Natural and antibiotic-induced death of bacterial cells </u> 
> _We simulated the death of four cells, all with the same natural survival probability (encoded by identical chromosomal archetypes) but differing in ARG content, leading to varying susceptibility to antibiotic-induced death. The first cell [green, solid line] was ARG-free (no resistance); the second cell [brown, dashed line] carried an ARG conferring resistance to antibiotic A; the third cell [blue, dotted line] carried an ARG conferring resistance to antibiotic B; and the fourth cell [pink, dot-dashed line] possessed both ARGs. The four cells evolved in two independent environments: one without selection (natural death only) and one with antibiotics A and B. All other parameters (e.g., growth rate) were set to neutral to isolate the effects of death. [A] Initial configuration. [B] Results of a single run over 500 time steps. Corresponding R code can be found [here](https://github.com/rasigadelab/msevol/blob/master/examples/documentation/events_illustration/Base_events_scripts.R)_


![msevol_basic_event_Death](https://github.com/user-attachments/assets/4c487297-71dc-4426-b6c9-307785848af9)

<br>


##  Plasmid dynamics

### Event 3 - Plasmid conjugation

A within-patch plasmid transfer event of a plasmid $p$ (= conjugative transfer of a plasmid from a donor to a recipient 
cell) occurs in the patch $k$ following a mass-action law that stands for the probability of contact between cells as a function of the density of plasmid donors and recipients in the niche [@stewart1977; @lopatkin2017]. The effective probability that a compatible recipient accepts a plasmid is 
$`P^{transfer}_{p,k} = \frac{n_{d,k}}{K_k} \left( 1- (1 - ρ_p) \right) ^{n_p}`$, where :  

* $ρ_p$  is the plasmid’s nominal transfer probability, 
* $n_{d,k}$ is the number of donors cells (i.e. cells containing at least one plasmid $p$) in the patch $k$, 
* $K_k$ is the niche’s carrying capacity (treated as a volume), and 
* $n_p$ is the average plasmid copy number among donors. 

**Plasmid host ranges** are modeled using a restrictive range of recipient cells, materialized by a “Plasmid range edge” between a plasmid type and a chromosome: for a given plasmid, a recipient cell is a cell which carries one compatible chromosome, and which does not carry more than $maxcount$ plasmids of the same archetype. 
  
The transfer event is applied once per putative recipient cell $j$ located in patch $k$ inwhich the plasmid was circulating. It consists in : 
1. a binomial draw of cells actually receiving the plasmid $`n_j ~ \mathcal{B} \left( m_{(j,k)}, P^{transfer}_{p,k} \right)`$;
2. if it does not exist yet, the creation of the variant cell $j’$ having the same content of the cell $j$ with an additional plasmid $p$; and 
3. an update of multiplicities $`m_{(j,k)}  \leftarrow   m_{(j,k)} - n_j`$ and $`m_{(j',k)}   \leftarrow   m_{(j',k)}+ n_j`$.

<br>

<u> Figure : Within-patch plasmid conjugative transfer </u> 
> _We simulated the transfer of a single plasmid circulating in a patch occupied by four cell strains: one strain initially carrying the plasmid [green, solid line], the same strain without the plasmid [green, dashed line], a strain from another species initially plasmid-free but capable of accepting the plasmid [brown, solid line], and a strain that cannot accept it [blue, solid line]. All parameters, except for the plasmid transfer probability, were set to neutral to isolate the effects of conjugation. [A] Initial configuration. [B] Dynamics of the cell populations based on their chromosome and plasmid content, resulting from a single run over 1,500 time steps. Note that plasmid-free strains capable of receiving the plasmid were progressively replaced by their plasmid-bearing counterparts, while the 'blue' strain never acquired the plasmid. [C] Verification that the effective number of plasmid transfers per time step (grey line) matches the expected number, based on the dynamics of donor and recipient cells within the patch. Corresponding R code can be found [here](https://github.com/rasigadelab/msevol/blob/master/examples/documentation/events_illustration/Base_events_scripts.R)_


![msevol_basic_event_Conjugation](https://github.com/user-attachments/assets/07a482fd-03b2-446c-a7ef-2f84abcee249)

<br>


### Event 4 - Plasmid loss

A within-cell plasmid loss event (= plasmid random segregation) occurs with the probability $`P^{loss}_p`$, which is assumed to depend solely on the plasmid $p$.  To date, a cell can lose at most one plasmid per event, and the loss event is applied once per plasmid $p$ per unique cell $j$ containing 
the plasmid $p$, and per patch $k$ containing the cell $j$. It consists in : 
1. a binomial draw of the number cell actually loosing the plasmid $`n_j ~ \mathcal{B} \left(m_{(j,k)}, P^{loss}_{p} \right)`$; 
2. if it does not exist yet, the creation of the variant cell $j’$ having the same content of the cell $j$ less one plasmid $p$ and located in patch $k$ with multiplicity $m_{(j’,k)} = 0$; and 
3. an update of multiplicities $`m_{(j,k)}  \leftarrow   m_{(j,k)}-n_j `$ and $`m_{(j',k)}   \leftarrow   m_{(j',k)}+ n_j`$.

<br>

<u> Figure : Plasmid loss </u> 
> _We simulated the loss of a single plasmid initially carried by a strain in 5 copies [red line]. All parameters, except for the plasmid loss probability, were set to neutral to isolate the effects of segregation. [A] Initial configuration. [B] Dynamics of the cell populations based on their plasmid count. Cells progressively diversified into populations carrying 4 to 0 plasmids. Note that diversification occurred at a rate independent of the number of plasmids in each cell, as only one plasmid could be lost per cell per event. Corresponding R code can be found [here](https://github.com/rasigadelab/msevol/blob/master/examples/documentation/events_illustration/Base_events_scripts.R)_


![msevol_basic_event_PlasmidLoss](https://github.com/user-attachments/assets/c47336de-4435-4329-b3b2-5cee11bf2fea)

<br>


## Patch-to-patch dynamics

### Event 5 - Bacterial migration

Between-patches bacterial migration is possible for every pair of patches $<k, k’>$ related by a diffusion edge. Diffusion 
occurs with the probability $`P^{diff}_{k \rightarrow k'}`$  attached to the diffusion edge. $`P^{diff}_{k \rightarrow k'}`$ corresponds to the probability that one individual cell located in niche $k$ migrates to the other linked niche$k’$. It is independent of the cell which actually migrates and depends only of the two niches. 

The migration event is applied once per multiplicity edge $`E<Cell_j, Patch_k, m_{j,k}>`$ and per patch-to-patch diffusion edge $`E< Patch_k , Patch_{k’} , P^{diff}_{k \rightarrow k'}>`$. It consists in : 
1. a binomial drawing of the number of moving cells $`n_j  ~ \mathcal{B} \left(m_{j,k}, P^{diff}_{k \rightarrow k'} \right)`$, 
2. a creation of a new multiplicity edge $E<Cell_j, Patch_{k’}, m_{j,k’} =0 >$ if it does not already exist,  and 
3. an update of both multiplicities $`m_{(j,k)} \leftarrow m_{(j,k)}-n_j`$ and $`m_{(j',k)}  \leftarrow   m_{(j',k)}+ n_j`$.

To date, the diffusion network structure (i.e. edges and their associated probabilities) is fixed by the user at the beginning of the simulation.

<br>

<u> Figure : Patch-to-patch bacterial cell diffusion </u> 
> _We simulated the diffusion of a strain initially occupying a single patch. All parameters, except for the diffusion rate, were set to neutral to isolate the effects of bacterial migration. [A] Initial configuration. [B] Dynamics of the cell population based on their patch location. Note the equilibrium between patches with symmetrical diffusion, while the final patch, only submitted to incoming diffusion, trapped all the cells within it.
 Corresponding R code can be found [here](https://github.com/rasigadelab/msevol/blob/master/examples/documentation/events_illustration/Base_events_scripts.R)_


![msevol_basic_event_Cell_Migration](https://github.com/user-attachments/assets/7598a646-dfe3-448b-a0aa-813cde152cad)

<br>
