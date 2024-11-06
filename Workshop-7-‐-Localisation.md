# Task 1 - Adaptive Monte Carlo Localization (AMCL)

1. Run our simulation environment:
   
   `ros2 launch limo_gazebosim limo_gazebo_diff.launch.py`. 

1. After that, run the navigation capabilities for our LIMO robot:
   
   `ros2 launch limo_navigation limo_navigation.launch.py` 

1. In `rviz` check the AMCL cloud box to see the AMCL particles indicated in blue. You can also uncheck the TF and RobotModel visualisations to see them better.

1. Now, teleoperate the robot (e.g. by using 2D Nav Goal in rviz as described in [Workshop 5](https://github.com/LCAS/CMP9767/wiki/Workshop-5-%E2%80%90-Navigation) or by using keyboard `ros2 run teleop_twist_keyboard teleop_twist_keyboard`) and note the behaviour of the AMCL particles together with localisation quality. 


1. To reinitialise the particles, when your robot gets lost for example, you can call `ros2 service call /reinitialize_global_localization std_srvs/srv/Empty` to re-initialise all particles uniformly over the map. Try it out at different locations on the map and test out different navigation strategies (e.g. spinning, approaching the wall) to see which one is the most effective in re-aligning the robot's pose. 

1. The quality of AMCL estimation heavily depends on the initial pose estimate - try out different "guesses" which should be close, medium and far from the actual location of the robot and see how these affect the quality of estimation and its convergence. 
   * This can be done by modifying the parameters set in `limo_navigation/params/nav2_params.yaml`

1. Try out other critical parameters of the amcl node (number of particles (min, max), resample interval) and observe the difference in the results. 
