In this section, we cover step by step instructions to understand the sample reach-avoid testcase (*motionPlanning_test1*) and to write new ones. We initially set some of the parameters such as number of robots, safety limit, maximum horizons to run, number of integrators to name a few. Every testcase has an associated workspace. This can be configured as follows

### How to define a workspace
The entire map is divided in to regions which are either free-space or obstacles. In this example, we have a total of 9 regions (0-8 for python). They are defined by their x and y positions.  A sample map indexing for 9 regions is as follows
```
2 5 8
1 4 7
0 3 6
```
The obstacle regions are defined using an array of booleans as follows using the variable *obstacleRegions*
```python
obstacleRegions = [True,False,True,False,False,False,True,False,True]
```
We can add a region as follows (*regionCorners* variable stores the list of regions)
```python
regionCorners.append({'xmin': 0.0, 'xmax': 1.0, 'ymin': 0.0, 'ymax': 2.0}) # region 0
```
Here xmin, xmax define the width and ymin, ymax define the height of the region. Similarly we can define other regions. Next we define an adjacency list where we give the relation of each region with other 4 connected neighboring regions. The adjacency list for region 0 is given as (here *adjacents* stores the list of adjacent regions). 
```python
adjacents.append([0, 1, 3])
```
<img src="https://github.com/rcpsl/Multirobot-Motion-Planner/blob/rohit-dev/figures/reach_avoid_workspace.png" width="500" align="center"/>

All this information(adjacency, region corners, x and y limits) is stored in the variable *workspace*.

### How to define robot start and goal positions?

Once we define the workspace, we need to specify the robot start and goal positions. To specify either, we give the x and y co-ordinate along with the corresponding region index. This can be done as follows for initial state
```python
robotsInitialState.append({'x0': 0.0, 'y0': 2.5, 'region': 1})
```
and for goal state
```python
robotsGoalState.append({'xf': 4.0, 'yf': 2.5, 'region': 7})
```

In the example testcase, one robot starts at region 1 and goes to region 7, while the other starts at region 3 and moves to region 5. We also need to specify the motion constraints for each robot as follows
```python
inputConstraints.append({'uxMax': inputLimit, 'uxMin': -1 * inputLimit,
                             'uyMax': inputLimit, 'uyMin': -1 * inputLimit})   # input constraints for the first robot
```

### Running the solver

We now run our motion planner for horizons from 3 to the maximum number specified at the beginning. First we create an instance of the solver by specifying the number of horizons, number of robots, workspace and number of integrators.
```python
solver = MultiRobotMotionPlanner(horizon, numberOfRobots, workspace, numberOfIntegrators)
```

We then call the *solve* method which gives us the robot trajectory. The *solve* method will run until it finds a solution (the number of horizons bounded by the maximum value). 
```python
robotsTrajectory, loopIndex, counter_examples = solver.solve(robotsInitialState, robotsGoalState, inputConstraints, Ts, safetyLimit, dwell)
```
Once the trajectory is obtained, we plot it using the function *__animateTrajectories* in an infinite loop by passing the workspace and trajectory along with the safety limit and loop index as parameters shown below.
```python
__animateTrajectories(robotsTrajectory, loopIndex, safetyLimit, workspace)
```
Following video shows the two robots executing the above calculated trajectory.
<a href="http://www.youtube.com/watch?feature=player_embedded&v=2-dmPMineF0
" target="_blank"><img src="http://img.youtube.com/vi/2-dmPMineF0/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="500" height="500" border="10" /></a>


### Running the complete testcase
To run the testcase without arguments, run the following command in the terminal
```shell
cd Multirobot-Motion-Planner/
python TestcaseExample.py
```
TestcaseExample.py takes in the following arguments
* --mode : Choose between Reach-avoid and LTL. Default: 0 (Reach-avoid)
* --save_animation : Save the animation locally. Default: False
* --show_trajectory : Plot the trajectory of the robots. Default: False
* --animation_name : Name of the animation file. Default: animation.mp4

An example command would be

```shell
python TestcaseExample.py --save_animation True --show_trajectory True
```

The entire testcase function is as follows

