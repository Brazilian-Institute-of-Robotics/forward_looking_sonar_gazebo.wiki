How to contribute with the code
=========================================

You are welcome to contribute, but some standards were adopted when developing this code, of course following the community, and you must follow so we can keep the readibility of the code.

Revised pull request
-----------------------------------------
NEVER push directly to the master, you create a new branch, or fork, modify and make a pull request, that must be revised by someone.

You do not need to agree with the revisor, but he needs to say what points he sees a problem and notify you, you can decide whether to accept or not, no need to fight :-D.

Coding sytle
-------------------------------------------

This is an important topic, to guarantee good standards for the code, this part must be respected. On this package we have different types of language: xacro, launch, cpp, python. So we will set the guidelines for each.

- .xacro, .launch

For the xacro files we need to respect the identation, a good way to do this is using `xmllint`, the problem is that it will erase the blank lines. So first you need to install:

```console
fls@bir:~$ sudo apt install libxml2-utils
```

Than run the command you run

```console
fls@bir:~$ xmllint --format file.xacro --output output.xacro \;
```

And to run on a fold with multiple files you can do the following (**Warning This will overwrite your files**):

```console
fls@bir:~$ find . -name "*.xacro" -exec xmllint --format {} --output {} \;
```

- .cpp,.hpp,.hh,.cc

    Here we have more guidelines, and we will separate in two groups, gazebo plugin code and ros.

    - Gazebo plugin code
        For gazebo code you must follow gazebo guide lines, which are almost equal to google style.

    - ROS code
        For ROS coding we use ros guidelines, for cpp style you can check [ros cpp guidelintes](http://wiki.ros.org/CppStyleGuide), and [python guidelines](http://wiki.ros.org/PyStyleGuide). As example for cpp you can see [this code](https://github.com/ros-controls/ros_control/blob/melodic-devel/combined_robot_hw/src/combined_robot_hw.cpp).

Considering the lint, both codes we are using the same linter, that is roslint, and you can see the documentation on the following [link](http://wiki.ros.org/roslint). **Here** we **ALWAYS** insert the lint as a standard test. The line that insert the roslint test is a simple one:

But you must be shure to include all the files on the linter, as can be seen on:

```cmake
set(FOWARD_LOOKING_SONAR_GAZEBO
  ...)

roslint_cpp()

roslint_cpp(${FOWARD_LOOKIN_SONAR_GAZEBO_SRCS}
  ...)
```

And for python:
```cmake
roslint_python(
    ...)
```

Test
-------------------------------------------

The idea of the tests is to help you and other develppers when inserting modifications on the conde. For example lets suppose that the navigation uses an algorithm based on the control law, and it is modified, the best and easiest way, to check that everything is the way it should be is using tests.

Considering this idea, all packages should have tests, integration, unitary or both. For each new function a test should be added.

**HAVE FUN TESTING**

How to contribute with the wiki
-------------------------------------------

Here we can not do pull request, so first clone the wiki repository:

```console
fls@bir:~$ git clone git@github.com:Brazilian-Institute-of-Robotics/git@github.com:Brazilian-Institute-of-Robotics/forward_looking_sonar_gazebo.wiki.git
```

create your branch

```
fls@bir:~$ git checkout -b my_branch
```
And let **someone else** revise and merge your branch.