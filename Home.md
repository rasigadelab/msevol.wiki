# msevol: Multi‐Scale EVOLution of Antibiotic Resistance

The project implements a stochastic, multi-scale ecosystem modelling framework based on a minimal directed acyclic graph (MDAG) representation of the nested architecture of biological systems. The primary motivation is  the simulation of large bacterial populations in the context of antimicrobial resistance epidemics. 

*msevol was developed at the [Centre International de Recherche en Infectiologie](https://ciri.ens-lyon.fr/)(CIRI), University of Lyon, Hospices Civils de Lyon, based on concepts and original implementation (2017-2024) by Jean-Philippe Rasigade (jean-philippe.rasigade@chu-lyon.fr). It was supported  by the French National Research Agency (ANR) as part of the [ResisTrack project](https://anr.fr/en/funded-projects-and-impact/funded-projects/project/funded/project/b2d9d3668f92a3b9fbbf7866072501ef-44177f4d60/) (ANR-20-CE35-0012), the [LABEX ECOFECT](https://anr.fr/ProjetIA-11-LABX-0048) (ANR-11-LABX-0048) of Université de Lyon, within the program "Investissements d'Avenir" (ANR-11-IDEX-0007) operated by the ANR, and by the RESPOND program of the Université de Lyon (UDL).*


## Rationale for the use of MDAG

Antimicrobial resistance is characterized by 1) a nested organization of different evolutive units (e.g. resistance genes carried by chromosomes or 
mobile genetic elements, which are in turn are carried by bacteria organized in populations competing for resources in some patient populations 
structured in hospital wards, ... )<sup>[1](#Andersson2017), [2](#Baquero2017)</sup>; and by 2) very large populations of possibly identical elements.    

Such nested systems are conveniently represented by inclusion trees. This is notably the case in the membrane computing formalism <sup>[3](#Paun2001)</sup> previously used to develop an efficient simulator of antimicrobial resistance in hospital-settings <sup>[4](#Campos2015), [5](#Campos2019), [6](#Campos2020)</sup>. However, the tree architecture inherently creates redundancy of identical elements, that are duplicated when contained within different contexts. Such redundancy strongly limits the size of the simulated population, that could bias the occurrence of rare events involved in antimicrobial resistance. To circumvent this redundancy and to enable the simulation of very large populations, *msevol* intends to use a compressed, non-redundant representation of the inclusion tree, i.e. minimal directed acyclic graph (MDAG), in which every identical subtrees are merged together to appear only once. This approach is common in tree compression <sup>[7](#Bousquet2015)</sup>.

By using MDAG, msevol seeks to balance between computational efficiency offered by population approaches and flexibility offered by Agent-based simulations. Large populations of similar elements are handled as a single element, both in memory and in computation. All stochastic events affecting this elements can be computed once at the population level, provided that there is an effective distribution of these changes to higher levels. Consequently, computational complexity is expected to increase only with the size of the MDAG, hence with the number of unique entities (MDAG nodes) and their connectivity (MDAG edges), rather than with the size of the population.

<br>
<br>
 
![msevol_mdag_compression](https://github.com/user-attachments/assets/48233002-8316-407c-a256-c7b87f51ed05)


## Project overview

The core of the *msevol* simulator is programmed in C++. It includes: 

*  a theoretical module (referred to as `hgraph` and `msgraph` in the source code) that manages basic operations on MDAG, applicable to all ecosystems regardless of the biological agents or events. This module is based on C++ template metaprogramming <sup>[8](#Vandevoorde2018)</sup>, making it fully independent of the biological model and allowing advanced users to easily implement new models without the need to reprogram all the MDAG manipulation environment. 

* an applicative module (the `msmodel` part of the source code) implementing the antimicrobial resistance ecosystem described [here](https://github.com/rasigadelab/msevol/wiki/Current-Biological-Model).

* a command-line interface (the executable msevolcli.exe, `msevolcli` part of the project), actually running a simulation with any admissible initial configuration (stored as a set .csv files, see format [here](https://github.com/rasigadelab/msevol/wiki/Using-msevol-without-R#input-format)) without requiring any C++ programming.

In addition to the core C++ simulator, the *msevol* software also includes Rmsevol, a companion R package developed to enhance usability. [Rmsevol](https://github.com/rasigadelab/msevol/wiki/Using-msevol-with-R) facilitates model input/output formatting, handle the execution of the .exe file, and provide tools for data visualization and analysis.









***

## References

<a name="Andersson2017"></a>[1] Andersson DI. and Hughes D., *Selection and Transmission of Antibiotic-Resistant Bacteria.* Microbiol Spectr 5:10 (2017) doi: [10.1128/microbiolspec.mtbp-0013-2016](https://doi.org/10.1128/microbiolspec.mtbp-0013-2016)

<a name="Baquero2017"></a>[2] Baquero F., *Transmission as a basic process in microbial biology.* Lwoff Award Prize Lecture, FEMS Microbiology Reviews, Volume 41, Issue 6 (2017), doi:[10.1093/femsre/fux042](https://doi.org/10.1093/femsre/fux042)

<a name="Paun2001"></a>[3] Păun G.,  *From cells to computers: computing with membranes (P systems)*, Biosystems, vol. 59, no 3 (2001) doi: [10.1016/S0303-2647(00)00143-X](https://doi.org/10.1016/S0303-2647(00)00143-X)

<a name="Campos2015"></a>[4] Campos M. *et al.*, *A membrane computing simulator of trans-hierarchical antibiotic resistance evolution dynamics in nested ecological compartments (ARES)*, Biol. Direct, vol. 10, no 1 (2015), doi: [10.1186/s13062-015-0070-9](https://doi.org/10.1186/s13062-015-0070-9)

<a name="Campos2019"></a>[5] Campos M. *et al.*, *Simulating Multilevel Dynamics of Antimicrobial Resistance in a Membrane Computing Model*, mBio, vol. 10, no 1 (2019), doi: [10.1128/mBio.02460-18](https://doi.org/10.1128/mBio.02460-18)

<a name="Campos2020"></a>[6] Campos M. *et al.*, *Simulating the Influence of Conjugative-Plasmid Kinetic Values on the Multilevel Dynamics of Antimicrobial Resistance in a Membrane Computing Model*, Antimicrob. Agents Chemother., vol. 64, no 8 (2020) doi: [10.1128/AAC.00593-20](https://doi.org/10.1128/AAC.00593-20)

<a name="Bousquet2015"></a>[7] Bousquet-Mélou M. *et al.*, *XML Compression via Directed Acyclic Graphs*, Theory Comput. Syst., vol. 57, no 4 (2015) doi: [10.1007/s00224-014-9544-x](https://doi.org/10.1007/s00224-014-9544-x)

<a name="Vandevoorde2018"></a>[8] Vandevoorde D. *et al.*, *C templates: the complete guide.* Second edition. Boston Columbus Indianapolis New York San Francisco Amsterdam Cape Town Dubai London Madrid Milan Munich Paris Montreal Toronto Delhi Mexico City Sao Paulo Sydney Hong Kong Seoul Singapore Taipei Tokyo: Addison-Wesley; 2018. 788 p.