```python
def motionPlanning_test1():
    # Test case parameters
    numberOfRobots          = 2
    safetyLimit             = 0.5
    dwell                   = 20
    inputLimit              = 0.5
    maxHorizon              = 1000
    Ts                      = 0.2
    numberOfIntegrators     = 2

    # Workspace parameters
    nrows                   = 3
    ncols                   = 3
    xmin                    = 0.0
    xmax                    = 5.0
    ymin                    = 0.0
    ymax                    = 5.0

    # Obstacle regions (index starts from 0)
    obstacleRegions         = [True,False,True,False,False,False,True,False,True]

    A_square                = np.array([[-1.0, 0.0],
                                        [1.0, 0.0],
                                        [0.0, -1.0],
                                        [0.0, 1.0]])

    # Region corners stores the dimension of each region in the map 
    regionCorners           = []
    # Sample map notation.
    #   2   5   8
    #   1   4   7
    #   0   3   6
    regionCorners.append({'xmin': 0.0, 'xmax': 1.0, 'ymin': 0.0, 'ymax': 2.0})      # region 0
    regionCorners.append({'xmin': 0.0, 'xmax': 1.0, 'ymin': 2.0, 'ymax': 3.0})      # region 1
    regionCorners.append({'xmin': 0.0, 'xmax': 1.0, 'ymin': 3.0, 'ymax': 5.0})      # region 2

    regionCorners.append({'xmin': 1.0, 'xmax': 3.0, 'ymin': 0.0, 'ymax': 2.0})      # region 3
    regionCorners.append({'xmin': 1.0, 'xmax': 3.0, 'ymin': 2.0, 'ymax': 3.0})      # region 4
    regionCorners.append({'xmin': 1.0, 'xmax': 3.0, 'ymin': 3.0, 'ymax': 5.0})      # region 5

    regionCorners.append({'xmin': 3.0, 'xmax': 5.0, 'ymin': 0.0, 'ymax': 2.0})      # region 6
    regionCorners.append({'xmin': 3.0, 'xmax': 5.0, 'ymin': 2.0, 'ymax': 3.0})      # region 7
    regionCorners.append({'xmin': 3.0, 'xmax': 5.0, 'ymin': 3.0, 'ymax': 5.0})      # region 8

    # Define adjacent regions 
    adjacents                = []
    adjacents.append([0, 1, 3])
    adjacents.append([1, 0, 2, 4])
    adjacents.append([2, 1, 5])
    adjacents.append([3, 0, 4, 6])
    adjacents.append([4, 1, 3, 5, 7])
    adjacents.append([5, 2, 4, 8])
    adjacents.append([6, 3, 7])
    adjacents.append([7, 4, 6, 8])
    adjacents.append([8, 5, 7])

    regions = []    
    for counter in range(0,nrows*ncols):
        b = np.array([-1 * regionCorners[counter]['xmin'], regionCorners[counter]['xmax'],
                      -1 * regionCorners[counter]['ymin'], regionCorners[counter]['ymax']])
        regions.append({'A': A_square, 'b':b, 'isObstacle': obstacleRegions[counter], 'adjacents':adjacents[counter]})

    workspace = {'xmin': xmin, 'xmax': xmax, 'ymin': ymin, 'ymax': ymax, 'regions':regions}

    # Add robot initial state ie. position
    robotsInitialState      = []
    robotsInitialState.append({'x0': 0.0, 'y0': 2.5, 'region': 1})   # first robot starts at (2.5,0)
    robotsInitialState.append({'x0': 2.0, 'y0': 0.5, 'region': 3})   # second robot starts at (0,2.5)

    # Add robot goal state ie. position
    robotsGoalState          = []
    robotsGoalState.append({'xf': 4.0, 'yf': 2.5, 'region': 7})      # first robot goal is (2.5, 5.0)
    robotsGoalState.append({'xf': 2.0, 'yf': 4.5, 'region': 5})      # second robot goal is (2.5, 5.0)

    # Add more constraints for each robot
    inputConstraints        = []
    inputConstraints.append({'uxMax': inputLimit, 'uxMin': -1 * inputLimit,
                             'uyMax': inputLimit, 'uyMin': -1 * inputLimit})   # input constraints for the first robot
    inputConstraints.append({'uxMax': inputLimit, 'uxMin': -1 * inputLimit,
                             'uyMax': inputLimit, 'uyMin': -1 * inputLimit})    # input constraints for the second robot

    if (len(adjacents) == len(regionCorners) == len(obstacleRegions) == nrows*ncols):
        pass
    else:
        print("Number of adjacent regions, region corners, obstacle regions do not match.")
        exit()

    start                   = timeit.default_timer()
    for horizon in range(3,maxHorizon):
        print '\n=============================================='
        print '         Horizon = ', horizon
        print '==============================================\n'
        solver = MultiRobotMotionPlanner(horizon, numberOfRobots, workspace, numberOfIntegrators)
        robotsTrajectory, loopIndex, counter_examples = solver.solve(
            robotsInitialState, robotsGoalState, inputConstraints, Ts, safetyLimit, dwell
        )
        if robotsTrajectory:
            break


    end = timeit.default_timer()
    time_smt = end - start
    print 'Exuection time = ', time_smt
    print 'Number of Robots = ', numberOfRobots
    print 'Safety Limit = ', safetyLimit
    print 'Trajectory length = ', len(robotsTrajectory[0]['x'])

    __animateTrajectories(robotsTrajectory, loopIndex, safetyLimit, workspace)
```

