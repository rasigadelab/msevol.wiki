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

Methods mandatory include a contructor (`initialize`) that creates a new ward with a list of user-defined input parameters. In the current scenario, this constructor calls the methods `initialize_patient` (to generate the initial  `patient_info` data table), and  `initialize_prm` (to generate the initial model graph including both the bacterial model and the patch network).
  
<details>
<summary> Code of 'initialize_patient' </summary>

``` 
initialize_patient = function(){    
      stopifnot(self$params$n_patients >= self$params$n_colonized)

      patient_info <- format_patient_info()    
      
      if(self$params$n_patients>0){      
        patient_info <- rbind(patient_info,
                              data.table(
                                idx = 0:(self$params$n_patients - 1),
                                admission_day = 0,
                                status_at_admission = "Free",
                                under_treatment = FALSE
                              ),
                              fill = TRUE)
        
        ## If needed, adding colonized patients 
        if(self$params$n_colonized > 0){
          idx_to_change <- sample(patient_info$idx,
                                  self$params$n_colonized, 
                                  replace = FALSE)
          patient_info[idx %in% idx_to_change, status_at_admission:=  "Sensitive"]
        }  
      }
      
      self$patient_info <- patient_info
    },
    

``` 
</details>

<details>
<summary> Code of 'initialize_prm' </summary>

``` 
initialize_prm = function(){
      
      ## Fixed archetype IDs (mandatory for refill)
      self$info_archid <- list(
        patchArchetype_nopressure = 0,
        patchArchetype_pressure = 1,
        cellArchetype_sensitive = 0,
        cell_sensitive = 0,
        chromosomeArchetype_sensitive = 0,
        chromosome_sensitive = 0)
      
      
      ## Create the "bacterial" graph model
      prm <- emptymodel() %>%
        chromosomeArchetype(self$info_archid$chromosomeArchetype_sensitive,
                            fitness = self$params$basal_growth,
                            survival = self$params$basal_survival) %>%
        chromosome(self$info_archid$chromosome_sensitive, 
                   self$info_archid$chromosomeArchetype_sensitive) %>%  
        cellArchetype(self$info_archid$cellArchetype_sensitive) %>% 
        cell(self$info_archid$cell_sensitive,
             self$info_archid$cellArchetype_sensitive) %>% 
        assign("Chromosome", self$info_archid$chromosome_sensitive, 
               "Cell", self$info_archid$cell_sensitive)
      
      
      ## Add the initial patch archetypes
      prm <- prm%>%
        patchArchetype(self$info_archid$patchArchetype_nopressure, 
                       capacity = self$params$carrying_capacity,
                       pressure = c(0, 0)) %>%
        patchArchetype(self$info_archid$patchArchetype_pressure, 
                       capacity = self$params$carrying_capacity,
                       pressure = c(self$params$antibiotic_pressure, 0))
      
      
      ## Add patients from "patients_info"
      current_patients <- self$patient_info[is.na(discharge_day), ]
      if(nrow(current_patients)){
        for(patients_i in 1:nrow(current_patients)){
          
          ## create patient
          prm <- prm %>%  
            patch(current_patients[patients_i,]$idx, 
                  ifelse(current_patients[patients_i,]$under_treatment,
                         self$info_archid$patchArchetype_pressure,
                         self$info_archid$patchArchetype_nopressure))
          
          ## connect patient to bacteria
          if(current_patients[patients_i,]$status_at_admission == "Sensitive"){
            prm <- prm %>%  
              assign("Cell",self$info_archid$cell_sensitive,
                     "Patch", current_patients[patients_i,]$idx,
                     mult = self$params$carrying_capacity) ## TO DO : moduler par growth & surv.
          }
          
          ## connect patient to existing patients
          if(patients_i >1){
            for(i in 1:(patients_i-1)){
              prm <- prm %>%  
                diffusion(current_patients[patients_i,]$idx,
                          current_patients[i,]$idx,
                          diffusion = self$params$diffusion_patch_to_patch,
                          symmetric = TRUE)
            }
          }
        }
      }
    
      ## update "Ward"
      self$prm <- prm
    },
``` 
</details>

