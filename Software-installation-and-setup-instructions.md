# Installation
## Command PC setup
The first step is to install Ubuntu 20.04 and ROS noetic on the computer. For help check out:
- [Ubuntu 20.04 installation](https://releases.ubuntu.com/20.04/)
- [ROS noetic installation](http://wiki.ros.org/noetic/Installation)

Install `aimotion-fleet1tenth` by clone the repository from GitHub:
```
$ git clone https://github.com/AIMotionLab-SZTAKI/aimotion-fleet1tenth.git
```
The next step is to setup the ROS workspace
```
$ cd aimotion-fleet1tenth
$ source setup_workspace.sh
```
This script also modifies the `.bashrc` file to source the ROS workspace at every startup.
## OptiTrack server PC setup
Install the Motive software to the server PC. The software is available [here](https://optitrack.com/support/downloads/motive.html)

## Vehicle onboard setup
The `fleet1tenthpy` package takes care of the F1TENTH onboard software installation. Run the installer script
```
$ python3 vehicle_install_stack.py
```
This command will open a chooser dialog from which developers can select which vehicles they want to install the onboard stack to.
> Note: The chooser collects the available vehicles form the `configuration.yaml` files. Make sure to add a new vehicle to this configuration before trying to call the installer.

> Note: The package does not check if the onboard software stack is up to date. Make sure to call the installer function if the code has been modified.
# Setup fleet configuration
After successful installation `fleet1tenth` needs to be configured with the current setup. Create a `configuration.yaml` file inside the `aimotion-fleet1tenth/fleet1tenth/scripts/config` directory. This config file will be read by the framework at each startup. A commented example is given to outline the required parameters.
```
# ROS configuration data
ROS_MASTER_URI: 192.168.1.77 # IP adress of the computer running roscore
                             # change if you want roscore running on an external computer otherwise same as ROS_IP
                             # if changed the onboard stack of the vehicles must be reinstalled

ROS_IP: 192.168.1.77 # IP address of the command PC
                             

# OptiTrack server IP for mocap position data
OPTITRACK_SERVER_IP: 192.168.1.141

# System frequency: frequency of the controllers/state observers on the vehicle
FREQUENCY: 25.0 # [Hz]

vehicles: # list all the fleet vehicles
    ...
```
To add vehicles to the configuration file check [[Working with the F1TENTH vehicles]]