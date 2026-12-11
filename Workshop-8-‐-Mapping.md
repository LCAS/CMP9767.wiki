<html><head></head><body><h2>Task 1 - Mapping</h2>
<ul>
<li>Launch the simulator with the default environment: <code>ros2 launch limo_gazebosim limo_gazebo_diff.launch.py</code>.</li>
<li>Launch the slam toolbox: <code>ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true</code>.</li>
<li>Run RViz with the config file from the Limo's navigation toolbox <code> rviz2 -d /opt/ros/lcas/install/limo_navigation/share/limo_navigation/rviz/limo_navigation.rviz</code>.</li>
<li>Use the teloperation node to drive the robot around and cover the entire environment to complete the map: <code>ros2 run teleop_twist_keyboard teleop_twist_keyboard</code>.</li>
<li>Save the created map using <em>map_saver</em>: <code>ros2 run nav2_map_server map_saver_cli -f my_map</code>.</li>
<li>Inspect the created files including <em>my_map.yaml</em> and <em>.pgm</em>. It is a good practice to store these files in the <code>maps</code> folder of your development package (e.g. in <code>cmp9767_tutorial/maps/</code>).</li>
<li>You can now terminate the slam_toolbox and restart the simulator. To use the newly created map, launch the navigation stack with an additional parameter specifying the map file: <code>ros2 launch limo_navigation limo_navigation.launch.py map:=my_map.yaml use_sim_time:=true</code>. If your map files are stored in the maps folder, remember to source your workspace first and then issue <code>ros2 launch limo_navigation limo_navigation.launch.py map:=src/cmp9767_tutorial/maps/my_map.yaml use_sim_time:=true</code>. Note the performance of the robot localisation component whilst navigating around.</li>
</ul>
<h2>Task 2 - Making Changes</h2>
<p>Changes in the Environment</p>
<ul>
<li>Modify the simulation environment by adding 2-4 new static obstacles, remap the environment again and save the resulting map. Note the changes in localisation/navigation quality when using the two maps built before and after the modifications.</li>
</ul>
<p>Changing the slam_toolbox parameters</p>
<ul>
<li>Read about the slam_toolbox <a href="https://github.com/SteveMacenski/slam_toolbox#toolbox-params">key parameters</a>.</li>
<li>A copy of the parameter file for the slam toolbox (<a href="https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/config/mapper_params_online_async.yaml">mapper_params_online_async.yaml</a>) is stored in the 'cmp9767_tutorial/config' folder. Make changes to some key parameters in that file: e.g. increase the map resolution to 0.01.</li>
<li>Launch the toolbox with the modified config file: <code>ros2 launch slam_toolbox online_async_launch.py slam_params_file:=src/cmp9767_tutorial/config/mapper_params_online_async.yaml</code> and note the changes to the resulting map. You can just experiment with other parameters and note the behaviour of the mapping toolbox.</li>
</ul>
<h2>Task 3 - The Real Stuff!</h2>
<p>In this task you will map the lab with the real LIMO and then use your map to send the robot to selected points.</p>
<blockquote>
<p>[!IMPORTANT]
The <code>limo_navigation</code> package shipped with our Docker image does not currently work properly with the real robot over Zenoh. For Task 3, please use the workshop version from <a href="https://github.com/LCAS/limo_navigation">LCAS/limo_navigation</a> instead. It has the same package name, so it <em>overrides</em> the one in the image. Source it only in your Task 3 terminals: where it is sourced, the <code>limo_navigation.launch.py</code> file used in Task 1 will not be found.</p>
</blockquote>
<p><strong>Before you start</strong>, stop the Gazebo simulator and any node still running from Tasks 1 and 2.</p>
<h3>3.1 Get and build the package (inside the dev container)</h3>
<pre><code class="language-bash">mkdir -p ~/limo_ws/src
cd ~/limo_ws/src
git clone https://github.com/LCAS/limo_navigation.git
cd ~/limo_ws

source /opt/ros/humble/setup.bash
source /opt/ros/lcas/install/setup.bash

