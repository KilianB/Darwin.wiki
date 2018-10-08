# Crossover

The crossover step generates new offspring by recombining genes from multiple parent individuals. Crossover takes place by randomly picking genes from the parents and assembling them to create a new individual.
The crossover step exploits already known solutions in order to focus on the currently covered search space.

<p align="center">
<img src="https://user-images.githubusercontent.com/9025925/46584446-7fd46880-ca63-11e8-8930-2997a1a2402c.png" />
</p>

## **Fuzzy** vs **Discrete**



### Fuzzy
<b>Fuzzy genes</b> are variables which can mathematically be divided and a crossover operation can take place by combining fractional parts of the gene from multiple parents. It has been shown that taking parts of a gene greatly decreases the time to reach a good fitness value. Explanatory are numerical values. 

Fuzz crossover **may** take fractions of each parents gene and combine it into a new value.
 The below formula shows how a single gene could be calculated from multiple parents:

<p align="center">
<img src="https://user-images.githubusercontent.com/9025925/46585231-7a305000-ca6e-11e8-8d8a-399b58f0c3eb.png" />
</p>

### Discrete
On the flip side **discrete variables** are variables which can **not** be mathematically subdivided in a meaningful way. Explanatory variables are letters. It does not make sense to take 2/3rds of an **'A'** and combine it with 1/3rd **'B'**. In this case exactly one variable is taken from one parent and passed on to the new offspring.

![crossoverimage](https://user-images.githubusercontent.com/9025925/46597694-7d185880-cae1-11e8-9cac-725ce65d4565.jpg)



## Implementation Example

The crossover operation is defined in the Individual's crossover function and has to be implemented on a per problem basis. Opposed to most implementation Darwin allows for an arbitrary number of parent's to be part of the crossover step.

````Java
public abstract Individual crossover(CrossoverStrategy crossoverStrategy, Individual... crossoverParent);
````

Be aware that analogous to mutation the state of individuals is immutable and therefor a new individual has to be generated and returned at the end of this function.

crossoverStrategies may implement a 

`getCrossoverVectorDiscrete`
`getCrossoverMatrixFuzzy`

Discrete crossover strategies return a crossover vector which indicates for every gene who's parent's gene should be passed on.


## Crossover Strategy

The crossover strategy defines which genes are selected from which parent.

### Scattered Discrete _Default_

Randomly choose a gene of one of the parents and assign it to the offspring. Using the scattered approach is reasonable if the variables of the individual are not correlated. Scattered Discrete executes an additional check to ensure that no clean is created by this operation due to randomly picking genes from just one parent.

### Scattered Fuzzy

Compose the genes of the offspring by fractionally summing the genes of all parents.



### Scattered Fitness Fuzzy

Instead of randomly assigning how much each parent will contribute to the new individual, the parents fitness value linearly dictates the fraction of the gene passed on. 


### Single Point Discrete

The single point discrete strategy randomly chooses 

while ensuring that each parent contributes at least 1 gene to the 

Single Point strategies are reasonably used if the order of the variables correlate to each other. A good example illustrates the TODO construct string example in which consecutive genes are  


<!--
 G_{n_{Offspring}} = \sum_{i = 1}^{parents} G_{n_{i}} * \frac{F_{i}}{F_\alpha } \\
 F_\alpha = \sum_{i = 1}^{parents} F_i -->

### SinglePointFuzzy

The single point fuzzy algorithm returns the same result as the discrete version bu

## Crossover Interfaces


fuzzy. The sum has to be 1!