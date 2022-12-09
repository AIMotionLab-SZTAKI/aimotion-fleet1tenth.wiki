The `aimotion-fleet1tenth` package is equipped with a powerful simulator tool that can be used to test control algorithms and different motion scenarios before the real hardware implementation.

## Vehicle model
The simulation environment of the package uses a dynamic single track model extended with linear tire model and a drivetrain model to describe the motion of the F1TENTH vehicle:

<img align="center" src="https://user-images.githubusercontent.com/65981382/203742074-1b82b5b4-fdec-421d-a663-1028efae195b.png" width="400" />


<img align="center" src="https://user-images.githubusercontent.com/65981382/203742171-12722ccf-3b18-4f6a-aad0-1a67d84f718f.png" width="500" />

This model has been developed specifically for the F1TENTH vehicle platform to give a precise representation. The model parameters are:
<p align="center">
  <img  src="https://user-images.githubusercontent.com/65981382/203745719-36358b0d-df0d-455a-9dae-dc325a7345de.png">
</p>

The identification procedures necessary to obtain this model are outlined in the corresponding thesis. For simulation only usage, a reference model identified at SZTAKI AIMotionLab is provided in the configuration files, under `default_vehicle_model`.
## Configuration
In order to use the simulator, a configuration file is required. By default, the simlator looks for a simulation.yaml file inside the fleet1tenth/scripts/config directory, but users can override this location from Python scripts. A minimal example of this file provided as a starting point:
```
# ROS network configuration data
ROS_MASTER_URI: http://192.168.1.77:11311 # ROS master PC IP asress
ROS_IP: 192.168.1.13 # IP adress of the current PC running fleet1tenth and the simulator

# system frequency used by the control angorithms & state estimators ...
FREQUENCY: 40.0 # [Hz]

# dynamic single track vehicle model parameters
vehicles: # list all vehicles that you want to use in the simulaton
  AI_car_01:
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
    # If no custom paramters are provided the default_vehicle_model will be used!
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
In oder to launch the motion scenario in the simulator, use the `--sim` argument when launching the Python script.
```
$ python3 the_scenario_to_launch.py --sim
```
This will start, the control nodes of the F1TENTH vehicles. However, instead of the actuator interfaces, the control inputs are sent to a simulator node, that uses the 4<sup>th</sup> order Runge-Kutta method and the introduced vehicle model to calculate the updated vehicle states. These states are then published in the corresponding ROS topic for the motion controller and the state logger modules.

After starting the script, the simulator executes the given motion scenario. Note, that the simulation may need several seconds to complete, and no visual feedback is provided during the execution. After the execution was successful a GUI window opens: here a visualization is shown of the simulation, and the collected data can be easily exported for furhter processing.

<p align="center">
  <img width="500px" src="https://user-images.githubusercontent.com/65981382/203757382-2c6e85cc-7e3e-45cf-beeb-d495689cd2f5.png">
</p>