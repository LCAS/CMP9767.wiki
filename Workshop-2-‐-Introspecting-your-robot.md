The goal of this workshop is to make you familiar with the LIMO robot platform, which will be used throughout all remaining workshop sessions. Moreover, you will start using ROS tools for inspecting your robot sensor data, and you will write a simple controller for navigating your robot around.

# 1 Setup
If you are not familiar yet, please refer to [Workshop 1](https://github.com/LCAS/CMP9767/wiki/Workshop-1-%E2%80%90-Introduction) to start your robot and establish a connection to it.

# 2 Basic ROS operations

1. Inspect the robot's nodes and topics by using the `ros2 node` and `ros2 topic` commands (in a new terminal). When you type the command without any additional arguments, you should see all available options. Display and compare the format of the following topics `/odom`, `/scan`, `/tf` and `/camera/color/image_raw`. You might want to also refer to the official [node](https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) and [topic](https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) tutorials.


2. Now, let us use the graphical visualiser [RVIZ](https://github.com/ros2/rviz) to look at the robot and its sensor topics. Start by typing
   ```
   rviz2 -d /opt/ros/lcas/install/limo_description/share/limo_description/model_sensors_real.rviz
   ``` 
   which uses a pre-defined configuration file, and you should see the interface with a robot model and its sensor data displayed in the robot's touch screen (and your VNC screen too!). To get familiar with the interface, adjust the laser scan visualisation options and see how these affect the output. Try to add new visualisation for sensors not included in the provided configuration (e.g. odometry).

  
   <img width="800" alt="image" src="https://github.com/user-attachments/assets/a8f6b313-01a1-479f-a51b-ec266f93287a" />


3. Teleoperation. Leave the RVIZ running. In a new terminal, start the keyboard teleoperation node 
   ```
   ros2 run teleop_twist_keyboard teleop_twist_keyboard
   ```

   and drive the robot around using the keyboard. Have fun, but pay attention to other robots and your human fellows, though!

4. Let's now send some basic robot control commands using ROS topics. The robot's speed can be controlled by the `/cmd_vel` topic. Use the `ros2 topic pub` functionality to send a single `Twist` message (linear and angular velocity command) as in this example:
   ```
   ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}"
   ``` 

   Now, adjust the linear components of the `Twist` message and see the resulting trajectory.

5. Using your knowledge of the topic publishing, issue a series of commands that will drive the robot:
   * in a circle with a radius of 0.5 m;
   * in a 1 m square.

   Try using as few commands as possible.

# 3 Your first ROS controller
You can control your LIMO robot autonomously by writing a small controller in Python that publishes velocity commands on a dedicated topic. To do so, you can modify the `publisher.py` script seen during the lecture in order to reflect the command used at point 4) of the Section #2 above.

In order to do so, remember you need to change the topic on which to publish from `topic` to `cmd_vel`, the published message from `String` to `geometry_msgs/msg/Twist` and correctly populate the message's fields.

```python
import rclpy
from rclpy.node import Node

from std_msgs.msg import String


class MinimalPublisher(Node):

    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'topic', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World: %d' % self.i
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)
        self.i += 1


def main(args=None):
    rclpy.init(args=args)

    minimal_publisher = MinimalPublisher()

    rclpy.spin(minimal_publisher)

    # Destroy the node explicitly
    # (optional - otherwise it will be done automatically
    # when the garbage collector destroys the node object)
    minimal_publisher.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

For the time being, since we don't have our own ROS package, save your `move_circle.py` file in the `src` folder of your workspace, and then run it as a simple Python script `python3 move_circle.py`.

## Optional extension tasks

Try these if you finish the main Workshop 2 activities early. They extend ROS introspection and velocity control. TF and sensor-frame work will be covered in Workshop 3.

### 1. Trace the command and odometry topics (about 10 minutes)

While teleoperation or your controller is running, use the ROS 2 node and topic tools to find:

- Which node publishes `/cmd_vel`, and which node or nodes subscribe to it?
- Which node publishes `/odom`?
- What message type does each topic use?

Draw a small node-and-topic diagram. Explain which topic carries a command and which reports the robot’s motion.

### 2. Predict and test a circle (about 10–15 minutes)

Use a constant-velocity controller to try both pairs of values:

- `linear.x = 0.10 m/s`, `angular.z = 0.20 rad/s`
- `linear.x = 0.20 m/s`, `angular.z = 0.40 rad/s`

Before testing, predict the ideal circle radius using `r ≈ v / ω`. Compare the two paths. What stayed similar, and what changed? Then reverse the sign of `angular.z` and observe the direction of travel.

### 3. Program a square (stretch task, about 15 minutes)

Adapt `move_circle.py` to drive a 1 m square using timed straight and turning segments. Publish a zero-velocity command when the sequence finishes.

Compare this path with the square you drove using terminal commands. What might cause the robot to finish away from its starting point?