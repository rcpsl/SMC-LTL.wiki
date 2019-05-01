## Overview
The multi-robot motion planner class is initialized for each planning task and takes in parameters such as the number of horizons, number of robots, workspace created for each task and the number of integrators. We now go over some of the important functions and parameters for the **MultiRobotMotionPlanner** class. 

## Solve For A Particular Horizon
This is implemented in the *solve* method and can be called as follows. Kindly refer to the 'Writing a Reach-Avoid Testcase' page to learn more about the parameters passed to this method. The variable '*solver*' here on which the solve method is called is an object of the MultiRobotMotionPlanner class.
```python
robotsTrajectory, loopIndex, counter_examples = solver.solve(
            robotsInitialState, robotsGoalState, inputConstraints, Ts, safetyLimit, dwell)
```


This then creates a SMC solver object to solve for our robot trajectories at a particular horizon. An example instantiation can be seen below
```python
solver = SMConvexSolver.SMConvexSolver(numberOfBoolVars, numOfRealVars, numOfConvIFClauses,
                                    maxNumberOfIterations=10000,
                                    verbose='OFF',
                                    profiling='false',
                                    numberOfCores=8,
                                    counterExampleStrategy='IIS',
                                    slackTolerance=1E-3)
```
Next, we add different constraints to our solver. They are as follows
1. Initial State Constraints
2. Goal State Constraints
3. Workspace Constraints
4. Dynamics Constraints
5. Input Constraints
6. Safety Constraints

On execution of the solve method for our SMC solver object, we get the robot trajectories satisfying the above mentioned constraints. 

### Workspace Constraints