<details>
<summary> Code of 'initialize' </summary>
``` 
initialize = function(params) {
      self$params <- params
      self$current_time <- 0
      self$initialize_patient()
      self$initialize_prm()
      self$sample_info <- format_sample_info()
      self$screen_patients()
    },
```
</details>


Methods also include `run_step`, a function that actually launches the _msevol_ run,  extracts the final graph state to update the `prm` field of the ward and updates the current time.  


<details>
<summary>Method run_step</summary>

```
 run_step = function(){
    
        # Run msevol with clean up
        mse_res <- Rmsevol::mse_run(prm = self$prm,
                                    path = self$params$run_path,
                                    n_steps = self$params$run_n_steps,
                                    n_writes = self$params$run_n_writes,
                                    s1 = sample(1E9, 1),
                                    s2 = sample(1E9, 1))

        Rmsevol::mse1.cleanup_csv(self$params$run_path)


        ## Update prm
        self$prm <- Rmsevol::mse1.extract_prm_from_mseres(mse_res,
                                                          self$params$run_n_steps*
                                                            self$params$run_n_writes)
        ## refill prm
        self$prm <- refill_prm_function(self$prm, self$params, self$info_archid)
        
        ## Update time
        self$current_time <- self$current_time + 1
    },
```

> Please note the 'refill' step. The graph generated by the _msevol_ run may lack certain bacterial species or patch archetypes. For example, a soon as the last sensitive bacteria die (e.g. under the action of antibiotics),  the agent and all their content and associated archetypes are suppressed from the graph to maintain compactness. If these bacteria (and content) are not re-declared in the model, any ward event written in R, which only manipulates the ‘prm’ data table without validating the graph’s integrity, could result in errors. For instance, a patient colonized at admission might be assigned a cell index corresponding to an undefined agent.  The `refill_prm_function` is specific to the bacterial model; it uses indexes stored in `info_archid` and model parameters to declare agents that are subsequently manipulated by the ward events.

```
refill_prm_function <- function(prm, params, info_archid){
  
  
  ## Add missing patch archetypes if needed
  
  if(!(info_archid$patchArchetype_nopressure %in% prm$Vertex_PatchArchetype$id)){
    prm <- prm %>%
       patchArchetype(info_archid$patchArchetype_nopressure,
                      capacity = params$carrying_capacity,
                      pressure = c(0,0))
  }
  
  if(!(info_archid$patchArchetype_pressure %in% prm$Vertex_PatchArchetype$id)){
    prm <- prm %>%
      patchArchetype(info_archid$patchArchetype_pressure,
                     capacity = params$carrying_capacity,
                     pressure = c(params$antibiotic_pressure,0))
  }

  
  ## Check chromosome archetype
  if(!(info_archid$chromosomeArchetype_sensitive %in% prm$Vertex_ChromosomeArchetype$id)){
    prm <- prm %>%
      chromosomeArchetype(id = info_archid$chromosomeArchetype_sensitive,
                          fitness = params$basal_growth, 
                          survival = params$basal_survival)
  }
  
  ## Check chromosome
  if(!(info_archid$chromosome_sensitive %in% prm$Vertex_Chromosome$id)){
    prm <- prm %>%
      chromosome(id = info_archid$chromosome_sensitive,
                 type = info_archid$chromosomeArchetype_sensitive)
    
  }
  
  ## Check cell archetype
  if(!(info_archid$cellArchetype_sensitive %in% prm$Vertex_CellArchetype$id)){
    prm <- prm %>%
      cellArchetype(id = info_archid$cellArchetype_sensitive)
  }
  
  ## Check cell
  if(!(info_archid$cell_sensitive %in% prm$Vertex_Cell$id)){
    prm <- prm %>%
      cell(id = info_archid$cell_sensitive,
                 type = info_archid$cellArchetype_sensitive)%>%
      assign("Chromosome", info_archid$chromosome_sensitive,
             "Cell", info_archid$cell_sensitive)
    
  }
  
  ##
  return(prm)
  
}

```



*  `admit_patients` : Ward event for patient admission  
*  `discharge_patient` : Ward event for patient discharge  
*  ` start_treatment` : Ward event for antibiotic treatment initiation  
*  `stop_treatment` : Ward event for antibiotic treatment stop  
*  `screen_patients` : Ward event for daily patient extensive screening  






### Running a single simulation

### Analyzing a single simulation



