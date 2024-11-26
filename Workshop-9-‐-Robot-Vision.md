# In progress...

## Preliminaries

First, synchronise your fork with the main repository on GitHub (`Sync fork`) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the workspace `source install/setup.bash`.

## Task 1: Colour detection
* Run the simulator and insert a coloured object (e.g. a construction cone) from the object library in front of the robot. You might need to adjust the size of the cone so that it fits entirely into the image.
* Create a ROS package `opencv_test`, which should depend on `cv_bridge` and `rclpy` (see the [practical example](https://github.com/LCAS/CMP9767_LIMO/wiki/Practical-Examples#create-a-new-package-and-node-for-opencv-applications) how to build the package with a node from scratch.)
* Be inspired by the following example [`opencv_test.py`](https://github.com/LCAS/CMP9767_LIMO/blob/main/uol_cmp9767_tutorial/uol_cmp9767_tutorial/opencv_test.py) and develop a Python node which subscribes to the camera of your LIMO robot, and e.g. masks out a specific colour in the image (e.g. orange for the construction cone). For masking out, the OpenCV function [`inRange`](https://docs.opencv.org/3.4/da/d97/tutorial_threshold_inRange.html) can be quite handy as also used in [this code](https://github.com/LCAS/teaching/blob/42132582719f52c6e941b2d7eb372715a530f856/cmp3103m-code-fragments/scripts/color_contours.py#L33-L35).
* Calculate the size and location of the segmented object (e.g. by either finding min/max pixel coordinates in the segmented image or by using [connectedComponentsWithStats](https://docs.opencv.org/4.x/d3/dc0/group__imgproc__shape.html#ga107a78bf7cd25dec05fb4dfc5c9e765f)).
* Print out the size and centre location of the largest object in the terminal window.
* Try it out on LIMO with a real coloured object!

 ## Task 3: Object detection
* Use the simulation scenario with the construction cone as above.
* Install the [find_object_2d](https://github.com/ros2-gbp/find_object_2d-release) package: `sudo apt-get install ros-humble-find-object-2d`. Then run the application as `ros2 run find_object_2d find_object_2d image:=<image_topic>` and subscribe to the colour image topic. "Train" a cone detector (simply mark a rectangular area of the image to indicate the object's binding box) and save the model (i.e. a simple image) into a directory. Inspect the `objects` topic (see [find_object_2d](http://wiki.ros.org/find_object_2d)) and see if you can find the size and location of the object.
* Compare the detection robustness against the colour detector from the previous task.
* Try running the node in a non-interactive mode with your saved model: `ros2 run find_object_2d find_object_2d --ros-args -r image:=/limo/depth_camera_link/image_raw -p objects_path:=[path_to_your_objects] -p gui:=false`.
* Try it out on LIMO with a real object!

 ## Task 4: Vision-based control
* Implement a simple vision-based controller so that the robot always aims at the centre of the detected object.
* Use one of the above detectors to provide the centre location of the object.
* Calculate the difference between the image centre and the object's location (it is sufficient to do that for the horizontal axis only).
* Publish a suitable velocity command (`cmd_vel`) based on the following different controllers:
  - Bang-bang controller: turn in place in the opposite direction to the sign of the calculated difference with a fixed velocity. Try out different speeds and observe the behaviour of the robot.
  - Bang-bang controller with hysteresis: for less reactive behaviour, introduce a "dead zone" where the robot only corrects its orientation if the difference exceeds a certain threshold. Again, try different combinations of threshold and speed values.
  - Proportional controller: adjust the speed of the robot based on the magnitude of the calculated difference. This would require some scaling parameter  (i.e. gain) to map the pixel difference into the speed values. Try out different values of the scaling parameter.

 ## Task 5: CNN-based object detection [optional]

Try out the above tasks but with a CNN-based object detector instead.

First, read about [YOLO](https://pjreddie.com/darknet/yolo/), and even the original [paper](https://pjreddie.com/media/files/papers/yolo_1.pdf).

* Clone a humble branch of the darknet_ros fork from our repository into your workspace `git clone -b humble --recursive https://github.com/LCAS/darknet_ros.git`
* Edit `darknet_ros/config/ros.yaml` to use the correct image topic, e.g.: 
    ```
      darknet_ros:
         ros__parameters:
            subscribers:
               camera_reading:
                  topic: /limo/depth_camera_link/image_raw
    ```
* Build the package: `colcon build --symlink-install`
* Source your workspace and run as `ros2 launch darknet_ros darknet_ros.launch`. Check the [darknet_ros](https://github.com/leggedrobotics/darknet_ros) repo for details on how the object information is being published.
* Adapt the detector into your vision-based controller.
