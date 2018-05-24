This is the final example for this tutorial. The example is implemented in the project `robot-walker-four` which you should now be able to figure out how to import it ;)

Once the project imported, run the `RobotWalkerFourSimulation` class to obtain the following simulation:

![RobotWalkerGif](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/SCS-RobotWalkerFour.gif)

To make the robot to start walking, search for the variable `walk` in the Simulation Construction Set GUI and set it to 1.

Compared to the previous examples, here's the main new features used in this example:

1. The state machine framework using `StateMachine`. This framework allows to manage multiple sub-controllers, these are in this example: one for standing, one for transferring the robot weight from one leg to the other, and one for swing the leg. Using transition conditions, the state machine switches automatically from one controller to the next.
2. The geometry framework based on `ReferenceFrame`. This is simple but powerful geometry tool. It allows to define reference frames, as we saw before one has its origin attached to the center of mass of the robot, and using these it becomes very easy to define for instance a 3D point which coordinates are expressed in a given reference frame using `FramePoint3D`. The coordinates of this point can then be easily transformed such that the same point is expressed in a different frame changed using `FramePoint3D.changeFrame(ReferenceFrame)`.
3. We use the command `PlaneContactStateCommand` to control which foot is to be used for supporting the robot weight.
4. `CenterOfMassFeedbackControlCommand` to control the robot center of mass position.

This walking controller is obviously far from being either natural looking, dynamic, nor robust, but it its implementation is very simple and should be a good starting point for making a better one!

You have reached the end of this tutorial, thank you for having reached that far!!

If you liked  the IHMC Whole Body Controller Core we recommend looking at the [Next Steps](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/What's-next%3F-Making-a-project-from-scratch-and-depending-on-IHMC-software).

The IHMC Robotics Team