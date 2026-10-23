## Preparations
 * Have the [simulation](https://github.com/LCAS/CMP9767/wiki/Workshop-1-%E2%80%90-Introduction#3-simulator) and the [LIMO robot](https://github.com/LCAS/CMP9767/wiki/Workshop-1-%E2%80%90-Introduction#2-basic-operations-on-a-real-robot) ready for comparisons. 

 ## Task 1: Tools
1. RQt tools are very convenient for inspecting image topics. First, install the `rqt_image_view` package by issuing `sudo apt-get install ros-humble-rqt-image-view`. Whilst the cameras on the real/simulated robot are running, issue the following command to visualise the colour image (check for image topic, as these are slightly different for real/simulated robot): 

    `ros2 run rqt_image_view rqt_image_view --ros-args -r image:=/limo/depth_camera_link/image_raw`. 

    You can also skip the image topic arguments and select an image topic from the list available through GUI.

    
    ![image](https://github.com/user-attachments/assets/e7fad55f-05aa-480f-bf4c-dc6938cf4c6d)


2. The basic tool for viewing and saving images is [`image_view`](https://wiki.ros.org/image_view) (`sudo apt-get install ros-humble-image-view`) but has some limitations when it comes to accepting topics with different QoS settings. We can still use those tools for the image stream originating from the simulated robot: 
   
    `ros2 run image_view image_view --ros-args -r image:=/limo/depth_camera_link/image_raw`

3. The [rosbag2](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html) package allows for convenient recording and replaying of different types of ROS topics, including the images. To record the rosbag file, issue 

    `ros2 bag record [-o BAG_NAME] <topics>` 

    You can stop the recording using `CTRL + C` in the terminal when you are recording. Before replaying the bag, inspect it. Replace `BAG_NAME` with the name of the recording folder created by `ros2 bag record`.

    ```bash
    ros2 bag info BAG_NAME
    ```

    Note the recording duration, topics and message counts. Then replay the bag as described above and check whether `/scan` and the depth-camera point cloud appear in RViz with `base_link` as the fixed frame.

    If either sensor does not appear, check its message frame and whether the replay includes the transforms needed to display it. 

    After the recording, replay the recorded file: 

    `ros2 bag play BAG_NAME`

     Some of the sensor topics on the real robot might require overriding QoS policies which is covered in the following [article](https://docs.ros.org/en/humble/How-To-Guides/Overriding-QoS-Policies-For-Recording-And-Playback.html).

    As part of this task, meanwhile, you navigate your robot around using the teleoperation node ( `ros2 run teleop_twist_keyboard teleop_twist_keyboard`), record a rosbag containing the topic `/odom`, `/limo/depth_camera_link/points`, and `/scan`. Now, open `Rviz` with the following command

    `rviz2 -d /opt/ros/lcas/install/limo_gazebosim/share/limo_gazebosim/rviz/urdf.rviz`

    select as `Fixed frame` the `base_link` if it's not already set, and add an `Odometry` visualization marker by clicking on the `Add` button and then on the `Topic` tab.
   
  
    ![image](https://github.com/user-attachments/assets/22c39730-1ee3-4d3a-b257-be9182879c17)

    Once added, expand the drop-down menu and untick the `Covariance` option. Now, kill the gazebo simulation or the Zenoh connection to your robot. You can verify there are no topics streamed to your workstation if `ros2 topic list` doesn't show anything else than `/rosout` and `/parameter_events`.
    At this point, please play the rosbag you previously recorded and look at the topics recorded in Rviz.

4. (Bonus) Some scenarios might involve streaming directly from camera/images (e.g. for testing, training and annotation without a robot). The most straightforward way is to use the `image_publisher` package. The node can be run as follows 

    `ros2 run image_publisher image_publisher_node <input>` 
     
    where input can be both a video file name (e.g. `test.mp4`) or a camera device (e.g. `/dev/video0`).

# Task 2 - Visualise odometry drift around a square

Reuse the `move_square.py` script you created in [Workshop 3, Task 3](https://github.com/LCAS/CMP9767/wiki/Workshop-3-%E2%80%90-TFs-and-Sensors#task-3--modify-your-circle-script-to-drive-a-square-2025-minutes). Run this activity in simulation or with the robot, as you did in Workshop 3.

1. In RViz, change **Fixed Frame** from `base_link` to `odom`. This keeps the view anchored to the odometry frame as the robot moves.
2. Add an **Odometry** display, or configure the one you already added:
   - **Topic**: `/odom`
   - Untick **Covariance**
   - Set **Keep** to `500` so RViz retains the trajectory for the whole square.
3. In a terminal, record the starting odometry position:

   ```bash
   ros2 topic echo /odom --once
   ```

   Note `pose.pose.position.x` and `pose.pose.position.y`.
4. In another terminal, go to the directory containing `move_square.py` and run the script:

   ```bash
   python3 move_square.py
   ```

   Watch the `/odom` trajectory in RViz as the robot drives the square.
5. When the robot has stopped, run the pose command again:

   ```bash
   ros2 topic echo /odom --once
   ```

   Note the final `x` and `y` positions.
6. Calculate the estimated distance between the start and end positions:

   ```text
   error_xy = sqrt((x_end - x_start)^2 + (y_end - y_start)^2)
   ```

Does the trajectory close back on itself? Odometry is an estimate, so small errors during each straight segment or turn can accumulate around the loop. A gap between the estimated start and end positions is evidence of **odometry loop-closure error**; it does not by itself prove drift, since the robot may also have failed to follow a perfectly closed square. Briefly explain what you observe.


# Task 3 - Create a local workspace for developing your code

The following instructions do apply either if you are developing a solution on a PC and you are interfacing with the simulator, or if you are controlling the real LIMO robot.

1. Basically, follow https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html 
 * e.g. create a directory `cmp9767_ws` as the root of your workspace. Usually, this is located in the `home` directory of your system
    ```bash
    mkdir -p $HOME/cmp9767_ws/src
    ```
2. Optional (only if you feel confident enough in ROS, not essential):
  * Discuss the dependencies you may need and consider
  * Complete the `package.xml` with your own information,

3. decide on a name for your repository and create it to keep all your work in it (e.g, `cmp9767_code`) - you may want to follow the [official instructions](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html).
    ```bash
    cd $HOME/cmp9767_ws/src
    mkdir cmp9767_code
    cd cmp9767_code
    ```

4. create your own package(s) in the workspace and keep track of *all* developments there. Only add your implementation to your source code repository (what is under `src/` in your workspace)
    ```bash
    ros2 pkg create --build-type ament_python <package_name>
    ```
  * you may want to include here the `tflistener` or the `mover` script, or even the script you wrote as part of Workshop 2. To better understand the structure of a package, please refer to the `cmp9767_tutorial` package that comes with the Docker image of this module.

  **Always Please make sure you keep this implementation safe (i.e. commit it to GitHub) - to help you in that, look at [useful resources](https://github.com/LCAS/CMP9767/wiki/Useful-Resources)  if you don't know git workflows**


# Task 4 - Start moving the robot autonomously

For this task, you are required to work in simulation for the time being.

0. First, install some missing packages for autonomous navigation, by opening a new terminal in your VS Code and running

   `sudo apt install ros-humble-nav2-*`


1. Launch the simulation in the same way you did for Task #1.

2. Launch the navigation stack by invoking the following command
   
   `ros2 launch limo_navigation limo_navigation.launch.py`


3. Add a new `Map` type marker for your `local_costmap` topic, and set the `Color scheme` to `costmap`. Notice how obstacles got inflated by a safety area which is not traversable by the robot. You can read more about it [here](http://wiki.ros.org/costmap_2d).

    ![image](https://github.com/user-attachments/assets/411f1e6b-6e8d-47ca-8d13-b3eeef193d3a)


4. Try to send a robot goal by using the `2D Goal Pose` button in the top bar in Rviz. A green arrow will appear at the point where you click on your mouse, and releasing the click the new goal will be sent to the robot.

   
    ![image](https://github.com/user-attachments/assets/3f94b267-d1f7-45f2-b818-604a39ebefa7)


5. Appreciate how your robot will never traverse the inflated area.

6. Inspect the `tf_tree` (do you remember how to do it?) to see how it changed since the previous workshops, and inspect any new topics you may see in the console.

    ![image](https://github.com/user-attachments/assets/965d96dc-f23a-46e5-a4b3-d81e7f90a419)
