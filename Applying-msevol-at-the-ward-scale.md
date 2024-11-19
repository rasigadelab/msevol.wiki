In its current C++ implementation, _msevol_ does not directly simulate hospital-specific events, as it focuses primarily on modeling intra-host competition and inter-host migration within a fixed host structure. However, it can be seamlessly integrated with R to customize and design tailored interventions that influence host dynamics. 

The objective of the following scripts is to demonstrate, using basic bacterial models (e.g. transmission of a sensitive bacteria), how to integrate _msevol_ with R to simulate bacterial transmission within a hospital ward.

# Principle

To integrate _msevol_ at the scale of a hospital, users can represent a ward as an R object, with events categorized into **ward-level** events and **bacterial events**. Ward-level events primarily alter the structure of the patient population (e.g. admissions, discharges, patient isolations). These can be thought of as a set of R instructions that modify the patch network at regular intervals (e.g. every 24 hours). Bacterial events, in contrast, focus on simulating the distribution and evolution of bacterial populations within a fixed patient structure. These events can be understood as a run of _msevol_ during the periods separating ward-level events.

Briefly, users can implement a hospital ward as an R class (refer for instance to [R6 class documentation](https://r6.r-lib.org/articles/Introduction.html)) with the following attributes and methods:

**Attributes:**

* A _msevol_ graph structure that represents the current state of the ward, including a fixed patient layout and their respective bacterial statuses.

* Additional fields to store simulation parameters, as well as relevant follow-up information for the ward (e.g. patient characteristics, results of screening tests).


**Methods:**

* An event method (e.g. "run_step") which executes the C++ _msevol_ simulation using the current graph structure as input, and updates the simulation time by incrementing it by one period.
* Additional event methods that modify the graph structure to establish a new configuration for the next fixed period. Examples of these events include:
    * _**Patient admission**_: adding new patches to the graph with the appropriate archetype (e.g. with or without selective pressure), patch-to-patch diffusion edges (e.g. connections to other patients and/or healthcare worker patches), and bacterial status (e.g. colonized or not with certain bacteria upon admission).  
    * _**Patient discharge**_: removing patient patches from the ward by deleting the corresponding nodes and all associated edges from the graph model.
    * _**Patient treatment initialization or cessation**_: switching the archetype of a patch from one without selective pressure to one with selective pressure, or vice versa.
    * _**Patient isolation**_: deleting (or at least decreasing the diffusion coefficient of) the patch-to-patch incoming or outgoing diffusion edges of the patch to be isolated.
    * _**Patient screening**_: storing in another data structure the bacterial content of the screened patch node. 



# Example : Cross-transmission of a sensitive bacteria in a hospital ward

> The example is available in the scripts [Ward_class.R](), [Ward_run.R]() and [Ward_analysis.R]() of the "Ward_example".


## Scenario

The example simulate the cross-transmission of a sensitive bacterial strain among patients in a ward of N<sub>bed</sub> with a given average occupancy. 

**[Admission & Discharge]** Each day, a random number of patients is admitted, following a discrete uniform distribution between 0 and max<sub>admission</sub>. New patients entering the ward are either colonized/infected with the sensitive strain (with a probability of P<sub>colonized at admission</sub>) or uncolonized (with a probability of 1 - P<sub>colonized at admission</sub>). The average length of stay is fixed at LOS days, meaning that each day, any patient already present in the ward prior to current admissions can be discharged with a probability of p<sub>discharge</sub> = 1/LOS, regardless of their colonized/infected status or treatment status.

**[Patient Treatment]** Patients admitted to the ward are assumed to be free of antibiotic treatment upon entry. Each day of their stay, they can start treatment with a probability of p<sub>treatment</sub>, independent of their colonization status. Patients undergoing treatment are assumed to exert a _msevol_ selective pressure (i.e. antimicrobial-induced killing of sensitive bacterial cells,applied during each 24-hour _msevol_ run). Treatment is discontinued after a fixed duration of D<sub>treatment</sub>.

**[Cross-transmission]** Each patient is connected to other patients through symmetric diffusion edges, meaning that bacteria colonizing one patient can migrate to all other patients in the ward with the same probability of p<sub>diffusion</sub>. This transmission occurs during each 24-hour _msevol_ run.

**[Patient Screening]** Extensive, unrealistic screening is performed daily, meaning that every patient currently in the ward is tested each day. A test is considered positive if the patient harbors more than screening<sub>threshold</sub> bacteria (i.e. if the _msevol_ multiplicity of the inclusion edge exceeds the threshold), and negative otherwise. This extensive and complete data collection is then sampled at the end of the full simulation to mimic more realistic clinical practices, such as weekly sampling with a given compliance rate and potential false negatives due to imperfect test sensitivity.

<br>



<details>
<summary> Table of parameters </summary>

|Category |Parameter    | Description                          | Units    | Values simulation A <br>*(no antibiotic)* |Values simulation B <br>*(antibiotics)*|
|-----|-------------|--------------------------------------|----------|-------------------------------------------|---------------------------------------|
|Time | T<sub>events</sub> | Period separating ward events | h        | 24                                        | 24                                    |
|Time | dt                 | Duration of a msevol step     | h        | T<sub>events</sub>/240 = 0.1              | T<sub>events</sub>/240 = 0.1          |
|msevol |basal_growth        | Maximal birth probability of a sensitive cell without competition          |per cell per dt | 0.1                                 | 0.1                                   |
|msevol |basal_survival      | Maximal survival probability without antibiotic-killing | per cell per dt  |0.99  | 0.99  |
|msevol | carrying_capacity  | Maximal bacterial population in a patch     | cells     | 1E6              |1E6          |
|msevol | antibiotic_pressure| Antibiotic-induced death probability of a fully sensitive cell in a patient under antibiotic treatment | per cell per dt | 0.1 |0.1 |
|msevol | diffusion_patch_to_patch  | Probability that a cell migrate from one patient to another connected patient | per cell per dt per diffusion edge | 2.5E-11 | 2.5E-11 |
|Ward (R) | max_admission     | Maximum number of admitted patients per T<sub>events</sub>  | patients  | 8 | 8 |
|Ward (R) |  prop_sensitive_at_admission | Proportion of patients colonized by the sensitive bacteria at admission  | - | 0.10   | 0.10 |
|Ward (R) |  proba_discharge             | Probability for a patient to be discharge  during T<sub>events</sub>     | per patient per day | 1/6 | 1/6 |
|Ward (R) |  screening_threshold         | Minimal number of bacteria colonizing a patient to induce a positive test| cells     |  100 |100 |
|Ward (R) |  proba_initiate_antibiotherapy | Probability that a patient without treatment start an antibiotics      | per patient per day | - |0.05 |
|Ward (R) |  duration_antibiotherapy       | Duration of an antibiotic treatment                                    | days      | - | 5 |
| Initial state | n_patients               | Initial total number of patients in the ward                           | patches   | 25  | 25 |
| Initial state | n_colonized              | Initial number of colonized patients in the ward                       | patches   | 0 | 0 |
| Actual screening     | period                   | Frequency of actual sampling in the ward                               | days      | 7 | 7 |
| Actual screening     | compliance                   | Compliance of actual sampling in the ward                               | -      | 0.90 | 0.90 |
| Actual screening     | sensitivity                  | Sensitivity of actual sampling in the ward                              | -      | 0.90 | 0.90 |

</details>





## Details on the R implementation

### Class Ward

Briefly, a `Ward` is designed in [Ward_class.R]() as an R6 class, whose only key attributes and methods are detailed below.

#### Fields

A Ward is defined by the following components: (1) a list containing the parameters of a run (`params`); (2) a list of data tables representing the current configuration of the msevol graph (`prm`); (3,4) data tables storing information about both current and past patients (`patient_info`) and the results of screening tests (`sample_info`); and (5)an integer tracking the current time step of the simulation (`current_time`). Additionally, the `Ward` class encapsulates a field called `info_archid`, which is a list of fixed, predefined indices for agents and archetypes. In the current scenario, this field remains constant throughout the entire simulation:
```
info_archid = list(
  patchArchetype_nopressure = 0, 
  patchArchetype_pressure = 1, 
  cellArchetype_sensitive = 0, 
  cell_sensitive = 0, 
  chromosomeArchetype_sensitive = 0, 
  chromosome_sensitive = 0
)
```
The `info_archid` field is specific to the simulated bacterial and patch models. It is primarily used by ward events (for example, treatments are only possible for patches with the archetype set to 'patchArchetype_nopressure', i.e. 0).  This field is also utilized by the `refill_prm_function`, whose key role will be explained later.


#### Key methods





### Running a single simulation

### Analyzing a single simulation



