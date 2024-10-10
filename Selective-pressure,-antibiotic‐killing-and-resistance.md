In *msevol*, antibiotic stress is not defined by a specific antibiotic concentration in the environment, but rather by the probability of killing a fully sensitive bacterium within a single time step. The objective of this example section is to illustrate the cell dynamics in response to different antibiotic pressures. This is achieved by mimicking two laboratory experiments commonly used to evaluate antimicrobial resistance: time-kill assays and microtiter minimal inhibitory concentration tests. 


# Time-kill assays

Corresponding codes can be found in the script [msevol_time_kill_assay.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_resistance/msevol_time_kill_assay.R).


## Time-kill curve of bacteria fully sensitive to stress

We simulate the dynamics of a sensitive bacterial strain across a set of independent patches subjected to increasing levels of stress. Figure below shows the cell dynamics from two distinct simulations, each employing different basal growth rates and stress ranges. The figure highlights the relationship between stress intensity and basal net growth probability, where the minimum inhibitory stress (noted MIS, by analogy with the MIC) corresponds approximately to the net growth rate of the bacteria. Note that fully sensitive bacteria with very different growth probabilities will consequently have very different MIS for the same antibiotics.


<u>Figure: Time-kill assay of two sensitive cells lines</u>
> _Sensitive cells with a fixed growth probability (0.3 per step in simulation A, or 0.1 per step in simulation B) were simultaneously evolving in a set of independent patches with increased selective stress (e.g. ranging from stress = 0.1 to 0.4 per step for simulation A, meaning that 10% to 40% of the sensitive cells are expected to be killed by the antibiotics during 1 simulation step). Cells growth were monitored during t = 1000 time steps. Curves represents the within-patches cells dynamics, i.e. the cell growth in function of the pressure. MIS, corresponding to the first stress that prevent the cells to grow is around 0.23 per the cell line A; and around 0.09 per the cell line B. In both case, it roughly correspond to the basal net growth rate (with a slight bias due to the sequential order of the events)._  


![msevol_resistance_TimeKillSensitive](https://github.com/user-attachments/assets/3ebf3008-99e7-4b36-88aa-6b98cbab18a5)



