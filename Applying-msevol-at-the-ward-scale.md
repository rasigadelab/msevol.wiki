In its current C++ implementation, _msevol_ does not directly simulate hospital-specific events, as it focuses primarily on modeling intra-host competition and inter-host migration within a fixed host structure. However, it can be seamlessly integrated with R to customize and design tailored interventions that influence host dynamics. 

The objective of the following scripts is to demonstrate, using basic bacterial models (e.g. transmission of a sensitive bacteria), how to integrate _msevol_ with R to simulate bacterial transmission within a hospital ward.

# Principle

To integrate _msevol_ at the scale of a hospital, users can represent a ward as an R object, with events categorized into **ward-level** events and **bacterial events**. Ward-level events primarily alter the structure of the patient population (e.g. admissions, discharges, patient isolations). These can be thought of as a set of R instructions that modify the patch network at regular intervals (e.g. every 24 hours). Bacterial events, in contrast, focus on simulating the distribution and evolution of bacterial populations within a fixed patient structure. These events can be understood as a run of _msevol_ during the periods separating ward-level events.

<br>

![msevol_ward_principle](https://github.com/user-attachments/assets/e6c66b1c-fcaf-4c56-b609-dfa7baee798a)

<br>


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

> The example is available in the scripts [Ward_class.R](https://github.com/rasigadelab/msevol/blob/master/examples/exemple_ward/Ward_class.R), [Ward_run.R](https://github.com/rasigadelab/msevol/blob/master/examples/exemple_ward/Ward_run.R) and [Ward_analysis.R](https://github.com/rasigadelab/msevol/blob/master/examples/exemple_ward/Ward_analysis.R) of the "Ward_example".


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

Briefly, a `Ward` is designed in [Ward_class.R](https://github.com/rasigadelab/msevol/blob/master/examples/exemple_ward/Ward_class.R) as an R6 class, whose only key attributes and methods are detailed below.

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

The methods also include `run_step`, a function that launches the _msevol_ run, extracts the final graph state to update the `prm` field of the ward, and advances the current time. Of particular importance is the "refill" step (see codes below).  The graph generated by the _msevol_ run may lack certain bacterial species or patch archetypes. For example, as soon as the last sensitive bacteria die (e.g. due to antibiotic action), the corresponding agent and all its associated content and archetypes are removed from the graph to maintain compactness. If these bacteria (and their content) are not re-declared in the model, any ward event written in R — which only manipulates the `prm` data tables without validating the graph’s integrity (e.g. a patient colonized at admission might be assigned a cell index corresponding to an undefined agent) — could result in errors during the next _msevol_ run. The "refill_prm_function" is specific to the bacterial model; it uses indexes stored in `info_archid` and the model parameters to re-declare agents, ensuring they can be appropriately manipulated by ward events.


<details>
<summary> Method "run_step" </summary>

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
</details>

<details>
<summary> Additional function "refill_prm_function" </summary>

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
</details>


Other methods implementing Ward events include `admit_patients` (ward event for patient admission),  `discharge_patient` (Ward event for patient discharge),  `start_treatment` (Ward event for antibiotic treatment initiation), `stop_treatment` (Ward event for antibiotic treatment stop) and  `screen_patients` (Ward event for daily patient extensive screening). These methods primarily operate on the 'prm' model to modify the patch structure by adding or removing patches (e.g. admission and discharge), changing patch archetypes (e.g. treatment), or reading the bacterial content of the patches (screening). 


<details>
<summary> Code of "admit_patients" </summary>

```
admit_patients = function(){
      
      ## Draw admission
      n_admission <- sample(0:self$params$max_admission, 1)

      if(n_admission){        
        ## Draw their colonized status
        n_S <- rbinom(1, n_admission, self$params$prop_sensitive_at_admission)
        n_S_i <- c()
        if(n_S){n_S_i <- sample(1:n_admission, n_S)
      }
        
      ## actual admission (= adding patch in the graph)
      for(admitted_patient_i in 1:n_admission){    
          current_idx <- self$prm$Vertex_Patch$id
          last_idx <- ifelse(nrow(self$patient_info), 
                             max(self$patient_info$idx),0)
          
          ## adding patient
          self$prm <- self$prm %>%
            patch(last_idx+1, self$info_archid$patchArchetype_nopressure) 
          
          ## adding its bacterial content   
          if(admitted_patient_i %in% n_S_i){
            self$prm <- self$prm %>%
              assign("Cell", self$info_archid$cell_sensitive, 
                     "Patch",last_idx+1, 
                     mult = self$prm$Vertex_PatchArchetype[
                       id ==self$info_archid$patchArchetype_nopressure, ]$capacity) 
          }
         
          
          ## connect patients to other patients
          for(other_patient_idx in current_idx){
            self$prm <- self$prm %>%
              diffusion(last_idx+1, other_patient_idx, 
                        diffusion = self$params$diffusion_patch_to_patch, 
                        symmetric = TRUE)
          }
          
          
          ## update patient_info
          self$patient_info <- rbind(self$patient_info,
                                     data.table(idx = last_idx+1,
                                                admission_day = self$current_time, 
                                                status_at_admission = ifelse(admitted_patient_i %in% n_S_i, 
                                                                             "Sensitive", "Free"),
                                                under_treatment = FALSE),
                                     fill = TRUE
          )
          
        } ## end of admission loop
    
      } ## end if n_admission>0
    },

```
</details>

<details>
<summary> Code of "discharge_patients" </summary>

```
# discharge_patient
discharge_patient = function(){ 
 
      # Draw the patients to discharge
      patients_to_discharge_idx <- self$patient_info[is.na(discharge_day), ]$idx
      n_possible <- length(patients_to_discharge_idx)
      n_actual <- rbinom(1,n_possible, self$params$proba_discharge )
      
      # Actually discharge the drawn patient
      if(n_actual){
        patients_to_discharge_idx <- sample(patients_to_discharge_idx, n_actual)
        self$patient_info[idx %in% patients_to_discharge_idx, discharge_day := self$current_time]
           
        ## If needed, store the "bacterial" status at discharge (= update patient_info)
        for(dis_i in patients_to_discharge_idx){
          self$patient_info[idx == dis_i, 
                            level_S_at_discharge:= ifelse(
                              dis_i %in% self$prm$Edge_Cell_Patch_Multiplicity$target,
                              self$prm$Edge_Cell_Patch_Multiplicity[
                                target == dis_i & source == self$info_archid$cell_sensitive,]$multiplicity,
                              0)
                            ]
         }
        
        ## actually delete agents from the graph
        self$prm <- delete_agents(self$prm, idxs = patients_to_discharge_idx, type = "Patch")
      }
},
```
</details>
    
<details>
<summary> Code of "start_treatment" and "stop_treatment" </summary>

```
# start_treatment
start_treatment = function(){
      
      patients_to_start_idx <- self$patient_info[is.na(discharge_day) & !(under_treatment), ]$idx
      n_possible <- length(patients_to_start_idx)
      n_actual <- rbinom(1,  n_possible, self$params$proba_initiate_antibiotherapy)
      patients_to_start_idx <- patients_to_start_idx[sample(1:n_possible,n_actual)]
      
      ## update prm, i.e. change of patch's archetypes
      if(length(patients_to_start_idx)){
        self$prm$Edge_PatchArchetype_Patch_Multiplicity[
          target %in% patients_to_start_idx, 
          source:= self$info_archid$patchArchetype_pressure]
      }
      
      ## update patient_info (status is transiently store in patient table)
      self$patient_info[idx %in% patients_to_start_idx, under_treatment:=TRUE]
      self$patient_info[idx %in% patients_to_start_idx, 
                        end_current_treatment:= as.integer(self$current_time+ self$params$duration_antibiotherapy)]
      #self$patient_info[idx %in% patients_to_start_idx,
      #                  treatment_days :=c(treatment_days, self$current_time)]
 },

```


```    
# stop_treatment
stop_treatment = function(){

      patients_to_stop_idx <- 
        self$patient_info[is.na(discharge_day) & end_current_treatment <= self$current_time, ]$idx
      
      if(length(patients_to_stop_idx)){
        self$prm$Edge_PatchArchetype_Patch_Multiplicity[target %in% patients_to_stop_idx,
                                                        source:= self$info_archid$patchArchetype_nopressure ]
        self$patient_info[idx %in% patients_to_stop_idx, under_treatment:= FALSE]
        self$patient_info[idx %in% patients_to_stop_idx, end_current_treatment:= NA]
        
      }
    },
  
```
</details>
    
<details>
<summary> Code of "screen_patient" </summary>

``` 
# screen_patient
screen_patients = function(){
      
      current_sample_info <- format_sample_info()
      
      if(nrow(self$patient_info[is.na(discharge_day)])){
        
        current_sample_info <- data.table(
          time = self$current_time,
          patient = self$patient_info[is.na(discharge_day)]$idx,
          true_status = "Free")
        
        ## Note that here, we do not have to filter on the
        ##  bacteria ids since only one single strain is
        ## included in the model, with no evolution 
        current_sample_info[
          patient%in% self$prm$Edge_Cell_Patch_Multiplicity[
            multiplicity> self$params$screening_threshold, ]$target,
          true_status := "Sensitive"]
        
      }
      
      self$sample_info <- rbind(self$sample_info,
                                current_sample_info)
      
}
```
</details>


### Running a single simulation

The script [Ward_run.R](https://github.com/rasigadelab/msevol/blob/master/examples/exemple_ward/Ward_run.R) demonstrates the use of the `Ward` class to execute a simulation. It performs two distinct simulations: one without antibiotic treatment and one with it. In summary, running a simulation involves initializing the ward, iterating through a loop that repeats (some of) the ward events, and, if necessary, performing intermediate ward follow-ups (e.g. tracking the number of patients under antibiotics), which may not be explicitly included in the Ward definition.

#### Step 1 - Run configuration (packages, working directory)

```
##----------------------------------------------------------------------------##
## Options, packages and generic functions
##----------------------------------------------------------------------------##

## WORKING DIRECTORY
## Make sure the the working directory is Rmsevol, i.e. the root folder that
## directly contains 'bin' (with the msevolcli.exe client)

getwd()


## PACKAGES

library(data.table)
library(tidyr)
library(ggplot2)
library(visNetwork)
library(bit64)
library(Rmsevol)
library(R6)
library(gridExtra)


## WARD class
source("../examples/exemple_ward/Ward_class.R")

```

#### Step 2 - Create a new ward

```
##----------------------------------------------------------------------------##
## RUN 1 - NO ANTIBIOTIC TREATMENT
##----------------------------------------------------------------------------##

my_params <- list(
  # graph model
  basal_growth = 0.1, 
  basal_survival = 0.99, 
  carrying_capacity = 1E6,
  antibiotic_pressure = 0.1,
  diffusion_patch_to_patch = 2.5E-11,
  # Initial state
  n_patients = 25,
  n_colonized = 0,
  # "Ward" event
  max_admission = 8,
  prop_sensitive_at_admission =0.10,
  proba_discharge = 1/6,
  screening_threshold = 100, 
  ##run param
  run_path="ward_test",
  run_n_steps = 24*10,
  run_n_writes = 1
)

my_ward <- Ward$new(params = my_params)
```

#### Step 3 - Run the loop

```
for(ti in 1:365){
  my_ward$run_step()
  my_ward$discharge_patient()
  my_ward$admit_patients()
  my_ward$screen_patients()
}
```

#### Step 4 - If needed, simulate more realistic screening and save outputs 

```
## SIMULATES MORE REALISTIC SCREENING

actual_screening <- function(true_sample_data, period = 7, compliance = 0.9, sensitivity = 0.9){
  
  ## Periodic sampling only (e.g. weekly)
  actual_sample_info <-true_sample_data[time%%period == 1,] 
  
  ## Compliance
  actual_sample_info <- actual_sample_info[sample(1:nrow(actual_sample_info), rbinom(1, nrow(actual_sample_info), compliance)),]
  
  ## Sensitivity
  actual_sample_info[, test_status:= true_status]
  positive_screening_idx <- which(actual_sample_info$true_status=="Sensitive")
  false_positive_idx <- sample( positive_screening_idx, rbinom(1, length(positive_screening_idx), 1-sensitivity))
  actual_sample_info[false_positive_idx, test_status:="Free"]
  
  ## output
  return(actual_sample_info)
}

actual_sample_info <- actual_screening(my_ward$sample_info)



## Saving example results

saveRDS(my_ward, 
        "../examples/exemple_ward/ward_NoATB.rds")


saveRDS(actual_sample_info,
        "../examples/exemple_ward/ward__NoATB_screening.rds")
```

This first example, without antibiotics, does not include specific temporary follow-up. This is because, with extensive screening, the time dynamics of the number of (colonized) patients in the ward are readily available. A second example, including antibiotic treatments and the regular follow up of the number of treated patients, is also included in the script.



### Analyzing a single simulation

Finally, the script [Ward_analysis.R](https://github.com/rasigadelab/msevol/blob/master/examples/exemple_ward/Ward_analysis.R) demonstrates how to analyze the resulting Ward object to monitor ward occupancy, the time dynamics of patients colonized by sensitive bacteria (either true colonization or detected through screening), and the number of hospital-acquired colonizations. The corresponding code, highly specific from our use-case, is not provided here; only the results are displayed.

<u> Figure : Patients dynamics </u>

![msevol_ward_noatb_occupancy](https://github.com/user-attachments/assets/4af47824-f578-49f6-8933-a460e69253ed)

<u> Figure : Colonized patients dynamics </u>

![msevol_ward_noatb_colonizations](https://github.com/user-attachments/assets/994a4694-6af0-47d1-8a6c-3ee6563da4ad)

<u> Figure : Hospital-acquired transmission </u>

![msevol_ward_noatb_hai](https://github.com/user-attachments/assets/89b238c5-5532-474c-a3e3-5ab3c17b50a1)


<u> Table: summary statistics of the run 1 (without antibiotic treatment) </u>

| Indicator |  Value (single run) |
| ----------------------------- |--------------|
| Total number of admission | n = 1562 |
| Patient length of stay  (mean +/-sd [range]) |  5.9 +/- 5.4 [1; 41] days | 
| Daily number of patients in the ward (mean +/-sd [range]) | 25.3 +/- 6.1 [10; 46] |
| Total number of importation i.e. patients colonized at admission | 138 (8.8 % of total admission) |
| True Daily number of colonized patients in the ward (mean +/-sd [range]) | 4.0 +/- 2.9 [0; 15] |  
| True Daily proportion of colonized patients in the ward (mean +/-sd [range]) | 15.7 +/- 10.4 [0; 55%] |  
| Apparent number of colonized patients in the ward (mean +/-sd [range]) | 2.9 +/- 2.5 [0; 10] |  
| Apparent proportion of colonized patients in the ward (mean +/-sd [range]) | 11.7 +/- 8.7 [0; 33%] |
| Total number of hospital-acquired colonization | 106 (6.8% of total admission) |
| Detected number of hospital-acquired colonization | 58 (3.7 % of total admission)|
| True Daily number of transmissions (mean +/-sd [range]) | 0.3 +/- 0.6 [0; 4] | 
| Detected number of transmissions (mean +/-sd [range]) | 1.1 +/- 1.6 [0; 7] |   
  

