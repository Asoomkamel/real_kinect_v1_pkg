# real_kinect_v1_pkg: ROS2 Driver and Depth-to-LaserScan for Kinect V1

## Description
This repository provides a comprehensive ROS2 package for integrating the Microsoft Kinect V1 sensor, enabling both raw sensor data acquisition and the conversion of depth images into laser scan messages. Designed to operate within a Dockerized ROS2 Humble environment on Ubuntu 22.04, this project addresses the compatibility challenges of using older hardware with modern ROS distributions. It includes a dedicated Kinect V1 driver and a utility for depth image to laser scan conversion, both configured with appropriate namespacing for seamless integration into larger robotic systems.

## Result Video
Below is a demonstration of the package in action:

[![Watch the Result Video](https://img.shields.io/badge/Watch-Result%20Video-blue?style=for-the-badge&logo=google-drive)](https://drive.google.com/file/d/1ae4sp9A2-NM-ruzdGP2zZZUdogGowLQG/view?usp=drivesdk)

## Features
-   **Kinect V1 ROS2 Driver (`kinect_ros2`)**: Publishes RGB, depth, and point cloud data from the Kinect V1 sensor.
-   **Depth Image to Laser Scan Converter (`depthimage_to_laserscan`)**: Transforms depth camera data into `sensor_msgs/msg/LaserScan` messages, suitable for navigation and mapping algorithms.
-   **ROS2 Humble Compatibility**: Developed and tested for ROS2 Humble on Ubuntu 22.04, typically within a Docker container.
-   **Namespacing**: All nodes and topics are configured with appropriate namespaces to prevent conflicts and enhance modularity in complex ROS graphs.
-   **Configuration Files**: Includes YAML files for camera calibration and parameter tuning.

## Project Structure
```
real_kinect_v1_pkg/
├── depthimage_to_laserscan/  # ROS2 package for depth image to laser scan conversion
│   ├── cfg/                  # Configuration files (e.g., param.yaml)
│   ├── include/              # Header files
│   ├── launch/               # Launch files for the converter
│   ├── src/                  # Source files (C++)
│   └── package.xml           # Package manifest
└── kinect_ros2/              # ROS2 driver package for Kinect V1
    ├── cfg/                  # Calibration files (e.g., calibration_depth.yaml)
    ├── include/              # Header files
    ├── launch/               # Launch files for the Kinect driver
    ├── rviz/                 # RViz configuration files
    ├── src/                  # Source files (C++)
    └── package.xml           # Package manifest
```

## Prerequisites
-   **Docker**: For running the ROS2 Humble environment on Ubuntu 22.04.
-   **ROS2 Humble**: The robotic operating system distribution.
-   **Ubuntu 22.04**: The base operating system for the Docker container.
-   **Kinect V1 Sensor**: The physical sensor hardware.

## Installation and Setup

### 1. Clone the Repository
First, clone this repository into your ROS2 workspace's `src` folder:

```bash
cd ~/ros2_ws/src
git clone https://github.com/Asoomkamel/real_kinect_v1_pkg.git
cd ..
```

### 2. Docker Environment Setup (Recommended)
It is highly recommended to use a Docker container for a consistent ROS2 Humble environment. If you don't have a Dockerfile provided in this repository, you can use a standard ROS2 Humble Docker image as a base:

```bash
# Example: Pull a ROS2 Humble base image
docker pull osrf/ros:humble-desktop

# Example: Run a Docker container (adjust volumes and network as needed)
docker run -it --rm --privileged \ # --privileged is often needed for USB devices like Kinect
    -v /dev/bus/usb:/dev/bus/usb \ # Mount USB devices
    -v ~/ros2_ws:/ros2_ws \ # Mount your ROS2 workspace
    --network host \ # Use host network for easier ROS2 communication
    osrf/ros:humble-desktop bash
```

Once inside the Docker container, navigate to your workspace:

```bash
source /opt/ros/humble/setup.bash
cd /ros2_ws
```

### 3. Build the ROS2 Packages
Build the packages within your ROS2 workspace:

```bash
colcon build --packages-select kinect_ros2 depthimage_to_laserscan
source install/setup.bash
```

## Usage

### 1. Launch the Kinect V1 Driver
To start the Kinect V1 driver, use the provided launch file. This will publish RGB, depth, and point cloud data.

```bash
ros2 launch kinect_ros2 showimage.launch.py
```

### 2. Launch the Depth Image to Laser Scan Converter
To convert the depth images from the Kinect into laser scan messages, launch the `depthimage_to_laserscan` node. This launch file is configured to use namespacing.

```bash
ros2 launch depthimage_to_laserscan depthimage_to_laserscan-launch.py
```

### 3. Verify Topics and Nodes
You can verify that the nodes are running and publishing topics using the following commands:

```bash
ros2 node list
ros2 topic list
```

Expected topics might include:
-   `/kinect/depth/image_raw`
-   `/kinect/rgb/image_raw`
-   `/kinect/depth/points`
-   `/kinect/scan` (from `depthimage_to_laserscan`)

### 4. Visualization (Optional)
To visualize the data, you can use RViz. An example RViz configuration might be available in `kinect_ros2/rviz/pointcloud.rviz`.

```bash
rviz2 -d src/real_kinect_v1_pkg/kinect_ros2/rviz/pointcloud.rviz
```

## Configuration
-   **Kinect Calibration**: The `kinect_ros2/cfg/` directory contains `calibration_depth.yaml` and `calibration_rgb.yaml` for camera calibration. Ensure these are correctly configured for your specific Kinect sensor.
-   **Laser Scan Parameters**: The `depthimage_to_laserscan/cfg/param.yaml` file allows tuning parameters for the depth-to-laser-scan conversion, such as scan range, angle, and intensity.

## Namespacing
Both `kinect_ros2` and `depthimage_to_laserscan` packages are designed with namespacing in mind. This allows multiple instances of similar hardware or processing pipelines to coexist in the same ROS graph without topic or node name collisions. When launching, ensure your launch files correctly apply the desired namespaces.

## Troubleshooting
-   **USB Permissions**: If the Kinect V1 is not detected, ensure your Docker container has proper USB device access (`--privileged -v /dev/bus/usb:/dev/bus/usb`). You might also need to add your user to the `plugdev` group on your host system (`sudo usermod -aG plugdev $USER`).
-   **ROS2 Environment**: Always source your ROS2 environment and workspace setup files before building or running nodes.
-   **Empty Launch/Config Files**: If you encounter issues with empty launch or config files, please ensure they are properly populated with the necessary ROS2 configurations. The provided structure assumes these files will contain valid ROS2 launch instructions and parameters.

## Contributing
Feel free to fork the repository, make improvements, and submit pull requests. For major changes, please open an issue first to discuss what you would like to change.

## Contact

- **Mutasim Alkamil**
- [LinkedIn](https://www.linkedin.com/in/mutasim-al-kamil-40a299318)
- Email: asoomkamel193@gmail.com
- [GitHub](https://github.com/Asoomkamel)

## License
This project is open-sourced under the [MIT License](LICENSE).
