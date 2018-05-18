For our next example, we're going to replicate the same feedback control concepts of to follow jointspace trajectories but we're going to use the IHMC Whole-Body Controller Core to do so. The IHMC Whole-Body Controller Core is a quadratic programming feedback control library for coordinated whole-body motion.

First, we will want to follow the same steps as before to import the `robot-arm-two` project in to our workspace (File > Import; Existing Gradle Project):

![ImportPopup4](images/Eclipse-ImportPopup4.png)

Once the import completes, you should have a Robot Arm Two project. If you launch the `RobotArmTwoSimulation.java` class the same way we have in the past (Right Click -> Run As -> Java Application), you should get an SCS simulation. If you press the Simulate button ![SimulateButton](images/SCS-SimulateButton.png) you should see something more or less the same as what we saw in the previous simulation:

![7DoFArmOne](images/SCS-7DoFArmTwo.gif)

You can see, however, that the list of files we're using are slightly different.

The physical properties of the robot model are the same, but we have some new functionality:

1. `RobotArmTwoOptimizationSettings.java` contains all of the relevant parameters for configuring the optimzation solver. As mentioned above, The Whole-Body Controller Core uses quadratic programming to solve the control problem. This class defines the relevant properties that tune the solver for our use case.
2. `RobotArmTwoController.java` defines a feedback controller similar to the previous example, but as mentioned this time it uses our optimization library instead of direct PD control. You can examine this class to see how the controller stack is initialized and configured for joint-space feedback control.