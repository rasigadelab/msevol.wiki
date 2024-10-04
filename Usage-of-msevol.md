In this section, we will demonstrate how to use *msevol* with a simple toy model that includes at least one instance of each type of admissible agent and edge, in order to illustrate how to configure a model with R. The corresponding R script can be found in LINK.

# Toy scenario

Briefly, the toy model simulates a bacterial strain being either sensitive or resistant to two antibiotics.  Moderate resistance to the first antibiotic is conferred by a chromosomal resistance gene, while near-complete resistance to the second antibiotic is encoded by a conjugative resistance plasmid carrying a resistance gene. 

This multi-drug resistant bacterial cell can circulate between two interconnected patches (or metapopulations), each exposed to a different antibiotic.


# Pre-simulation instructions

Before any R simulations with msevol, you must : 
1. Set the working directory to the root folder containing a "bin" subdirectory with the "msevolcli.exe" executable file in it. 
2. Load all relevant packages, including Rmsevol, data.table, bit64, tidyr, ggplot2 and visNetwork.  


```
##----------------------------------------------------------------------------##
## Options, packages and generic functions
##----------------------------------------------------------------------------##

## WORKING DIRECTORY
## Make sure the the working directory is a  root folder that directly contains 'bin' (with the msevolcli.exe executable in it)
## e.g. replace "C:/Users/Lenuzza/Desktop/git_msevol" with the path of the folder where you cloned the msevol repository

setwd("C:/Users/Lenuzza/Desktop/git_msevol/Rmsevol/")


##  LOAD PACKAGES

library(data.table)
library(tidyr)
library(ggplot2)
library(visNetwork)
library(bit64)
library(Rmsevol)

```



