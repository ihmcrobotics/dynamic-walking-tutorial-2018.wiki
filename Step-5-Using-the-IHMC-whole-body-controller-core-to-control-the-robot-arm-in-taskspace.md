The next technique we're going to explore is how to use the Whole-Body Controller Core (WBCC) for task space control of the arm end effector.

First, we will want to follow the same steps as before to import the `robot-arm-three` project in to our workspace (File > Import; Existing Gradle Project):

![ImportPopup4](images/Eclipse-ImportPopup5.png)

Once the import completes, you should have a Robot Arm Three project. If you launch the `RobotArmThreeSimulation.java` class the same way we have in the past (Right Click -> Run As -> Java Application), you should get an SCS simulation. If you press the Simulate button ![SimulateButton](images/SCS-SimulateButton.png) you should see a slightly different simulation: The robot arm will trace a trajectory through task space, which is animated in the simulation GUI:

![7DoFArmOne](images/SCS-7DoFArmThree.gif)

We are actually reusing the model and optimization parameters from the previous exercise (the build files establish a link between the previous project and the current one). There is a new Simulation entrypoint (`RobotArmThreeSimulation`) that we've already explored, but the major differences are found in the Controller (`RobotArmThreeController.java`)

The major difference is the usage of the `SpatialFeedbackControlCommand` which we use to define feedback control goals for a given rigid body (in this case, the arm's end effector) in task-space rather than defining a collection of joint space goals.

Once again, the control mode for the WBCC is defined in `RobotArmThreeSimulation` and can be changed to test the different modes.

In addition to now formulating an objective for the end-effector instead of the joints, note that we use the additional command: `PrivilegedConfigurationCommand`. This command triggers an extra feature of the WBCC that can exploits the redundancy of a robot to 'attract' the joints towards the middle of their range of motion for instance. In more details, using the `PrivilegedConfigurationCommand` you can provide the WBCC with a preferred robot joint configuration that is then added as a secondary objective which is optimized for without disturbing the main objectives, i.e. the end-effector taskspace objective in his example.

Finally, this example also highlights a feature of SCS: the `YoGraphic`. These `YoGraphic`s can be used to dynamically display and updates 3D graphics in the simulation 3D view which can be extremely useful to provide more intuitive feedback when debugging a complicated controller. It is used here to display the trajectory that the robot is tracking and the control frame that represent the coordinate system attached to the end-effector that is being controlled by the WBCC.


When you're ready, let's keep going with the next and final example [Step 6](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/Step-6-The-robot-walker).
