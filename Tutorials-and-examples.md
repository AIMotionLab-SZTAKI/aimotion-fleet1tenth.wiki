This section of the documentation gives an overview of the basic usage of the `aimotion-fleet1tenth` package.

## Remote control of vehicles
TODO
## State-logging
TODO
## Trajectory-tracking
TODO
## Simulation studies
TODO

## Fundamentals
While the ROS ecosystem has several useful tools and advantages such as communication and networking protocols, the utilization can be cumbersome, especially if we wish to run multiple vehicles simultaneously. Therefore, an important aim of the `fleet1tenthpy` Python API of the package is to simplify the usage: instead of mulitple SSH connections and command line interfaces, the high level control tasks can be carried out from one single Python script.


## Example of remote control and logging
TODO

## Minimal example of path tracking
```
# import the fleet1tenth base class
from fleet1tenthpy import Fleet1tenth

# import example path generator for testing purposes
from fleet1tenthpy.examplepathgen import Pathgen

# initialize fleet1tenth class
# if config file path is not provided the code will search the "fleet1tenth/scripts/config" forder
# Note, that different config files are required by the simulation and the real vehicle implementation
# therefore the path needs to be updated if the user overrrides the default value
fleet1tenth=Fleet1tenth(config_file_path=None)

# The init car command creates a virtual interface to the vehicle given by the ID (here "AI_car_01")
# If you with to init multiple interfaces provide the IDs as a list: ...init_cars("car1", "car2")
fleet1tenth.fleet.init_cars("AI_car_01")

# Next, launch the onboard ROS-based stack of the selected vehicles
# Important:  - Only previously initialized vehicles can be launched!
            # -  The launch_cars function cannot be called multiple times if there are vehicles already running!
               # (Shut down the vehicles and launch again or launch all the vehicles together at the beginning!)
fleet1tenth.fleet.launch_cars("AI_car_01")

# get the car from fleet
c1=fleet1tenth.fleet.get_car_by_ID("AI_car_01")

# reference points of the trajectory to follow to follow
path_points=[[0, 0],[1, 1],[2, 2],[3, 2],[4, 1],[4.5, 0],[4, -1],[3, -2],[2, -2],[1, -1],
               [0, 0],[-1, 1],[-2, 2],[-3, 2],[-4, 1],[-4.5, 0],[-4, -2],[-3, -2],[-2, -2],[-1, -1],[0, 0]]
# desired speed profile along the path
v=1 # [m/s]

# create path with the Path class
path=Pathgen(path_points, v) # this class creates 2D arc length parameterized Splines as path 
                          # and 1D arc length parameterized Spline as speed profile (currently constant)
                          # in the format required by the onbord trajectory tracking controller
# such reference trajectories can be obtained by regular path planning methods, this class only serves an an exception 

# Send the reference trajectory and speed profile for the vehicle and wait for the execution to complete
res=c1.execute_trajectory(path.tck, path.speed_tck, (0,path.length))

# check if the execution was successful
if not res: # the execution returns with failure if the lateral or the longitudinal deviation from the path exceeds a predefined limit
    print("Failed to execute the given trajectory")

# shut down the cars at script exit
fleet1tenth.fleet.shutdown()
```