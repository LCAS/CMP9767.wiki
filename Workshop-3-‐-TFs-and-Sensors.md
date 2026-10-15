# Task 0: Launch the robot

Please refer to [Workshop 1](https://github.com/LCAS/CMP9767/wiki/Workshop-1-%E2%80%90-Introduction) if you don't remember what steps are required for starting your LIMO robot and all its sensors!

# Task 1: Sensors (fairly quick, no more than 15 minutes on this!)

* Try the simulation environment (You will know how to start it, right?) or the real robot
* find Rviz
  * explore the different sensors (e.g., camera, LiDAR, IMU) in greater details. Find out what type of data they are and on which topics they publish.
  * find a way to visualise the `tf` tree (discuss with your student peers)
* make the robot move again and watch the output of the different sensors. 

# Task 2: TF tree and sensing

1. Display the *tf tree* of the LIMO robot (`ros2 run rqt_tf_tree rqt_tf_tree`), explain what a *frame* is (http://wiki.ros.org/tf might help, as might this [scientific paper](http://wiki.ros.org/Papers/TePRA2013_Foote?action=AttachFile&do=view&target=TePRA2013_Foote.pdf))
( If rqt_tf_tree is not installed. install with `sudo apt update && sudo apt install ros-humble-rqt-tf-tree`
1. find a way to display the position of the robot's camera (which frame does it have?) in global (`/odom`) coordinates
    * you may either implement Python code, following the [TranformListener example](https://docs.ros.org/en/humble/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Listener-Py.html) or the given [`tf_listener.py`](https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/cmp9767_tutorial/tf_listener.py), or
    * figure out how to use a command-line tool: `ros2 run tf2_ros tf2_echo`
1. Based on the given [`tf_listener.py`](https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/cmp9767_tutorial/tf_listener.py) and on last week's [`mover.py`](https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/cmp9767_tutorial/mover.py), devise your own Python code. Create a publisher that publishes `geometry_msgs/PoseStamped` messages at the position of the *closest* laser scan reading and displays this pose in Rviz. Some useful pointers:
    * First, answer which frame the laser scans are in!
    * If you wonder how to get from `ranges` to coordinates, the community is never far away: https://answers.ros.org/question/304562/x-y-and-z-coordinates-in-laserscan/

# Task 3 — Modify your circle script to drive a square (20–25 minutes)

Last week you created `move_circle.py` to publish velocity commands on `/cmd_vel`. Copy it and modify the copy to drive a 1 m square.

First, in a terminal with your ROS environment ready, go to the directory containing last week’s script and make a copy:

```bash
cp move_circle.py move_square.py
nano move_square.py
```

Keep the existing `/cmd_vel` publisher and `geometry_msgs/msg/Twist` message. Change the timer callback so it sends four repetitions of:

1. Drive straight: `linear.x = 0.10`, `angular.z = 0.0` for about 10 seconds.
2. Turn in place: `linear.x = 0.0`, `angular.z = 0.40` for about 3.9 seconds.

Set the other `Twist` fields to zero. Use the timer to advance between timed stages. When the fourth turn finishes, publish a zero-velocity `Twist` and stop the sequence.

Run the square in simulation:

```bash
python3 move_square.py
```

#### Measure and improve the result

Before the run, record the robot’s starting position in `odom`:

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

Record the `Translation` values, then press **Ctrl+C**. Run `move_square.py`. Once the robot has stopped, run the same TF command again and record its final position.

Calculate the position error:

```text
error = sqrt((x_final - x_start)^2 + (y_final - y_start)^2)
```

Change one straight or turn duration, run the square again, and compare the error. Submit the two measurements and a brief explanation of what changed.

# Task 4: Tutorial to create a ROS workspace and package

* Basically, follow https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html 
 * e.g. create a directory `cmp9767m_ws` as the root of your workspace
* Optional (only if you feel confident enough in ROS, not essential):
  * Discuss the dependencies you may need and consider
  * Complete the `package.xml` with your own information,
* look at [useful resources](https://github.com/LCAS/CMP9767/wiki/Useful-Resources)  if you don't know git workflows
* decide on a name for your repository and create it to keep all your work in it (e.g, `cmp9767_code`) - you may want to follow the [official instructions](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html).
* add your own package(s) to the repository and keep track of *all* developments there. Only add your implementation to your source code repository (what is under `src/` in your workspace)
  * you may want to include here the `tflistener` or the `mover` script, or even the script you wrote as part of Workshop 2

**Always Please make sure you keep this implementation safe (i.e. commit it to GitHub)**

