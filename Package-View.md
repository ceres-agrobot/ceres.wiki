## Why we need a package structure?
CERES is conceived as a complex robotic system whose development requires a well-defined ROS 2 software architecture. To ensure scalability and maintainability, the system must be organized into coherent and decoupled packages, each one with a specific responsibility. This architectural view introduces the main ROS 2 packages of CERES and explains how they interact with one another. It serves as the starting pint for understanding the internal software organization of the project and the design principles that guide its evolution.

![](https://github.com/ceres-agrobot/ceres/blob/main/ceres/public/img/CERES_PD.png)

The CERES software architecture is organized into specialized ROS 2 packages, each one designed to encapsulate a clear responsibility within the system. This modular decomposition improves maintainability, reduces coupling, and supports the scalable evolution of the platform across simulation, hardware integration, autonomy, and external system interaction.

## What is the responsibility of each package?

### 1. ceres package

The root package of the CERES project. It provides the global identity of the system and may serve as the top-level entry point for documentation, shared configuration references, and overall project organization.

### 2. ceres_bring_up package

Responsible for system startup and orchestration. This package contains launch files, initialization sequences, parameter loading, and startup configurations required to bring the robot into operation in different environments, such as real hardware, simulation, or development mode.

### 3. ceres_interfaces package

Defines the custom ROS 2 communication contracts used across the system. This package contains message, service, and action definitions that enable standardized and decoupled communication between CERES modules.

### 4. ceres_sensors package

Provides drivers, wrappers, and acquisition nodes for the robot’s sensor suite. Its role is to interface directly with devices such as IMUs, cameras, LiDARs, GPS modules, and other onboard sensors, while publishing normalized sensor data to the rest of the system.

### 5. ceres_perception package

Implements the perception layer of the robot. This package processes raw sensor data in order to extract meaningful environmental information, such as detected objects, terrain features, obstacles, semantic cues, or scene understanding outputs.

### 6. ceres_hardware package

Acts as the hardware abstraction layer between ROS 2 and the embedded or electromechanical subsystems of the robot. It is responsible for integrating actuators, motor drivers, embedded controllers, and low-level communication interfaces with the higher-level software architecture.

### 7. ceres_description package

Contains the robot’s structural and visual description. This package includes URDF/Xacro models, meshes, material definitions, joint structures, and other assets required for visualization, simulation, and motion planning.

### 8. ceres_estimation package

Implements the state estimation layer of the robot. Its purpose is to fuse data from multiple sources in order to estimate internal states such as pose, velocity, orientation, joint states, and other variables required for control and autonomy.

### 9. ceres_control package

Implements the control layer of the robot. This package is responsible for generating actuator-level or subsystem-level commands from desired references, estimated states, and mission objectives, supporting stable and coordinated robot behavior.

### 10. ceres_localization package

Provides the robot’s spatial positioning capabilities within a local or global frame. This package may be used to determine where the robot is in the environment, either through absolute references, relative motion estimation, or integration with external localization sources.

### 11. ceres_moveit_config package

Contains the MoveIt configuration files required for motion planning and kinematic integration. This package usually includes planning pipelines, controller configurations, kinematic solvers, semantic robot descriptions, and RViz setups associated with MoveIt.

### 12. ceres_kinematics package

Implements the mathematical models related to robot motion. This package contains forward kinematics, inverse kinematics, Jacobian-based methods, frame transformations, and other kinematic utilities required by planning and control modules.

### 13. ceres_sim_gz package

Provides the simulation environment integration for CERES using Gazebo Sim. This package includes simulation launch files, bridges, plugins, world files, and interfaces required to test the robot in a virtual environment.

### 14. ceres_gui package

Implements the human–machine interface of the system. This package provides graphical tools for monitoring, commanding, visualizing robot status, and supporting local operator interaction during development, testing, and operation.

### 15. ceres_diagnostics package

Monitors the health and operational status of the robot. Its responsibility is to detect faults, evaluate subsystem conditions, report warnings or errors, and support maintenance and debugging processes.

### 16. ceres_slam package

Implements simultaneous localization and mapping capabilities. This package is responsible for constructing and updating maps of the environment while estimating the robot’s motion within those maps.

### 17. ceres_safety package

Encapsulates the safety logic of the platform. It enforces operational constraints, validates commands, detects hazardous conditions, and defines protective responses such as emergency stop behaviors, motion inhibition, or degraded operation modes.

### 18. ceres_missions package

Implements the high-level task and mission logic of the robot. This package coordinates sequences of behaviors, objectives, and operational states required for the execution of complete autonomous or semi-autonomous missions.

### 19. ceres_api package

Provides the external software interface of the CERES platform. This package exposes APIs, service bridges, or integration endpoints that allow communication with external applications such as mobile apps, remote dashboards, backend services, or cloud infrastructure.