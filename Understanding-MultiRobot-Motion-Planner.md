## Overview
The multi-robot motion planner class is initialized for each planning task and takes in parameters such as the number of horizons, number of robots, workspace created for each task and the number of integrators. We now go over some of the important functions and parameters for the **MultiRobotMotionPlanner** class. 

## Solve For A Particular Horizon
This is implemented in the **solve** method and can be called as follows. Kindly refer to the [Writing a Reach Avoid Testcase](https://github.com/rcpsl/Multirobot-Motion-Planner/wiki/Writing-a-Reach-Avoid-Testcase) page to learn more about the parameters passed to this method. The variable '*solver*' here on which the solve method is called is an object of the MultiRobotMotionPlanner class.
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

On execution of the solve method for our SMC solver object, we get the robot trajectories and velocities satisfying the above mentioned constraints. 

## Workspace Constraints
This is implemented in the function named: **__addWorkspaceConstraints**. Workspace constraints are added for each robot, at each horizon and at each region. In a scenario where we do not have the workspace split into regions, the workspace constraints are for the robots to stay within the entire workspace ie. minimum and maximum of x and y coordinates. 

In all other scenarios, the constraints are added as per the following rules
* Rule 1: The robot cannot visit an obstacle region
```python
if regions[regionIndex]['isObstacle']:
                            solver.addBoolConstraint(SMConvexSolver.NOT(solver.convIFClauses[regionsCosntraintsIndex]))
```

* Rule 2: The robot can only move to adjacent regions at the next time instant. ie. If the robot is at region i at time k, then at time k+1, the robot can be at adj_1, adj_2, .. where adj_k are the adjacent regions of i. 
```python
adjacents = regions[regionIndex]['adjacents']
nextRegionsCosntraintsIndex = [robots[robotIndex][horizonIndex + 1]['regionsConstriantIndex'][i] for i in adjacents]
antecedent = solver.convIFClauses[regionsCosntraintsIndex]
consequent = [solver.convIFClauses[i] for i in nextRegionsCosntraintsIndex]
solver.addBoolConstraint(SMConvexSolver.IMPLIES(antecedent, SMConvexSolver.OR(*consequent)))                           
```

* Rule 3: The robot can be only at one region at any time. ie. Summation of the variables for the robot being at each region at a specific time-step k should be 1.
```python
solver.addBoolConstraint(sum([SMConvexSolver.BoolVar2Int(solver.convIFClauses[i]) for i in robots[robotIndex][horizonIndex]['regionsConstriantIndex']]) == 1)
```


