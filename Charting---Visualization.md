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



## Variable Inspection 

The variable in
### The color key 



A logaritmic scaling of the fitness puts more weight on the high end of the 


The Y-Axis mirrors it values!. Opposed to ordinary graphs high values are plotted at the bottom and low values are plotted at the top of the graph. Originally this design was implemented due to only fitnesses being plotted on the axis and a low fitness indicating a high .

This might be changed in the future but the user should be aware of the axis when reading the charts
