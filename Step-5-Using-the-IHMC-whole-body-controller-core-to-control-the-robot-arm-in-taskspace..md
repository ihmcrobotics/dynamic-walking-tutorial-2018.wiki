The next technique we're going to explore is how to use the Whole-Body Controller Core for task space control of the arm end effector.

First, we will want to follow the same steps as before to import the `robot-arm-three` project in to our workspace (File > Import; Existing Gradle Project):

![ImportPopup4](images/Eclipse-ImportPopup5.png)

Once the import completes, you should have a Robot Arm Three project. If you launch the `RobotArmThreeSimulation.java` class the same way we have in the past (Right Click -> Run As -> Java Application), you should get an SCS simulation. If you press the Simulate button ![SimulateButton](images/SCS-SimulateButton.png) you should see a slightly different simulation: The robot arm will trace a trajectory through task space, which is animated in the simulation GUI:

![7DoFArmOne](images/SCS-7DoFArmThree.gif)

We are actually reusing the model and optimization parameters from the previous exercise (the build files establish a link between the previous project and the current one). There is a new Simulation entrypoint (`RobotArmThreeSimulation`) that we've already explored, but the major differences are found in the Controller (`RobotArmThreeController.java`)

The major difference is the usage of the `SpatialFeedbackControlCommand` which we use to define feedback control goals for a given rigid body (in this case, the arm's end effector) in task-space rather than defining a collection of joint space goals. Explore this setup.