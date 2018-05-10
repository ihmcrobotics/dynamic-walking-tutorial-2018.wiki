Before introducing the IHMC whole-body controller core, let's rapidly discover the Simulation Construction Set, aka SCS, using the already existing simulation of a child's mobile toy.

Let's open the class "MobileSimulation.java":

![PackageExplorerSnapshot2](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-PackageExplorer2.png)

In the newly opened Java editor, right click anywhere on the code the "Run As > Java Application":

![RunAsSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-RunAs1.png)

Soon enough, SCS should appear:

![MobileSimulationSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/SCS-MobileSimulation1.png)

Click on the Simulate button to see the mobile animate: ![SimulateButtonSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/SCS-SimulateButton.png)

When the simulation is done, you can scrub through the simulation frames by holding down the left mouse click on one of the graphs and dragging left/right.

In the left region, under the search tab, variables can be searched by name and added to a graph, for instance, try searching for one of the joint positions by typing "q_gimbal_" and then drag and drop the variable in one of the graphs.

SCS has a variety of useful features dedicated for efficiently debugging controllers.
When you're ready, let's move on to the next step of this tutorial.