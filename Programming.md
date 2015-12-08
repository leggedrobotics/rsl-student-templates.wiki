# Programming Under Ubuntu

Follow these instructions to setup the programming environment on your computer. We'll be working with Ubuntu 14.04 LTS (Trusty Tahr) and ROS Indigo (if required).

**In general, a collection for programming tools and instructions can be found [here](https://github.com/ethz-asl/programming_guidelines/wiki).**

## Ubuntu

### Connect to IDES

Here we describe how to install software from IDES (e.g. MATLAB).
In your home folder:

`sudo apt-get install cifs-utils`
`mkdir mount_ides`

Change UBUNTU_USERNAME and ETHZ_USERNAME and execute the following command:

`sudo mount -t cifs -o 'username=ETHZ_USERNAME,uid=UBUNTU_USERNAME,gid=UBUNTU_USERNAME,domain=stud-ides.ethz.ch' '//stud-ides.ethz.ch/ETHZ_USERNAME' ~/mount_ides`

## ROS

Follow [these instructions](http://wiki.ros.org/indigo/Installation/Ubuntu) to install ROS Indigo and setup your catkin workspace.

[These tutorials](http://wiki.ros.org/ROS/Tutorials) can help to familiarize yourself with ROS. Additionally, nice and easy to understand tutorials for beginners can be found here:

* [ROS C++ Hello World (The Simplest ROS Tutorial)](http://jbohren.com/articles/roscpp-hello-world)
* [A Gentle Introduction to Catkin](http://jbohren.com/articles/gentle-catkin-intro/)
* [Building Modular ROS Packages](http://jbohren.com/articles/modular-ros-packages/)
	
## Eclipse
	
Run [this](https://github.com/ethz-asl/programming_guidelines/blob/master/eclipse-tools/install_eclipse.sh) script to install Eclipse.
	
### Code Formatting
		
Download and import the ASL C++ style sheet for Eclipse as described [here](https://github.com/ethz-asl/programming_guidelines/wiki/Code-formatter). Familiarize yourself with the [ASL coding guidelines](https://github.com/ethz-asl/programming_guidelines/wiki/Cpp-Coding-Style-Guidelines).

### Creating ROS Catkin Projects in Eclipse

Follow [these description](https://github.com/ethz-asl/programming_guidelines/wiki/Catkin-Eclipse) to setup your Catkin projects in Eclipse.

### Enable Auto-Completion with C++11

If you are using Eclipse with non-ROS projects, you can enable C++11 auto-completion as follows:

Go to `Project Properties` -> `C/C++ General` -> `Preprocessor Include Paths, Macros` -> `[Providers] tab` -> `Built-in Compiler Settings provider (toolchain dependent)`.
Click on `Workspace Settings` link which gets you to `Settings` property page, select `[Discovery]` tab and your provider again. There is `Command to get compiler specs`, add `-std=c++11` in there.

### Fixing Eclipse Menu Problem

If you experience in Eclipse that the menu lists are not visible, add the following lines to `~/.bashrc`:
`export UBUNTU_MENUPROXY=0`
