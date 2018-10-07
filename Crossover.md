# Crossover

Crossover generates a new offspring by recombining genes from multiple parent individuals. Crossover takes place by randomly picking genes from one  

Image

## **Fuzzy** vs **Discrete**





## Implementation Example

The crossover operation is defined in the Individual's crossover function

````Java
public abstract Individual crossover(CrossoverStrategy crossoverStrategy, Individual... crossoverParent);
````

crossoverStrategies may implement a 

`getCrossoverVectorDiscrete`
`getCrossoverMatrixFuzzy`


## Crossover Strategy

The crossover strategy defines which genes are selected from which parent.

### Scattered Discrete

### Scattered Fuzzy

### SinglePointDiscrete

### SinglePointFuzzy

## Crossover Interfaces