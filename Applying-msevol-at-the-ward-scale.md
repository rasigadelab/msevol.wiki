In its current C++ implementation, _msevol_ does not directly simulate hospital-specific events, as it focuses primarily on modeling intra-host competition and inter-host migration within a fixed host structure. However, it can be seamlessly integrated with R to customize and design tailored interventions that influence host dynamics. 

The objective of the following scripts is to demonstrate, using basic bacterial models (e.g. transmission of a sensitive bacteria), how to integrate _msevol_ with R to simulate bacterial transmission within a hospital ward.

# Implementation principle

To integrate _msevol_ at the scale of a hospital, users can represent a ward as an R object, with events categorized into **ward-level** events and **bacterial events**. Ward-level events primarily alter the structure of the patient population (e.g. admissions, discharges, patient isolations). These can be thought of as a set of R instructions that modify the patch network at regular intervals (e.g. every 24 hours). Bacterial events, in contrast, focus on simulating the distribution and evolution of bacterial populations within a fixed patient structure. These events can be understood as a run of _msevol_ during the periods separating ward-level events.




# Cross-transmission of a sensitive bacteria in a hospital ward

> Mettre ici le lien vers les scripts une fois ajoutés sur github.

## Scenario

## Output example