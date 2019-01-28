<img align="left" width=80 height=80  src="https://user-images.githubusercontent.com/9025925/46655150-0c3d7300-cbab-11e8-8a8a-ec0c2cdc4c68.jpg" />


# Darwin

Please refer to the example section for an in depth tutorial. 

<table>
<tr><th>Example</th><th>Concept</th></tr>
<tr><td><a href="0.-Minimize-Mathematical-Function-Rastrigin-Part-1">Minimize Rastrigin Part 1</a></td><td>Introduction. Solving numerical problems. Creating a fitness function.</td></tr>

<tr><td><a href="1.-Minimize-Mathematical-Function-Rastrigin-Part-2">Minimize Rastrigin Part-2</a></td><td> Configure the algorithm. Crossover function</td></tr>
<tr><td><a href="2.-Minimize-Mathematical-Function-Rosenbrock">Minimize Rosenbrock</a></td><td>Sub populations, migration and multi threading</td></tr>
<tr><td><a href="3.-Charting-,-Visualization-and-result-listener">Charting-,-Visualization-and-result-listener</a></td><td>Using result listeners to access data during computation, display charts showing the ga's output. Save results to file for later usage</td>
<tr><td><a href="4.-Custom-categorical-problems">Custom-categorical-problems</a></td><td>Implementing custom non numerical problems</td>
</tr>
</table>

#### Terminology 
* **Fitness function:** the main objective of the genetic algorithm is to minimize a given function, otherwise known as objective function. The **fitness value** of an individual indicates how good of a solution the given answer represents
* **Individual:** a solution to the given problem. An individual holds a unique set of variables which can be applied to the fitness function to compute a value  
* **Population:** A collection of (solution) individuals 
* **Generation:** Due to the itterative nature of genetic algorithms a population advances thoruhout time. A population at a given time is called a generation. 
* **Search Space:** all possible variable combinations
* **Diversity:** How similar individuals in a population are. As the generation count progresses the populations are bound (and expected) to diverge to a solution. Keeping a healthy share of distinct individuals in the population prevents the algorithm to get stuck in local minima. A diverse population features individuals with many different traits. 
* **Exploration:** the act of identifying unique unseen variable combinations in the search space
* **Exploition:**  the act of utilizing known good variable combinations and thus pruning the search space