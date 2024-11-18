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

> Mettre ici le lien vers les scripts une fois ajoutés sur github.

## Scenario

We simulate the cross-transmission of a sensitive bacterial strain among patients in a ward of N<sub>bed</sub> with a given average occupancy. 

**[Admission & Discharge]** Each day, a random number of patients is admitted, following a discrete uniform distribution between 0 and max<sub>admission</sub>. New patients entering the ward are either colonized/infected with the sensitive strain (with a probability of P<sub>colonized at admission</sub>) or uncolonized (with a probability of 1 - P<sub>colonized at admission</sub>). The average length of stay is fixed at LOS days, meaning that each day, any patient already present in the ward prior to current admissions can be discharged with a probability of p<sub>discharge</sub> = 1/LOS, regardless of their colonized/infected status or treatment status.

**[Patient Treatment]** Patients admitted to the ward are assumed to be free of antibiotic treatment upon entry. Each day of their stay, they can start treatment with a probability of p<sub>treatment</sub>, independent of their colonization status. Patients undergoing treatment are assumed to exert a _msevol_ selective pressure (i.e. antimicrobial-induced killing of sensitive bacterial cells,applied during each 24-hour _msevol_ run). Treatment is discontinued after a fixed duration of D<sub>treatment</sub>.

**[Cross-transmission]** Each patient is connected to other patients through symmetric diffusion edges, meaning that bacteria colonizing one patient can migrate to all other patients in the ward with the same probability of p<sub>diffusion</sub>. This transmission occurs during each 24-hour _msevol_ run.

**[Patient Screening]** Extensive, unrealistic screening is performed daily, meaning that every patient currently in the ward is tested each day. A test is considered positive if the patient harbors more than screening<sub>threshold</sub> bacteria (i.e. if the _msevol_ multiplicity of the inclusion edge exceeds the threshold), and negative otherwise. This extensive and complete data collection is then sampled at the end of the full simulation to mimic more realistic clinical practices, such as weekly sampling with a given compliance rate and potential false negatives due to imperfect test sensitivity.


## R implementation

### 1. Implementing the Ward class

The script [Ward_class.R]() implements the previously described scenario.

Briefly, a `Ward` is designed as an R6 class containing the following attributes:

* `params`: a list containing the parameters of a run.
* `prm`: a list of data tables containing the current configuration of the msevol graph (single).
* `patient_info`: a data table storing information about both current and past patients.
* `sample_info`: a data table storing the results of screening tests.
* `current_time`: an integer representing the current time step of the simulation.
* `info_archid`: a list of fixed, predefined indices for agents and archetypes (see LINK for further details).

The `Ward` class encapsulates the following methods:

 




### 2. Running a single simulation

### 3. Analyzing a single simulation



