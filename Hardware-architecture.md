The hardware architecture of AIMotionLab consists of three main components that are required by the `aimotion-fleet1tenth` framework.
## OptiTrack motion capture system
The OptiTrack system is needed for the localization of the F1TENTH vehicles. The high precision motion capture cameras are connected to the OptiTrack server PC which is responsible for broadcasting the position and the orientation of the tracked vehicles over the local network.
## Command PC:
The computer running the `aimotion-fleet1tenth` package. Since the package is built around ROS noetic, Ubuntu 20.04 OS is required.
## F1TENTH vehicle(s)
F1TENTH is a 1/10 scale autonomous vehicle developed and maintained by the F1TENTH
community. It is an open-source platform to aid autonomous systems research and
education. To use `aimotion-fleet1tenth`, fully built and configured F1TENTH vehicles with Ubuntu 20.04 and ROS noetic installed are necessary. Build documentation is available [here](https://f1tenth.org/build.html).
> Note: The official F1TENTH Driver Stack is not required, since the `aimotion-fleet1tenth` package will install it's own onboard software.

> Note: Installation and usage might be possible with ROS melodic running on the F1TENTH board, but it requires further configuration and some packages might not be supported, since melodic relies on Ubuntu 18.04 and Python 2.7.