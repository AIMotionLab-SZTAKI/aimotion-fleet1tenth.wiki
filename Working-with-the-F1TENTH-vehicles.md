## Vehicle startup
1. Connect the two plugs of the battery: 

![XT90](https://user-images.githubusercontent.com/65981382/186635128-933b7873-b68a-49c7-8efd-b9d006eea209.png)
![balancer](https://user-images.githubusercontent.com/65981382/186635180-532c393a-b6ee-42e9-b603-ab5b5370fccc.png)

2. Turn on the vehicle with the switch located on the power board:

![switch](https://user-images.githubusercontent.com/65981382/186635245-3c1335e9-0a79-4d74-ab74-2372d65a101a.png)

The red LED will light up. The onboard computer of the vehicle should connect to the same network that the OptiTrack server and the control PC uses. Help for the configuration is available [here](https://f1tenth.org/build.html).

## Add a vehicle to the fleet
To manage the vehicle via the `aimotion-fleet1tenth` package, it needs to be added to the fleet. The following steps describe how to add a new car to the fleet.
1. Place OptiTrack markers on the vehicle in a unique configuration.

2. Define a RigidBody from these markers in the Motive software running on the OptiTrack server PC. Make sure that the name of the defined RigidBody is a valid ROS name because it will be used later as the unique identifier of the vehicle.

3. Update the `configuration.yaml` file inside the `aimotion-fleet1tenth/fleet1tenth/scripts/config` folder. A commented example is given as a reference.
```
vehicles: # list all the fleet vehicles
  car_01:  # car_id: This name must match the corresponding RigidBody name in Motive
    # SSH connection 
    IP_ADDRESS: 192.168.1.49 # IP address of the car for SSH connection IMPORTANT: If changed the env.sh file on the vehicle must be adjusted accordingly (this can be done by reinstalling the onboard stack with the vehicle_install_stack.py script)
    USERNAME: "car_01" # SSH connection username
    PASSWORD: "987654" # SSH connection password

    MOCAP_SOURCE: "external" # OPTIONS -> "onboard_optitrack": runs the ROS node responsible for recieving the pose data on the vehicle
                             #         -> "external": an external ROS node, running on a different computer is responsible for recieving pose data from mocap
```
4. Install the onboard software stack as described in [[Software installation and setup instructions]].

