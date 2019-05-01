## Dependencies Setup

This tool is written in Python 2.7. The following dependencies need to be installed before running the planner.

 - [Python 2.7](https://www.python.org/download/releases/2.7/). Last tested on version '2.7.12'.
 - [CPLEX Optimizer](https://www.ibm.com/analytics/cplex-optimizer) is an optimization package. Setup instructions can be found [here](https://www.ibm.com/support/knowledgecenter/SSSA5P_12.7.0/ilog.odms.cplex.help/CPLEX/GettingStarted/topics/set_up/Python_setup.html) and python tutorial [here](https://www.ibm.com/support/knowledgecenter/SSSA5P_12.6.3/ilog.odms.cplex.help/CPLEX/GettingStarted/topics/tutorials/Python/Python_synopsis.html). The version last tested was '12.8.0.0'.
 - [Z3](https://github.com/Z3Prover/z3) is a theorem prover from Microsoft Research. It can be installed by following [this](https://pypi.org/project/z3-solver/) link. Last tested on version '4.8.0.0.post1'.
 
## Package Installation

Once we install the above dependencies, run the following command to clone the repository. 

```
git clone https://github.com/rcpsl/Multirobot-Motion-Planner.git
cd Multirobot-Motion-Planner
```

## Understanding the package contents

Once we clone the package, we see the following folders and scripts.
- solver : This folder contains the SMConvexSolver file.
- MultiRobotMotionPlanner.py : This file contains the MultiRobotMotionPlanner implementation. 
- TestcaseExample.py : This file contains sample testcases for reach avoid and LTL specification objective. 