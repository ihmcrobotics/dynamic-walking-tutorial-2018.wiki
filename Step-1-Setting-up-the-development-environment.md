## Operating Systems
This setup was tested with
* Ubuntu 16.04
* Windows 10

## Install Java
If Java is already installed on your machine make sure it is at least Java 8 (we have not tested this tutorial with other versions of Java). If you need to install Java, download it here: [Java 8 Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

## Install Eclipse
Everything will be done using Eclipse for both the IDE and the Git UI.
Download Eclipse here: [Eclipse Download](https://eclipse.org/downloads/). When the eclipse installer window pops up, make sure to pick "Eclipse IDE for Java Developers".

Close the "Welcome" tab. Feel free to close the "Task List" and the "Outline" views to clear some space.

## Setting up Git
In the top right corner, click on the "Open Perspective" button:

![OpenPerspectiveSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-OpenPerspective.png)

Select Git. The layout changes and includes new view such as "Git Repositories". Let's clone this repository. First, get the clone link and copy it: https://github.com/ihmcrobotics/dynamic-walking-2018.git
In Eclipse, select "Clone a Git repository", a pop-up window should show up with the address to the repo already populated:

![ClonePopupSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ClonePopup1.png)

In the third steps of this process, make sure the repo is cloned at the desired location. The repo can be cloned inside the eclipse workspace directory.

![ClonePopupSnapshot2](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ClonePopup2.png)

Your Git Repositories view should look like this:

![GitRepositoriesViewSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-GitRepositoriesView1.png)

## Import the mobile simulation project
Now it's time to go back to the Java perspective, in the top right corner click on the button: ![JavaPerspectiveButtonSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-JavaPerspectiveButton.png).

Now let's import the first simulation to get to know the Simulation Construction Set.
Let's do: File > Import...
In the new window, select "existing Gradle Project":

![ImportPopupSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ImportPopup1.png)

In the following steps, for the "Project root directory" select the Browse option and find the "mobile-simulation" folder inside dynamic-walking-2018:

![ImportPopupSnapshot2](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ImportPopup2.png)

Click OK and then Finish. We use Gradle to manage our dependencies, meaning that it'll find and download the Jars required for the project and then set it up. At the bottom right corner of the IDE, you can see that in the background Gradle is setting up the project. Once the progression bar is gone, your "Package Explorer" view should now look like this:

![PackageExplorerSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-PackageExplorer1.png)