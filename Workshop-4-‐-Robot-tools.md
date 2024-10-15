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

    `ros2 bag [-o bagfilename] <topics>` 

    You can stop the recording using `CTRL + C` in the terminal when you are recording. After the recording, replay the recorded file: 

    `ros2 bag play <filename>`

     Some of the sensor topics on the real robot might require overriding QoS policies which is covered in the following [article](https://docs.ros.org/en/humble/How-To-Guides/Overriding-QoS-Policies-For-Recording-And-Playback.html).

    As part of this task, meanwhile, you navigate your robot around using the teleoperation node ( `ros2 run teleop_twist_keyboard teleop_twist_keyboard`), record a rosbag containing the topic `/odom`, `/limo/depth_camera_link/points`, and `/scan`. Now, open `Rviz` with the following command

    `rviz2 -d /opt/ros/lcas/src/limo_ros2/src/limo_gazebosim/rviz/urdf.rviz`

    select as `Fixed frame` the `base_link` if it's not already set, and add an `Odometry` visualization marker by clicking on the `Add` button and then on the `Topic` tab.
   
  
    ![image](https://github.com/user-attachments/assets/22c39730-1ee3-4d3a-b257-be9182879c17)

    Once added, expand the drop-down menu and untick the `Covariance` option. Now, kill the gazebo simulation or the Zenoh connection to your robot. You can verify there are no topics streamed to your workstation if `ros2 topic list` doesn't show anything else than `/rosout` and `/parameter_events`.
    At this point, please play the rosbag you previously recorded and look at the topics recorded in Rviz.

4. (Bonus) Some scenarios might involve streaming directly from camera/images (e.g. for testing, training and annotation without a robot). The most straightforward way is to use the `image_publisher` package. The node can be run as follows 

    `ros2 run image_publisher image_publisher_node <input>` 
     
    where input can be both a video file name (e.g. `test.mp4`) or a camera device (e.g. `/dev/video0`).