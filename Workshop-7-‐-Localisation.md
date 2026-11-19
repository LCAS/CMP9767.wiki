[//]: # (## Preliminaries)

[comment]: # ( First, synchronise your fork with the main repository on GitHub \(`Sync fork`\) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the workspace `source install/setup.bash`.)

## Task 1 - Sensor fusion with an Extended Kalman Filter

In this task, you will combine the robot's odometry and IMU measurements using
an **Extended Kalman Filter (EKF)**. You will then run your square script and
compare the original and filtered odometry in RViz.

1. Start the simulation and check the sensors

    Start the LIMO simulation:

    ```bash
    ros2 launch limo_gazebosim limo_gazebo_diff.launch.py
    ```

    In another terminal, check the available topics:

    ```bash
    ros2 topic list -t
    ```

    Find the odometry topic (`nav_msgs/msg/Odometry`) and the IMU topic (`sensor_msgs/msg/Imu`). The examples below assume `/odom` and `/imu`.

    Inspect one message from each:

    ```bash
    ros2 topic echo /odom --once
    ros2 topic echo /imu --once
    ```

    Record the odometry `header.frame_id` and `child_frame_id`. Also note the IMU `header.frame_id` and its `angular_velocity_covariance`.
    Check that the EKF package is available:

    ```bash
    ros2 pkg prefix robot_localization
    # sudo apt update & sudo apt install ros-humble-robot-localization 
    ```

   > If the IMU topic is missing, its angular velocity is unavailable, or the
   > package cannot be found, ask a demonstrator before continuing. An all-zero
   > angular velocity covariance means its uncertainty is unknown.

2. Configure the filter

   In your course repository, create the configuration file:

   ```bash
   mkdir -p config
   nano config/ekf_square.yaml
   ```

   Add the following:

   ```yaml
      ekf_filter_node:
        ros__parameters:
          frequency: 30.0
          two_d_mode: true
          use_sim_time: true
          print_diagnostics: true
          publish_tf: false

      map_frame: map
      odom_frame: odom
      base_link_frame: base_link
      world_frame: odom

      # Use x, y and yaw from the original odometry.
      odom0: /odom
      odom0_config: [true,  true,  false,
                     false, false, true,
                     false, false, false,
                     false, false, false,
                     false, false, false]
      odom0_queue_size: 10

      # Use the IMU's angular velocity around the vertical axis.
      imu0: /imu
      imu0_config: [false, false, false,
                    false, false, false,
                    false, false, false,
                    false, false, true,
                    false, false, false]
      imu0_queue_size: 10
      ```

   Save and close the file. If your topic or frame names differ, update:

   - `odom0` and `imu0` to match your topics.
   - `odom_frame` and `world_frame` to match the odometry `header.frame_id`.
   - `base_link_frame` to match the odometry `child_frame_id`.

   The IMU frame must have a TF connection to the robot frame. To check it, replace the frame names below with those from your messages:

    ```bash
    ros2 run tf2_ros tf2_echo base_link imu_link 
    ```

   Press `Ctrl+C` to stop the command.

3. Run the EKF

   From the directory containing `config/ekf_square.yaml`, run:

   ```bash
   ros2 run robot_localization ekf_node \
      --ros-args \
     -r __node:=ekf_filter_node \
     --params-file "$(pwd)/config/ekf_square.yaml"
   ```

   Keep this terminal open and check for warnings. In another terminal, inspect the filtered estimate:

   ```bash
   ros2 topic echo /odometry/filtered --once
   ```

   Check that the filter subscribes to both sensor topics:

   ```bash
   ros2 node info /ekf_filter_node
   ```

   The filter publishes a separate odometry estimate. Its TF publishing is disabled to avoid conflicting with the simulator's existing transform.

4. Compare the trajectories in RViz

   Start RViz:

   ```bash
   rviz2 --ros-args -p use_sim_time:=true
   ```

   1. Set **Fixed Frame** to `odom`, or to your odometry frame.
   2. Add an **Odometry** display for `/odom`. Set **Keep** to `500` and choose a colour.
   3. Add another **Odometry** display for `/odometry/filtered`. Set **Keep** to `500` and choose a different colour.
   4. Leave the robot stationary briefly and check that the two estimates start
   at approximately the same position and orientation.

   Choose a clear area, then run the square script from Workshop 3:

   ```bash
   python3 move_square.py
   ```

   Watch the robot in Gazebo and the two trails in RViz. Repeat the square if space permits, and take a screenshot of the result. Use RViz's **Reset** button to clear the trails between experiments.

5. What do you observe?

   - How similar are the two trajectories? Where do they differ most?
   - What happens to the estimates during the turns and after several laps?
   - Does either estimated path return to its starting point?
   - How could IMU measurements affect the filtered estimate?
   - How does this experiment relate to the AMCL localisation in Task 1?

   Odometry errors can accumulate as the robot moves, but a gap between the start and end of the square does not prove drift: the robot may not
physically return to its exact starting position. Likewise, a smoother or more closed trajectory is not necessarily more accurate. An independent reference, such as Gazebo ground truth, would be needed to compare accuracy.


## Task 2 - Adaptive Monte Carlo Localization (AMCL)

1. Run our simulation environment:
   
   `ros2 launch limo_gazebosim limo_gazebo_diff.launch.py`. 

1. After that, run the navigation capabilities for our LIMO robot:
   
   `ros2 launch limo_navigation limo_navigation.launch.py` 

1. In `rviz` check the `AMCL cloud` box to see the AMCL particles indicated in blue. You can also uncheck the TF and RobotModel visualisations to see them better (NB: if you don't see them, try to send a goal pose to make the robot move a tiny bit).

    
    <img width="1280" alt="image" src="https://github.com/user-attachments/assets/10a5b57f-a4af-4b01-80a8-977c97714cb9" />


1. Now, teleoperate the robot (e.g. by using 2D Nav Goal in rviz as described in [Workshop 5](https://github.com/LCAS/CMP9767/wiki/Workshop-5-%E2%80%90-Navigation) or by using keyboard `ros2 run teleop_twist_keyboard teleop_twist_keyboard`) and note the behaviour of the AMCL particles together with localisation quality. 

    <img width="1280" alt="image" src="https://github.com/user-attachments/assets/757087d2-10f5-4e2b-afbc-948a0178bf81" />


1. To reinitialise the particles, when your robot gets lost for example, you can call `ros2 service call /reinitialize_global_localization std_srvs/srv/Empty` to re-initialise all particles uniformly over the map. Try it out at different locations on the map and test out different navigation strategies (e.g. spinning, approaching the wall) to see which one is the most effective in re-aligning the robot's pose. 

    <img width="1280" alt="image" src="https://github.com/user-attachments/assets/d9135724-e9b0-4363-b00c-896d513d62fd" />


1. The quality of AMCL estimation heavily depends on various parameters which are defined in a separate yaml file (`/opt/ros/lcas/install/limo_navigation/share/limo_navigation/params/nav2_params.yaml` by default). You can adopt for your use case and commit to your own project/package (if you didn't have one yet, go to [Workshop 5 - Task 0](https://github.com/LCAS/CMP9767/wiki/Workshop-5-%E2%80%90-Navigation#task-0---your-own-code-repository)). 
  
    1. To run the navigation node with the custom parameters, issue the following command: `ros2 launch limo_navigation limo_navigation.launch.py params_file:=PATH_TO_YOUR_ROS_PKG/params/nav2_params.yaml`. If you run the node with the simulator add `use_sim_time=true` option to the launch line. To quickly test the new param file, set the initial x position to 1.0 (`amcl:ros__parameters:initial_pose:x: 1.0`) and see if the change is reflected in the rviz window. Note that you can use this file to specify other nav2 parameters (e.g. obstacle inflation radius) explored in the previous workshops!

1. You can interactively inspect and change all critical parameter values of the running nodes using `ros2 run rqt_reconfigure rqt_reconfigure`.

1. Now try out different "guesses" which should be close, medium and far from the actual location of the robot and see how these affect the quality of estimation and its convergence. 

1. Try out other critical parameters of the [AMCL node](https://docs.nav2.org/configuration/packages/configuring-amcl.html) (number of particles (min, max), resample interval) and observe the difference in the localisation results whilst navigating the arena.

## Task 3 - Build your custom world

1. Start Gazebo: `gazebo` (first launch may download models). 

1. Open the *Building Editor* (Edit → _Building Editor_ or Ctrl+B) to draw walls/rooms, doors, floors; save the building and return to the main scene. 

   <img width="1280" alt="image" src="https://github.com/user-attachments/assets/d7d33021-491b-4d83-95a5-c5f8b2a792af" />


1. In the main scene, use the *Insert* panel to drag models (tables, cones, hydrants, etc.). 

1. File → *Save World As…*. Save as `my_lab.world` (SDF). Gazebo stores/downloads models under ~/.gazebo/models and resolves model URIs from local folders, environment variables, and the online database. 

   > Where to put the file for the course rep  
   > Create a worlds/ directory in your package (e.g., my_ros_pkg/worlds/) and save `my_lab.world` there, so it’s version-controlled and portable.

1.  To launch a Limo simulation in your new environment, we need to pass the path (relative or absolute) of the saved file to the launch file.
    
    ```bash
    ros2 launch limo_gazebosim limo_gazebo_diff.launch.py world:=src/my_ros2_package/my_ros2_package/worlds/office2.world
    ```
    Under the hood, this passes the world file to `gzserver.launch.py` (Gazebo Classic). If a world isn’t specified correctly, `gazebo_ros` falls back to empty.world, so be explicit.

    <img width="1280" alt="image" src="https://github.com/user-attachments/assets/f36c728a-ae98-4796-98e9-e117b4a7c4fb" />

    > Note: you won't be able to perform autonomous waypoint navigation in this new environment, since you don't have a map for it! You will learn more about it during the mapping workshop in the future, but for now you can focus on building the assessment scenario you like the most!


