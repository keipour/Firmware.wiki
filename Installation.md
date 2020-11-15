# Installation Instructions

_The instructions assume that you already have Ubuntu 18.04 with ROS Melodic and Gazebo working on your system. I have made it work with other systems as well (including Mac OS), but have not tested these specific instructions yet._

Make a workspace directory:

```
mkdir -p catkin_ws/src
cd catkin_ws/src
```

Now clone the custom firmware repo into the current directory:

```
git clone --branch tilt-hex-v1.0.0-wind https://github.com/keipour/Firmware.git
git submodule init
git submodule update --init --recursive
```

Go to the [custom SITL Gazebo](https://github.com/keipour/sitl_gazebo/tree/tilt_hex) and copy the `grass_plane` and `hexa_x_tilt` directories from the `models` folder in the repo to your cloned local `Firmware/Tools/sitl_gazebo/models` folder. Additionally, copy the `grass.world` and `hexa_x_tilt.world` files from the `worlds` folder on the repo to your cloned local `Firmware/Tools/sitl_gazebo/worlds` folder.

Run the following commands to install the necessary packages and apply the required changes:

```
sudo usermod -a -G dialout $USER
sudo apt-get remove modemmanager -y
sudo apt install gstreamer1.0-plugins-bad gstreamer1.0-libav -y
```

Now running the following command should complile the firmware and run the simulator:

```
make px4_sitl gazebo_hexa_x_tilt
```

Additionally, please install QGroundControl if you havent yet:

```
wget -P $HOME https://s3-us-west-2.amazonaws.com/qgroundcontrol/latest/QGroundControl.AppImage
chmod +x $HOME/QGroundControl.AppImage
```

To run QGroundControl you can go to your home directory (or just open a new terminal) and run this command:

```
./QGroundControl.AppImage
```