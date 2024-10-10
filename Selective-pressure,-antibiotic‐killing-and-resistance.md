In *msevol*, antibiotic stress is not defined by a specific antibiotic concentration in the environment, but rather by the probability of killing a fully sensitive bacterium within a single time step. The objective of this example section is to illustrate the cell dynamics in response to different antibiotic pressures. This is achieved by mimicking two laboratory experiments commonly used to evaluate antimicrobial resistance: time-kill assays and microtiter minimal inhibitory concentration tests. 


# Time-kill assays

Corresponding code can be found in the script [msevol_time_kill_assay.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_resistance/msevol_time_kill_assay.R).


## Time-kill curve of bacteria fully sensitive to stress

We simulate the dynamics of a sensitive bacterial strain across a set of independent patches subjected to increasing levels of stress. Figure below shows the cell dynamics from two distinct simulations, each employing different basal growth rates and stress ranges. The figure highlights the relationship between stress intensity and basal net growth probability, where the minimum inhibitory stress (noted MIS, by analogy with the MIC) corresponds approximately to the net growth rate of the bacteria. Note that fully sensitive bacteria with very different growth probabilities will consequently have very different MIS for the same antibiotics.


<u>Figure: Time-kill assay of two sensitive cells lines</u>
> _Sensitive cells with a fixed growth probability (0.3 per step in simulation A, or 0.1 per step in simulation B) were simultaneously evolving in a set of independent patches with increased selective stress (e.g. ranging from stress = 0.1 to 0.4 per step for simulation A, meaning that 10% to 40% of the sensitive cells are expected to be killed by the antibiotics during 1 simulation step). Cells growth were monitored during t = 1000 time steps. Curves represents the within-patches cells dynamics, i.e. the cell growth in function of the pressure. MIS, corresponding to the first stress that prevent the cells to grow is around 0.23 per the cell line A; and around 0.09 per the cell line B. In both case, it roughly correspond to the basal net growth rate (with a slight bias due to the sequential order of the events)._  


![msevol_resistance_TimeKillSensitive](https://github.com/user-attachments/assets/3ebf3008-99e7-4b36-88aa-6b98cbab18a5)

<br>

## Modulation of stress by susceptibility 

The impact of antibiotic stress can be modulated by a 'susceptibility' parameter, which reduces the antibiotic's killing effect under a given stress level 'a'. If a stress kills on average a% of sensitive cells, cells with susceptibility 's' will experience a reduced mortality rate, with only a proportion of a*s being affected. Consequently, the minimum inhibitory stress (MIS) for cells with susceptibility 's' is approximately MIS/s compared to fully sensitive cells.  Figure below demonstrates how the susceptibility parameter directly influences the MIS.

<u> Figure: Time-kill assay of a resistant cells line with basal growth of 0.1 per time step </u>
> _Bacterial cell line now carries a chromosomal resistant gene, conferring a reduced sensitivity to selective pressures (s = 0.5 in simulation 1, s = 0.1 in simulation 2 and s = 0.36 in simulation 3). As in sensitive model, cells were evolving in different independent patches with increase stress. It can be observed that the MIS increases proportionally as sensitivity decreases._ 

> _One can note on that some artificial ARGs may be introduced to decouple growth rate and stress in the case of bacterial strains with same minimum inhibitory concentrations but different growth rate (see the last simulation, where the MIC of slow-growing cells is of the same magnitude as that of sensitive, fast-growing cells)_

![msevol_resistance_TimeKillResistant](https://github.com/user-attachments/assets/1a140488-9fea-4a47-a191-ac98638e59aa)




# Simulations of Minimum Inhibitory Stress/Concentration Experiment 

Corresponding code can be found in the script [msevol_mic_assay.R](https://github.com/rasigadelab/msevol/blob/master/examples/example_resistance/msevol_mic_assay.R)

Another common way to evaluate the resistance of a bacterial strain is the microtiter minimum inhibitory concentration (MIC) test. In this example, we use msesevol to simulate a 96 well plate (8 rows, 12 columns), in which :
* the first column serves as a control, with no antibiotic present (patch pressure = 0.0);
* the second column is initialized with a stress set to 1.0,
* in each successive column (from 3 to 12), the antibiotic concentration is halved relative to the previous column. 

Each row evaluates the minimum inhibitory stress of one strain containing a chromosomal resistant gene, whose susceptibility is halved relative to the previous row. The simulation is conducted for a fixed number of time steps

<u> Figure : effect of sensitivity on the MIS using microtiter MIC-like simulation <\u>
> Note that the Minimum Inhibitory Stress (MIS) is increased by a factor of 2 each time the sensitivity decreases by a factor of 2.

![msevol_resistance_MIS](https://github.com/user-attachments/assets/3ad60a16-1ef4-4104-9686-bded64553e3a)
