## Vehicle startup
1. Connect the two plugs of the battery: 

![XT90](https://user-images.githubusercontent.com/65981382/186635128-933b7873-b68a-49c7-8efd-b9d006eea209.png)
![balancer](https://user-images.githubusercontent.com/65981382/186635180-532c393a-b6ee-42e9-b603-ab5b5370fccc.png)

2. Turn on the vehicle with the switch located on the power board:

![switch](https://user-images.githubusercontent.com/65981382/186635245-3c1335e9-0a79-4d74-ab74-2372d65a101a.png)

The red LED will light up. The onboard computer of the vehicle should connect to the same network that the OptiTrack server and the control PC uses. Help for the configuration is available [here](https://f1tenth.org/build.html).

## Add vehicle to fleet
To manage the vehicle via the `aimotion-fleet1tenth` package it need to be added to the fleet. The following steps describe how to add a new car to the fleet.
1. Place OptiTrack markers on the vehicle in a unique configuration.

2. Define a RigidBody from these markers in the Motive software running on the OptiTrack server PC. Make sure that the name of the defined RigidBody is a valid ROS name, as it will be used later as the unique identifier of the vehicle.

3. Update the `configuration.yaml` file inside the `aimotion-fleet1tenth/fleet1tenth/scripts/config` folder. A commented example is given as reference.
```
vehicles: # list all the fleet vehicles
  car_01:  # car_id: This name must match the corresponding RigidBody name in Motive
    # SSH connection 
    IP_ADDRESS: 192.168.1.49 # IP adress if the car for SSH connection IMPORTANT: If changed the env.sh file on the vehicle must be adjusted accordingly.
    USERNAME: "car_01" # SSH connection username
    PASSWORD: "987654" # SSH connection password
    
    STEERING_GAINS: [0.82879, 0.46146] # gains used for steering angle [radian] to servo input [1] conversion input=angle*STEERING_GAINS[0]+STEERING_GAINS[1]
    
    # Motion capture settings
    MARKER_OFFSET: 0.2225 # [m] OptiTrack RigidBody center-point from the Vehicle's CoM
    MOTION_CAPTURE: "external" # source of the motion-capture position data
                               # OPTIONS: onboard_optitrack -> launches an onboard ROS node on the vehicle that captures the broadcasted mocap data via the NatNet protocol
                                        # external -> the ROS node that captures the motion capture data is running on a separate computer of the network, not directly on the vehicle
    MOCAP_EXTERNAL_TOPIC: "/mocap_topic_name/of_AI_car_01/pose" # Specifies the topic name of the external motion capture node. This setting is only used if MOTION_CAPTURE: "external"

    # control settings
    control:
      LATERAL_CONTROL_GAINS: # List of polynomial coefficients used by the gain scheduled path tracking controller.
        k1: [] # For further information refer to the corresponding thesis
        k2: []
        k3: []
        k1_b: []
        k2_b: []
      LONGITUDINAL_CONTROL_GAINS:
        k1: []
        k2: []
     
```
4. Install the onboard software stack as described in [[Software installation and setup instructions]].

