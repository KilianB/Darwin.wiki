# Crossover

The crossover step generates a new offspring by recombining genes from multiple parent individuals. Crossover takes place by randomly picking genes from the parents and assembling them to create a new individual.
The crossover step exploits already known solutions in order to focus on the currently covered search space.

<p align="center">
<img src="https://user-images.githubusercontent.com/9025925/46584446-7fd46880-ca63-11e8-8930-2997a1a2402c.png" />
</p>

## **Fuzzy** vs **Discrete**

### Fuzzy
<b>Fuzzy genes</b> are variables which can mathematically be divided and a crossover operation can take place by combining fractional parts of the gene from multiple parents. It has been shown that taking parts of a gene greatly decreases the time for the algorithm to converge to a good fitness value. Explanatory are numerical values.

Fuzz crossover **may** take fractions of each parents gene and combine it into a new value.
 The below formula shows how a single gene could be calculated from multiple parents:

<p align="center">
<img src="https://user-images.githubusercontent.com/9025925/46585231-7a305000-ca6e-11e8-8d8a-399b58f0c3eb.png" />
</p>

### Discrete
On the flip side **discrete variables** are variables which can **not** be mathematically subdivided in a meaningful way. Explanatory variables are letters, it does not make sense to take half A and combine it with half a B. In this case exactly one variable is taken from one parent and passed on to the new offspring.


## Implementation Example

The crossover operation is defined in the Individual's crossover function

````Java
public abstract Individual crossover(CrossoverStrategy crossoverStrategy, Individual... crossoverParent);
````

Depending on 

Be aware that analogouse to mutation the state of individuals is immutable and therefor a new individual has to be generated and returned at the end of this function.

crossoverStrategies may implement a 

`getCrossoverVectorDiscrete`
`getCrossoverMatrixFuzzy`


## Crossover Strategy

The crossover strategy defines which genes are selected from which parent.

### Scattered Discrete _Default_

Randomly choose a gene of a parent and assign it to the offspring.

### Scattered Fuzzy

### Scattered Fitness Fuzzy

Instead of randomly assigning how much each parent will contribute to the new individual, the parents fitness value linearly dictates the fraction of the gene passed on. 


If a fuzzy

### SinglePointDiscrete

<!--
 G_{n_{Offspring}} = \sum_{i = 1}^{parents} G_{n_{i}} * \frac{F_{i}}{F_\alpha } \\
 F_\alpha = \sum_{i = 1}^{parents} F_i -->

### SinglePointFuzzy


## Crossover Interfaces


fuzzy. The sum has to be 1!