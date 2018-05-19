Let's now finally introduce the IHMC whole-body controller core using this example. To do so, we're going to replicate the same feedback control concepts of to follow jointspace trajectories but this time using the IHMC Whole-Body Controller Core. As we go through this example we will introduce in more details what this controller core is about.

First, we will want to follow the same steps as before to import the `robot-arm-two` project in to our workspace (File > Import; Existing Gradle Project):

![ImportPopup4](images/Eclipse-ImportPopup4.png)

Once the import completes, you should have a Robot Arm Two project. If you launch the `RobotArmTwoSimulation.java` class the same way we have in the past (Right Click -> Run As -> Java Application), you should get an SCS simulation. If you press the Simulate button ![SimulateButton](images/SCS-SimulateButton.png) you should see something more or less the same as what we saw in the previous simulation:

![7DoFArmOne](images/SCS-7DoFArmTwo.gif)

Note that in this example we reuse the `RobotArmOne`. Here is the new set of classes you should in this project:

1. `RobotArmTwoOptimizationSettings.java` contains all of the relevant parameters for configuring the optimzation solver.
2. `RobotArmTwoController.java` defines a feedback controller similar to the previous example, but this time using controller core.

