The next example simulation we're going to experiment with introduces how to do basic feedback control in SCS. We're going to demonstrate this using a simple robotic arm model.

First, we'll need to import the `robot-arm-one` project in to our Eclipse workspace. This project is in the git repository that we already cloned. So we'll be importing it much in the same way that we imported the `mobile-simulation` project.

File > Import... In the new window, select "existing Gradle Project":

![ImportPopupSnapshot1](images/Eclipse-ImportPopup1.png)

Then, for the "Project root directory" select the Browse option and find the "robot-arm-one" folder inside dynamic-walking-2018:

![ImportPopupSnapshot3](images/Eclipse-ImportPopup3.png)

After the import process complete you should have one new project in your Package Explorer: `robot-arm-one` It contains the "meat" of the example. There are four Java files here:

1. `RobotArmOne.java`, which declares the `RobotArmOne` class. This class represents the physical model of the robot in a format which our feedback control and simulation APIs will consume.
2. `RobotArmOneController.java`, which declares the feedback controller for the robot arm. In this example we are doing Proportional-Derivative control on each joint separately. We demonstrate this by embedding a few sine wave generators in the controller to make the end effector follow a trajectory.
3. `RobotArmOneSimulation.java`, which declares the simulation entrypoint. This sets up an SCS instance to simulate the `RobotArmOne` model with the `RobotArmOneController` set up for feedback control.
4. `SevenDoFArmParameters.java`, which defines several physical parameters for the robot arm model, such as mass properties and information about the kinematics of the arm.

Spend a few moments going over these classes. We can run the simulation as is. Similarly to how we ran the Mobile simulation, open the `RobotArmOneSimulation` class and right-click in the code editor, then go down to Run As > Java Application:

![RunAs2](images/Eclipse-RunAs2.png)

Similar to the Mobile example, SCS should launch and after a moment you should be presented with the simulation GUI. If you press the Simulate button  
![SimulateButton](images/SCS-SimulateButton.png),  
you should see something similar to this:

![7DoFArm1](images/SCS-7DoFArmOne.gif)

You may now play with some of the parameters. For example lets examine how to change the controller gain for the shoulder yaw joint. Click `New Graph` to create a graph in which we can plot the desired and actual should yaw joint angle. Now, look for the variables `desiredPositionShoulderYaw` and `q_shoulderYaw` and drag them to the new plot. They both should describe a sine wave with the joint angle following the desired value closely. Now, look for the variable `kpShoulderYaw` and reduce it by a factor of `10`. You should see the tracking get worse as you decrease the gain. You can also change the value of `kdShoulderYaw`

![PDTracking](images/SCS-7DoFArmOne_Tracking.png)