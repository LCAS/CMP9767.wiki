[//]: # (## Preliminaries)

[comment]: # ( First, synchronise your fork with the main repository on GitHub \(`Sync fork`\) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the workspace `source install/setup.bash`.)

## Task 1 - Adaptive Monte Carlo Localization (AMCL)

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

## Task 2 - Build your custom world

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


