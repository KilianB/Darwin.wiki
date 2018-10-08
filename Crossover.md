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

Given a limited population size it regularly happens that more crossover parents are needed than individuals are present in the initial population. In this case parents may be used multiple times as defined in the [[Selection strategy|Selection strategy]]. To prevent clones from appearing Darwin does it's best to avoid identical parents participating in the same crossover operation.

The crossover operation is defined in the Individual's crossover functions and has to be implemented on a per problem basis. Opposed to most implementations we allow for an arbitrary number of parent's to be part of the crossover step.

````Java
public abstract Individual crossover(CrossoverStrategyFuzzy crossoverStrategy, Individual... crossoverParent);
public abstract Individual crossover(CrossoverStrategyDiscrete crossoverStrategy, Individual... crossoverParent);
````

The `crossoverStrategy` dictates how genes should be selected from the parents passed on in the `crossoverParent` array. As described beforehand, crossover strategies may either employ a fuzzy or discrete approach and handling these differ slightly.
`getCrossoverVectorDiscrete` will return a crossover vector containing the index pointing to a parent that should be used as source of the gene. 

<p align="center">
<img src="https://user-images.githubusercontent.com/9025925/46599393-8b697300-cae7-11e8-8ed7-799df9e82153.jpg" />
</p>

````Java
//Discrete crossover
int[] crossoverVector = crossoverStrategy.getCrossoverVectorDiscrete(crossoverParent);
//For each gene
for(int i = 0; i < crossoverVector.length; i++) {
    int parIndex = crossoverVector[i]; 
    newValues[i] = crossoverParent[parIndex].getValue(i);
}
````

***



<img align="right" src="https://user-images.githubusercontent.com/9025925/46599755-70e3c980-cae8-11e8-8c91-0731a2e83466.jpg"/>

`getCrossoverMatrixFuzzy` returns a matrix indicating how much each parent contributes to the new gene. If we are working with numerical primitives we can employ the following code:

````Java
for(int parIndex = 0; parIndex < crossoverParent.length; parIndex++) {
    for(int gene = 0; gene < genes.length; gene++) {
        newValues[gene] += crossoverParent[parIndex].getValue(gene);
    }
}
````

An individual may choose to support both fuzzy and discrete strategies 


Be aware that analogous to mutation the state of individuals is immutable and therefor a new individual has to be generated and returned at the end of this function.

crossoverStrategies may implement a 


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