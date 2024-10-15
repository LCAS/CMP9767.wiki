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

    and then to replay the recorded file: 

    `ros2 bag play <filename>`

     Some of the sensor topics on the real robot might require overriding QoS policies which is covered in the following [article](https://docs.ros.org/en/humble/How-To-Guides/Overriding-QoS-Policies-For-Recording-And-Playback.html).

4. Some scenarios might involve streaming directly from camera/images (e.g. for testing, training and annotation without robot). The most straightforward way is to use the `image_publisher` package. The node can be run as follows 

    `ros2 run image_publisher image_publisher_node <input>` 
     
    where input can be both a video file name (e.g. `test.mp4`) or camera device (e.g. `/dev/video0`).