colcon build --symlink-install --allow-overriding limo_navigation
source install/setup.bash
</code></pre>
<p>If you have cloned it before, update it with <code>git -C ~/limo_ws/src/limo_navigation pull</code> and build again.</p>
<p>If the launch files later complain about a missing package, install the dependencies:</p>
<pre><code class="language-bash">sudo apt-get update
sudo apt-get install -y ros-humble-slam-toolbox ros-humble-navigation2 \
    ros-humble-nav2-bringup ros-humble-nav2-smac-planner \
    ros-humble-teleop-twist-keyboard
</code></pre>
<h3>3.2 Connect to the robot</h3>
<p>Set up the robot as described in <a href="https://github.com/LCAS/teaching/wiki/Using-the-real-Limo-Robot">Using the real Limo robot</a>. Then start the Zenoh bridge, using the IP address shown on your robot's screen, and keep it running:</p>
<pre><code class="language-bash">zenoh-bridge-ros2dds -e tcp/&lt;ROBOT_IP&gt;:7447
</code></pre>
<p>In <strong>every other terminal</strong> you open for this task, first run:</p>
<pre><code class="language-bash">source /opt/ros/humble/setup.bash
source /opt/ros/lcas/install/setup.bash
source ~/limo_ws/install/setup.bash
</code></pre>
<p>Check that the robot's data is reaching your computer:</p>
<pre><code class="language-bash">ros2 topic list          # look for /scan, /odom, /tf, /tf_static and /cmd_vel
ros2 topic hz /scan      # the LiDAR should be publishing steadily
</code></pre>
<h3>3.3 Map the lab</h3>
<p>Launch the SLAM toolbox together with RViz:</p>
<pre><code class="language-bash">ros2 launch limo_navigation slam_mapping.launch.py use_sim_time:=false
</code></pre>
<blockquote>
<p>[!WARNING]
Do not leave out <code>use_sim_time:=false</code>. The launch files default to simulation time, and the real robot does not publish a simulation clock.</p>
</blockquote>
<p>In a second terminal, drive the robot with the keyboard:</p>
<pre><code class="language-bash">ros2 run teleop_twist_keyboard teleop_twist_keyboard
</code></pre>
<ul>
<li>The default speed is too high for mapping: press <code>z</code> a few times to reduce it to below 0.3 m/s. Press <code>k</code> to stop.</li>
<li>Cover all the open areas, turning gently.</li>
<li>Return to your starting point at least once, which helps with loop closure.</li>
<li>Watch the map grow in RViz.</li>
</ul>
<h3>3.4 Save the map</h3>
<p>While SLAM is still running, open another terminal:</p>
<pre><code class="language-bash">mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/lab_map
</code></pre>
<p>Inspect <code>lab_map.yaml</code> and <code>lab_map.pgm</code>. Copy both into the <code>maps</code> folder of your development package so that you keep them.</p>
<h3>3.5 Navigate using your map</h3>
<p>Stop SLAM and the teleoperation node (<code>Ctrl+C</code>), keeping the Zenoh bridge running. Then launch the navigation stack, which uses the A* global planner:</p>
<pre><code class="language-bash">ros2 launch limo_navigation navigation_astar.launch.py \
    map:=$HOME/maps/lab_map.yaml \
    use_sim_time:=false
</code></pre>
<ol>
<li>Wait for the message <code>Managed nodes are active</code> from the navigation lifecycle manager.</li>
<li>In RViz, click <strong>2D Pose Estimate</strong>, click on the robot's actual position on the map and drag in the direction it is facing. Check that the laser scan lines up with the walls, and repeat if it does not.</li>
<li>Click <strong>Nav2 Goal</strong>, click on a free location and drag to set the final heading.</li>
</ol>
<blockquote>
<p>[!CAUTION]
The robot will now drive on its own. Keep it on the floor, stay close to it and be ready to stop it (<code>Ctrl+C</code> in the navigation terminal, or press the power button briefly to stop the wheels).</p>
</blockquote>
<h3>3.6 Reflect</h3>
<p>Send the robot to several points in the lab. Identify the difficult spots: what might be the reasons for the lower performance in such places? Consider glass, thin chair and table legs, long featureless walls, people moving around and objects above or below the LiDAR plane. What would you change to improve it?</p>
<h3>Troubleshooting</h3>

