Let's now finally introduce the IHMC whole-body Controller Core which we may call the WBCC in the following. To do so, we're going to replicate the same feedback control concepts of to follow jointspace trajectories but this time using the IHMC WBCC. As we go through this example we will introduce in more details what this controller core is about.

First, we will want to follow the same steps as before to import the `robot-arm-two` project in to our workspace (File > Import; Existing Gradle Project):

![ImportPopup4](images/Eclipse-ImportPopup4.png)

Once the import completes, you should have a Robot Arm Two project. If you launch the `RobotArmTwoSimulation.java` class the same way we have in the past (Right Click -> Run As -> Java Application), you should get an SCS simulation. If you press the Simulate button ![SimulateButton](images/SCS-SimulateButton.png) you should see something more or less the same as what we saw in the previous simulation:

![7DoFArmOne](images/SCS-7DoFArmTwo.gif)

Note that in this example we reuse the `RobotArmOne`. Here is the new set of classes you should in this project:

1. `RobotArmTwoOptimizationSettings.java` contains all of the relevant parameters for configuring the optimzation solver.
2. `RobotArmTwoController.java` defines a feedback controller similar to the previous example, but this time using controller core.

Alright so the first thing to note is the `controllerCoreMode` that is defined inside the `RobotArmTwoSimulation` class. It allows to switch between three distinct control framework provided by the WBCC, that are:

1. **Inverse Dynamics**: A variety of objectives that the robot is to achieve can be requested: a desired acceleration of a joint or an end-effector, a desired rate of change of momentum, a rigid-body which is to be used for supporting the body weight. A QP solver is shaped to reconcile these objectives and to output the 'optimal' joint accelerations and external wrenches which in turn can be consumed by an inverse dynamics calculator that converts these into desired joint effort. This is the framework that we use on the humanoid robots: Atlas and Valkyrie.
2. **Inverse Kinematics**: A fewer number of objectives can be requested such as: joint desired velocity, end-effector desired velocity, and desired momentum. In a similar manner as with the Inverse Dynamics, a QP solver is shaped to reconcile these objectives and output desired joint velocities. An integrator is also available, which in turn provides from the desired joint velocities, the desired joint positions. We use this framework in our whole-body inverse kinematics solver and our whole-body trajectory planner.
3. **Virtual Model Control**: This control mode is the generalization of the "Jacobian transpose" control approach. With this mode, joint desired torques, desired end-effector virtual forces/torques, desired rate of change of momentum, and rigid-body which is to be used for supporting the body weight can be formulated as objectives. A QP solver is used to optimize the ground force distribution among the supporting bodies and outputs desired joint effort. We use this control framework in our locomotion controller for quadrupedal robots.

In addition to providing these control frameworks, the IHMC Whole-Body Controller Core also comes with a set of feedback controllers that are available independently from the active control mode. It provides PID controllers for controlling the robot joints directly using `JointspaceFeedbackController`, or the robot end-effector in taskspace using `OrientationFeedbackController`/`PointFeedbackController`/`SpatialFeedbackController`, and finally it also allows for controlling the robot center of mass using `CenterOfMassFeedBackController`.

Finally, the WBCC also creates tons of `YoVariable`s that are available via the Simulation Construction Set GUI. this allows for instance to monitor the tracking of each individual objective and control that every stage inside the controller core is behaving as expected.

In this example, the robot is controlled by using a `JointspaceFeedbackCommand` that triggers a set of `JointspaceFeedbackController`s.

In SCS, you can monitor for instance the trakcing of the elbow pitch joint. For this, add a new graph and then search for the elbow pitch desired position variable: `q_d_elbowPitch` and drag it to the new graph. Let's do the same with the variable `q_elbowPitch` that represent the current joint position. The same variables are available for monitoring the joint velocity tracking: `qd_d_elbowPitch` and `qd_elbowPitch`.

Feel free to look around both in the code and in the Simulation Construction Set GUI. When you are ready, let's go on with the next step that introduces how to achieve an objective in taskspace [Step 5](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/Step-5-Using-the-IHMC-whole-body-controller-core-to-control-the-robot-arm-in-taskspace).


