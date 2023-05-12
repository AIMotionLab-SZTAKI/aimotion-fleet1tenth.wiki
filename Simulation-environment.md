The `aimotion-fleet1tenth` package is equipped with a simulator tool that can be used to test control algorithms and different motion scenarios before the real hardware implementation. The simulator has been designed to mirror the real vehicle operation as closely as possible. Therefore, scripts written for the real vehicles and the simulation environment are compatible with each other. On this page, first, the architecture and the configuration of the simulator are outlined, which is followed by an example to demonstrate the usage.

## Architecture and configuration
The simulator runs in an independent ROS node located in the `fleet1tenth/src/simulator directory`. It utilizes the vehicle model introduced in [[F1TENTH modeling and control]] and the 4th-order Runge-Kutta method to simulate the vehicle dynamics. In order to simulate a vehicle, the physical and empirical parameters model must be provided for the simulator.

### Configuration
The simulator and the vehicle model configuration are stored in the `configuration.yaml` file located in the `fleet1tenth/scripts/config` directory, but users can override this location at the initialization of the simulator. The configuration file has the following structure:
```
# ROS network configuration data
ROS_MASTER_URI: http://192.168.1.77:11311 # ROS master PC IP asress
ROS_IP: 192.168.1.13 # IP address of the current PC running fleet1tenth and the simulator

# system frequency used by the control aalgorithms& state estimators ...
FREQUENCY: 40.0 # [Hz]

# Dynamic single track vehicle model parameters
vehicles: # list all vehicles that you want to use in the simulatonsimulation_01:
    # An initial position and orientation is required by the simlator
    init_pose: [1, 1, 1] # [ x[m], y[m], phi[rad] ]

    control: # Control algorithm gains. Provide the feedback gains coefficients as a list.
             #If no gains are provided, default values will be used that were calculated using the default_vahicle_model
      LATERAL_CONTROL_GAINS: # Details on the control algorithms and the optimal gains can be found in the corresponding thesis.
        k1: [-0.0000,0.0002,-0.0013,0.0225]
        k2: [-0.0089,0.0691,-0.2403,0.8267]
        k3: [0.0026,-0.0667,0.4328,-0.0604]
      LATERAL_BACKWARD_GAINS:
        k1: [-0.0000,0.0002,-0.0013,0.0225]
        k2: [-0.0089,0.0691,-0.2403,0.8267]
      LONGITUDINAL_CONTROL_GAINS:
        k1: [0.0001,-0.0014,0.0908]
        k2: [-0.0025,0.0298,0.0095]

    # You can specify custom model parameters here that correspond to AI_car_01!
    # If no custom parameters are provided, the default_vehicle_model will be used!
    #m:
    #l_f:
    #l_r:
    #I_z:
    #C_m1:
    #C_m2:
    #C_m3:
    #C_f:
    #C_r:
    
  AI_car_02: # minimally required configuration data
    init_pose: [1,1,0]



default_vehicle_model: # default model of the simulator
  # physical parameters
  m: 2.923 # [kg]
  l_f: 0.163 # [m]
  l_r: 0.168 # [m]
  I_z: 0.0796 # [kg m^2]

  # drivetrain parameters
  C_m1: 61.383 # [N]
  C_m2: 3.012 # [Ns/m]
  C_m3: 0.604 # [N]

  # tire parameters
  C_f: 41.7372 # [N/rad]
  C_r: 29.4662 # [N/rad]

  delta_max: 0.5 # maximal steering angle

  d_max: 0.2 # maximal motor reference
```

## Usage
In order to simulate a motion scenario, use the `--sim` argument when launching the Python script that describes the scenario.
```
$ python3 the_scenario_to_launch.py --sim
```
After starting the script, the simulator executes the given motion scenario. Note that the simulation may need several seconds to complete, and no visual feedback is provided during the execution. After the execution has been successful, a GUI window opens: here, a visualization is shown of the simulation, and the collected data can be easily exported for further processing.

<p align="center">
  <img width="500px" src="https://user-images.githubusercontent.com/65981382/203757382-2c6e85cc-7e3e-45cf-beeb-d495689cd2f5.png">
</p>

> Note: Example scripts about the construction of motion scenarios can be found on the [[Tutorials and examples]] page of the Wiki.