![Flow Chart](https://github.com/BrunoKM/integrated_design_project/blob/master/design_files/flowwy_chart.png)

## Software components overview:
The software for executing the task will be split between the following files:

### execute_task.cpp
The file containing the **main** function. Here, the overall strategy for the execution sequence is laid out by interacting with the high level interface of the **Robot** class.

### Robot.cpp
Defines the class **Robot** which holds several parameters for the robot such as position, basket composition, e.t.c. , and defines high-level methods to provide an interface for executing general tasks such as moving from A to B, or dropping off eggs.

* 
