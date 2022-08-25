The AIMotionLab's hardware architecture consists of 3 main compontents that are required if you with to use the `aimotion-fleet1tenth` platform.
## OptiTrack motion capture system
The OptiTrack system is required for the localization of the F1TENTH vehicles. The high precision motion capture cameras are connected to the OptiTrack server PC which is responsible for broadcasting the position of the tracked vehicles' position over the local network.
## Command PC:
The computer running the `aimotion-fleet1tenth` package. Since the package is built around ROS noetic, Ubuntu 20.04 OS is needed.
## F1TENTH vehicle(s)
F1TENTH is a 1/10 scale autonomous vehicle developed and maintained by the F1TENTH
community. It is an open-source platform to aid autonomous systems research and
education. To use `aimotion-fleet1tenth` fully built and configured F1TENTH vehicles with Ubuntu 20.04 and ROS noetic installed are necessary. Build documentation is available [here](https://f1tenth.org/build.html).
> Note: The official F1TENTH Driver Stack is not required, since the `aimotion-fleet1tenth` package will install it's own onboard software.