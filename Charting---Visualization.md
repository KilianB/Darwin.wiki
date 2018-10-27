Darwin offers two type of charts to better understand what is going on during calculation. Visual aid often is of tremendous aid when fine tuning algorithm settings, both for numerical and categorical data.

Both charts will automatically b


The fundamental idea is rather simple. Register a result listener to the genetic algorithm and when ever a new generation was created use the returned individuals to plot data. You could go right ahead and implement your own gui, luckily two basic JavaFX implementations are available via the `com.github.kilianB.geneticAlgorithm.charting.ChartHelper` class to dive into charting without doing much coding on your own.


````Java
var geneticAlgorithm;
geneticAlgorithm.addResultListener(){


}
geneticAlgorithm.calculate(0);

```` 





## Overall Progress
The overall progress pane gives a survey of the fitness of the population. It's strong suit is to visualize development of the fitness values as well as population diversity and overall progress. It's really suited to see how choosing different algorithm settings influence the behavior of the calculation. 

The overall progress pane is straight forward. All you have to do is 

Be aware that 


Right clicking on the graph allows you to export it as an ..



## Variable Inspection 

The variable in
### The color key 


### Variable Descriptor Interface


Categories are assigned by utilizing the `equals()` and `hashCode()` contract



A logaritmic scaling of the fitness puts more weight on the high end of the 

**How to read the chart**
The Y-Axis mirrors it values!. Opposed to ordinary graphs high values are plotted at the bottom and low values are plotted at the top of the graph. Originally this design was implemented due to only finesses being plotted on the axis and a low fitness indicating a high .

The color key visualizes the average normalized fitness of all solutions in this square. This means that a red square does not necessarily mean the best solution will be found there but that solutions present there are on average pretty good. Be aware that average values are also depended on sample sizes which usually vary widely on these charts. 

The best found solution will always be at 100% fitness while the worst will be at 0%. Due to it's nature, genetic algorithm, the overall individual fitness is not normally distributed but skewed towards a low value when taking every generation and individual into consideration. Logarithmically scaling the color key allows to offset the heavy density found at the bottom and lets you differentiate the areas of interest more closely. 


This might be changed in the future but the user should be aware of the axis when reading the charts