Symptom | What to check
-- | --
No robot topics in ros2 topic list | Is the Zenoh bridge still running? Is the IP address that of your robot? Is the robot's container running?
No map appears in RViz | Did you add use_sim_time:=false? Is /scan publishing?
Warnings about transforms or dropped messages | The clocks of the robot and your computer may differ: ask a member of staff.
The robot does not move to the goal | Did you set the initial pose? Is the goal in free space? Is teleoperation stopped?


<p><em>These steps are adapted from the <a href="https://github.com/LCAS/teaching/wiki/CMP3103-Week-9">CMP3103 Week 9 workshop</a>, where you can read more about <code>slam_toolbox</code> and the A* planner.</em></p></body></html>[//]: # (## Preliminaries)

[comment]: # ( First, synchronise your fork with the main repository on GitHub \(`Sync fork`\) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the workspace `source install/setup.bash`.)

## Task 1 - Mapping
* Launch the simulator with the default environment: `ros2 launch limo_gazebosim limo_gazebo_diff.launch.py`.
* Launch the slam toolbox: `ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true`.
* Run RViz with the config file from the Limo's navigation toolbox ` rviz2 -d /opt/ros/lcas/install/limo_navigation/share/limo_navigation/rviz/limo_navigation.rviz`.
* Use the teloperation node to drive the robot around and cover the entire environment to complete the map: `ros2 run teleop_twist_keyboard teleop_twist_keyboard`.
* Save the created map using _map_saver_: `ros2 run nav2_map_server map_saver_cli -f my_map`.
* Inspect the created files including _my_map.yaml_ and _.pgm_. It is a good practice to store these files in the `maps` folder of your development package (e.g. in `cmp9767_tutorial/maps/`). 
* You can now terminate the slam_toolbox and restart the simulator. To use the newly created map, launch the navigation stack with an additional parameter specifying the map file: `ros2 launch limo_navigation limo_navigation.launch.py map:=my_map.yaml use_sim_time:=true`. If your map files are stored in the maps folder, remember to source your workspace first and then issue `ros2 launch limo_navigation limo_navigation.launch.py map:=src/cmp9767_tutorial/maps/my_map.yaml use_sim_time:=true`. Note the performance of the robot localisation component whilst navigating around.

## Task 2 - Making Changes
Changes in the Environment
* Modify the simulation environment by adding 2-4 new static obstacles, remap the environment again and save the resulting map. Note the changes in localisation/navigation quality when using the two maps built before and after the modifications. 

Changing the slam_toolbox parameters
* Read about the slam_toolbox [[key parameters](https://github.com/SteveMacenski/slam_toolbox#toolbox-params)](https://github.com/SteveMacenski/slam_toolbox#toolbox-params).
* A copy of the parameter file for the slam toolbox ([[mapper_params_online_async.yaml](https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/config/mapper_params_online_async.yaml)](https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/config/mapper_params_online_async.yaml)) is stored in the 'cmp9767_tutorial/config' folder. Make changes to some key parameters in that file: e.g. increase the map resolution to 0.01. 
* Launch the toolbox with the modified config file: `ros2 launch slam_toolbox online_async_launch.py slam_params_file:=src/cmp9767_tutorial/config/mapper_params_online_async.yaml` and note the changes to the resulting map. You can just experiment with other parameters and note the behaviour of the mapping toolbox.

## Task 3 - The Real Stuff!

In this task you will map the lab with the real LIMO and then use your map to send the robot to selected points. 

> [!IMPORTANT]
> The `limo_navigation` package shipped with our Docker image does not currently work properly with the real robot over Zenoh. For Task 3, please use the workshop version from [[LCAS/limo_navigation](https://github.com/LCAS/limo_navigation)](https://github.com/LCAS/limo_navigation) instead. It has the same package name, so it _overrides_ the one in the image. Source it only in your Task 3 terminals: where it is sourced, the `limo_navigation.launch.py` file used in Task 1 will not be found.

**Before you start**, stop the Gazebo simulator and any node still running from Tasks 1 and 2.

### 3.1 Get and build the package (inside the dev container)

```bash
mkdir -p ~/limo_ws/src
cd ~/limo_ws/src
git clone https://github.com/LCAS/limo_navigation.git
cd ~/limo_ws

source /opt/ros/humble/setup.bash
source /opt/ros/lcas/install/setup.bash

colcon build --symlink-install --allow-overriding limo_navigation
source install/setup.bash
```

If you have cloned it before, update it with `git -C ~/limo_ws/src/limo_navigation pull` and build again. 

If the launch files later complain about a missing package, install the dependencies:

```bash
sudo apt-get update
sudo apt-get install -y ros-humble-slam-toolbox ros-humble-navigation2 \
    ros-humble-nav2-bringup ros-humble-nav2-smac-planner \
    ros-humble-teleop-twist-keyboard
```

### 3.2 Connect to the robot

Set up the robot as described in [[Using the real Limo robot](https://github.com/LCAS/teaching/wiki/Using-the-real-Limo-Robot)](https://github.com/LCAS/teaching/wiki/Using-the-real-Limo-Robot). Then start the Zenoh bridge, using the IP address shown on your robot's screen, and keep it running:

```bash
zenoh-bridge-ros2dds -e tcp/<ROBOT_IP>:7447
```

In **every other terminal** you open for this task, first run:

```bash
source /opt/ros/humble/setup.bash
source /opt/ros/lcas/install/setup.bash
source ~/limo_ws/install/setup.bash
```

Check that the robot's data is reaching your computer:

```bash
ros2 topic list          # look for /scan, /odom, /tf, /tf_static and /cmd_vel
ros2 topic hz /scan      # the LiDAR should be publishing steadily
```

### 3.3 Map the lab

Launch the SLAM toolbox together with RViz:

```bash
ros2 launch limo_navigation slam_mapping.launch.py use_sim_time:=false
```

> [!WARNING]
> Do not leave out `use_sim_time:=false`. The launch files default to simulation time, and the real robot does not publish a simulation clock.

In a second terminal, drive the robot with the keyboard:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

* The default speed is too high for mapping: press `z` a few times to reduce it to below 0.3 m/s. Press `k` to stop.
* Cover all the open areas, turning gently.
* Return to your starting point at least once, which helps with loop closure.
* Watch the map grow in RViz.

### 3.4 Save the map

While SLAM is still running, open another terminal:

```bash
mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/lab_map
```

Inspect `lab_map.yaml` and `lab_map.pgm`. Copy both into the `maps` folder of your development package so that you keep them.

### 3.5 Navigate using your map

Stop SLAM and the teleoperation node (`Ctrl+C`), keeping the Zenoh bridge running. Then launch the navigation stack, which uses the A\* global planner:

```bash
ros2 launch limo_navigation navigation_astar.launch.py \
    map:=$HOME/maps/lab_map.yaml \
    use_sim_time:=false
```

1. Wait for the message `Managed nodes are active` from the navigation lifecycle manager.
2. In RViz, click **2D Pose Estimate**, click on the robot's actual position on the map and drag in the direction it is facing. Check that the laser scan lines up with the walls, and repeat if it does not.
3. Click **Nav2 Goal**, click on a free location and drag to set the final heading.

> [!CAUTION]
> The robot will now drive on its own. Keep it on the floor, stay close to it and be ready to stop it (`Ctrl+C` in the navigation terminal, or press the power button briefly to stop the wheels).

### 3.6 Reflect

Send the robot to several points in the lab. Identify the difficult spots: what might be the reasons for the lower performance in such places? Consider glass, thin chair and table legs, long featureless walls, people moving around and objects above or below the LiDAR plane. What would you change to improve it?

### Troubleshooting

| Symptom | What to check |
|---------|---------------|
| No robot topics in `ros2 topic list` | Is the Zenoh bridge still running? Is the IP address that of _your_ robot? Is the robot's container `running`? |
| No map appears in RViz | Did you add `use_sim_time:=false`? Is `/scan` publishing? |
| Warnings about transforms or dropped messages | The clocks of the robot and your computer may differ: ask a member of staff. |
| The robot does not move to the goal | Did you set the initial pose? Is the goal in free space? Is teleoperation stopped? |

_These steps are adapted from the [[CMP3103 Week 9 workshop](https://github.com/LCAS/teaching/wiki/CMP3103-Week-9)](https://github.com/LCAS/teaching/wiki/CMP3103-Week-9), where you can read more about `slam_toolbox` and the A\* planner._