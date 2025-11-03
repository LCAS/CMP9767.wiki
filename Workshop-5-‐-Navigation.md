# Task 0 - Your own code repository

This guide outlines the steps required to set up your module repository and initialise a new **ROS 2 package** within it.

1. GitHub Repository Setup

    * **Ensure you have a GitHub account** at `https://github.com/`.
    * **Generate a new repository** from the University of Lincoln template:
        * Navigate to the module's code template: **`https://github.com/UoL-SoCS/cmp9767-ws`**.
        * Click the **'Use this template'** button.
       * Choose your account as the owner and provide a descriptive **Repository name** (e.g., `cmp9767-your-name-module`).

2. Local Setup and Cloning

    * Open your terminal and navigate to your chosen development directory (e.g., `cd ~`).
    * **Clone** your newly created repository to your local machine:

        ```bash
        # IMPORTANT: Replace 'YourUsername/your-new-repo-name.git' with your actual repository URL
        git clone [https://github.com/YourUsername/your-new-repo-name.git](https://github.com/YourUsername/your-new-repo-name.git)
        ### ```

3. Create the ROS 2 Package

    The cloned repository contains the top-level **`src`** folder, which serves as the source space for your **Colcon workspace**. You will create your new package inside this folder.

    * Navigate into the source directory of your local repository:

        ```bash
        cd your-new-repo-name/src
        ```

    * Use the `ros2 pkg create` command to generate the package skeleton. You must specify the build type (`ament_cmake` for C++ or `ament_python` for Python) and any dependencies.

        * **For a Python Package:**
            ```bash
            # Replace 'my_ros2_package' with your chosen package name
            ros2 pkg create --build-type ament_python my_ros2_package --dependencies rclpy std_msgs
            ```

4. Build and Source (Colcon)

    These steps compile your new code and make it available in your ROS 2 environment using the **Colcon** build tool.

    * Return to the root directory of your Colcon workspace:

        ```bash
        cd ..
        ```

    * **Build** the entire workspace using Colcon:

        ```bash
        colcon build
        ```

    * **Source** the setup file to register the new packages in your current terminal session:

        ```bash
        source install/setup.bash
        ```

    * *Tip:* You should ensure your main ROS 2 distribution's setup file is sourced first (e.g., `source /opt/ros/humble/setup.bash`), followed by the workspace-specific `install/setup.bash` command, for everything to work properly!

5. Any Python script you are going to write yourself needs to be put within the `my_ros2_package/my_ros2_package` folder of your ROS package (you should find here a `__init__.py` file that makes this folder a Python module), and you need to specify in the `setup.py` the name of the script you want to install and make visible.

    ```python
    # Inside setup.py
    # ...
    entry_points={
        'console_scripts': [
            # 'executable_name = package_name.module_file_name:main_function'
            'talker = my_ros2_package.my_node:main',
        ],
    },
    # ...
    ```

6. Remember to push online any changes you introduce to the local copy of your code, especially if working on a shared lab machine. You can find more information on how to use Git, [here](https://git-scm.com/docs/gittutorial).

    

# Task 1 - Start moving the robot autonomously

For this task, you are required to work in simulation for the time being.

1. Launch the simulation in the way you learnt in the previous weeks - you can check the dedicated Wiki pages if you don't remember how to do it.

2. Launch the navigation stack by invoking the following command
   
   `ros2 launch limo_navigation limo_navigation.launch.py`


3. Add a new `Map` type marker for your `local_costmap` topic, and set the `Color scheme` to `costmap`. Notice how obstacles got inflated by a safety area which is not traversable by the robot. You can read more about it [here](http://wiki.ros.org/costmap_2d).

    ![image](https://github.com/user-attachments/assets/411f1e6b-6e8d-47ca-8d13-b3eeef193d3a)


4. Try to send a robot goal by using the `2D Goal Pose` button in the top bar in Rviz. A green arrow will appear at the point where you click on your mouse, and releasing the click the new goal will be sent to the robot.

   
    ![image](https://github.com/user-attachments/assets/3f94b267-d1f7-45f2-b818-604a39ebefa7)


5. Appreciate how your robot will never traverse the inflated area.

6. Inspect the `tf_tree` (do you remember how to do it? - you may need to install the plugin first if not available) to see how it changed since the previous workshops, and inspect any new topics you may see in the console.

    ![image](https://github.com/user-attachments/assets/965d96dc-f23a-46e5-a4b3-d81e7f90a419)

# Task 2 - Inspect the global plan and the local trajectory

1. In Rviz add visualisations for local and global paths: rviz option `Add/By topic/` and then `/plan/Path` and `/local_plan/Path`. 

2. Change colours so you can differentiate between the paths. 

3. You should be able now to send the robot from the Rviz interface to any place by specifying `2D Goal Pose` from the top menu. You can select the target position of the robot on the map and its orientation using the arrow.

4. Inspect how the global and local paths differ, while the robot is approaching the destination point.
    ![image](https://github.com/user-attachments/assets/e4fee0bf-39d7-43d2-9ce7-d585a5b48df8)


# Task 3 - Obstacle avoidance

1. Add to Rviz the local and global costmaps, setting their visualisation style from `map` to `costmap`.
   
    ![image](https://github.com/user-attachments/assets/c12e615a-70f6-4a3e-aef3-054c348790d4)


1. Navigate close to the map borders and investigate if the robot can operate safely in the presence of borders. 

1. Inspect the `/opt/ros/lcas/install/limo_navigation/share/limo_navigation/params/nav2_params.yaml` file and change the values for `inflation_radius` layer such that the robot does not get stuck near the walls. This change will be reflected the *next* time you launch the simulation.

    1.1 These values can be dynamically reconfigured on the fly by opening `ros2 run rqt_gui rqt_gui` or by simply typing `rqt` from the console and then from the menu bar `Plugins/Configuration/Dynamic Reconfigure`. Please select `global_costamp` or `local_costamp` in the menu on the left, and you should be able to visualise all the parameters you can change.

1. In the Gazebo simulator, place an obstacle in front of the robot, and in Rviz issue a navigation goal in a straight line behind the obstacle. Note the behaviour of the robot. For the local costmap, change values of the `inflation_layer` and `obstacle_layer` to ensure the safe operation of the robot in the presence of local obstacles.

    ![image](https://github.com/user-attachments/assets/1cf97aab-c30d-4061-9795-b77b89d65a27)


# Task 4 - (Global) Planner

In Rviz, issue 2D navigation goal commands and inspect the global trajectory. Place an obstacle in front of the robot and check if that affects the global path. Modify the global re-planning using different values (e.g., 5, 10, 20s) by modifying the `expected_planner_frequency` parameter, and note the differences in the planning behaviour. Inspect the optimisation potential in Rviz.

# Task 5 - Controller (ex-local planner)

In Rviz, issue 2D navigation goal commands and inspect the local trajectory. Change the `sim_time` parameter to 10 s and note the differences in robot behaviour and local/global trajectory alignment.