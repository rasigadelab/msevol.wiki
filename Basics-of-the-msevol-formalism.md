# Representation of agents (= biological entities)

In _msevol_, a biological entity is assumed to be entirely defined by : 
1.  its **type** (e.g. a bacterial cell), 
2.  its **content** (i.e. a set of lower-level entities, such as mobile genetic elements), and 
3.  its **properties** (i.e. a set of parameters that control its behavior, such as the exponential growth rate of bacteria). These properties result from intrinsic properties (i.e. fixed parameters specific to the agent regardless of its content) modulated by the properties of its contents (e.g. the basal growth rate of a bacterium modulated by the fitness cost imposed by plasmids and ARG carried by the cells). They are assumed to be context-independent, meaning that they cannot depend on the upper-level entity containing the element. 

Consequently, a biological element can formally viewed as the following tuple : $`A_i  =  \left( id^{(i)},L^{(i)}, P_{intrinsic}^{(i)}, f_{prop}, e^{(i)} \right)`$, where : 

*  $`id^{(i)}`$  is the identifier of the element
*  $`L^{(i)}`$  represents its label (i.e. its type)
* $`P_{intrinsic}^{(i)}`$  are its intrinsic properties,  
* $`e^{(i)}`$  is a set of inclusion edges $`\left( id^{(i)} \right) \xrightarrow{m_{i,j}} \left( id^{(j)} \right) `$  indicating that the element i contains $`m_{i,j}`$ elements j  
* $`f_{prop}`$  is a 'propagation' function indicating how the intrinsic properties of the element are modulated by the properties of its content.
  
<br>

![msevol_agents](https://github.com/user-attachments/assets/222534c8-17bf-48e8-94d5-8a4ef0cb10ef)

<br>

# Representation of ecosystems

Viewed as a set of nested agents, a full eco-biological *msevol* model is formally represented by the following tuple : 
 
$`M =  \left( S, G, \{A_i\}_{i=1…n}, \{L_j\}_{j=1…J}, \{f_k\}_{k=1…K}, \{E_p\}_{p=1…P}   \right)`$

where 
* $S$ is the schema graph that specifies which agents (= vertices) and which relationships between them (= edges) can be included in any given configuration of the ecosystem, 
* $`A = \{A_i\}_{i=1…n}`$ is a set of unique agents actually composing the current ecosystem; 
* $`L= \{L_j\}_{j=1…J}`$ is a set of labels (also called **archetypes** in the sequel) representing both the type and the intrinsic properties of agents $`A_i`$ that contain it; 
* $`G`$ is a Minimal Directed Acyclic graph (MDAG) representing the hierarchical architecture between agents/labels,  
* $`F_{prop}  = \{f_k\}_{k=1…K}`$ is a set of propagation functions indicating how properties, i.e. attributes attached to vertices (= agents or labels) propagate from containees to containers; and 〖
* $`E= \{E_p\}_{p=1…P}`$  is a set of stochastic evolution events specifying the behavior and dynamics of the biological entities during a simulation. Stochastic event are implemented as graph rewriting rules that modify nodes and edges multiplicities while avoiding redundancy of agents. Their probability of occurrence is directly controlled by the agent's properties. 


It is noteworthy that $S$, $`F_{prop}`$ and $E$ define a generic biological model, whereas $A$, $L$ and $G$ represent a given configuration of this model.
