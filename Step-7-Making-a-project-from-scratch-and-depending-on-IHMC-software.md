So now that we have went through a few examples that show some of the tools that the IHMC software can provide, here is some directive for creating your own project, how to make it depend on IHMC software, and what are the interesting libraries to depend on.


1. The easiest to go for creating a new project is using your OS preferred tool to create a directory with the name of your project add three files inside it: `settings.gradle`, `build.gradle`, and `gradle.properties`. Information about these can be found here: [IHMC Build Plugin](https://github.com/ihmcrobotics/ihmc-build). Feel free to also look at these files that are declared for each individual example we have been through.
2. When the directory and files have been created you can then import the directory as a Gradle project into Eclipse as we have done throughout this tutorial with the examples. Note that the convention we use for the main source file is : `src/main/java`.
3. Here is a subset of the libraries that IHMC software provides:
   - euclid-core and euclid: These are libraries for general vector math and geometry.
   - simulation-construction-set: Library containing the simulation software.
   - simulation-construction-set-tools and ihmc-simulation-toolkit: These libraries provide extra tools for simulation. They experimental and likely to evolve in the near future.
   - ihmc-robotics-toolkit: These library contains a large variety of tools such as filters, rigid-body dynamics algorithms, linear algebra tools, etc.
   - ihmc-common-walking-control-modules: This is where the IHMC whole-body controller core the IHMC walking controller live.


We have reached the end of this tutorial. Thanks for having followed it,

The IHMC Robotics team
