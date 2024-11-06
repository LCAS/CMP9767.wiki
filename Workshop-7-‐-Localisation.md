## Preliminaries

First, synchronise your fork with the main repository on GitHub (`Sync fork`) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the workspace `source install/setup.bash`. 

## Task 1 - Adaptive Monte Carlo Localization (AMCL)

1. Run our simulation environment:
   
   `ros2 launch limo_gazebosim limo_gazebo_diff.launch.py`. 

1. After that, run the navigation capabilities for our LIMO robot:
   
   `ros2 launch limo_navigation limo_navigation.launch.py` 

1. In `rviz` check the `AMCL cloud` box to see the AMCL particles indicated in blue. You can also uncheck the TF and RobotModel visualisations to see them better.

1. Now, teleoperate the robot (e.g. by using 2D Nav Goal in rviz as described in [Workshop 5](https://github.com/LCAS/CMP9767/wiki/Workshop-5-%E2%80%90-Navigation) or by using keyboard `ros2 run teleop_twist_keyboard teleop_twist_keyboard`) and note the behaviour of the AMCL particles together with localisation quality. 

1. To reinitialise the particles, when your robot gets lost for example, you can call `ros2 service call /reinitialize_global_localization std_srvs/srv/Empty` to re-initialise all particles uniformly over the map. Try it out at different locations on the map and test out different navigation strategies (e.g. spinning, approaching the wall) to see which one is the most effective in re-aligning the robot's pose. 

1. The quality of AMCL estimation heavily depends on various parameters which are defined in a separate yaml file (`/opt/ros/lcas/install/limo_navigation/share/limo_navigation/params/nav2_params.yaml` by default). Our tutorial package provides a separate copy of that file in `src/cmp9767_tutorial/params/nav2_params.yaml` which you can adopt for your use case and commit to your own project. To run the navigation node with the custom parameters issue the following command: `ros2 launch limo_navigation limo_navigation.launch.py params_file:=src/cmp9767_tutorial/params/nav2_params.yaml`. If you run the node with the simulator add `use_sim_time=true` option to the launch line. To quickly test the new param file, set the initial x position to 1.0 (`amcl:ros__parameters:initial_pose:x: 1.0`) and see if the change is reflected in the rviz window. Note that you can use this file to specify other nav2 parameters (e.g. obstacle inflation radius) explored in the previous workshops!

1. You can interactively inspect and change all critical parameter values of the running nodes using `ros2 run rqt_reconfigure rqt_reconfigure`.

1. Now try out different "guesses" which should be close, medium and far from the actual location of the robot and see how these affect the quality of estimation and its convergence. 

1. Try out other critical parameters of the [AMCL node](https://docs.nav2.org/configuration/packages/configuring-amcl.html) (number of particles (min, max), resample interval) and observe the difference in the localisation results whilst navigating the arena. 
