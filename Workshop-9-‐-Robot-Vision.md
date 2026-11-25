[//]: # (## Preliminaries)

[comment]: # ( First, synchronise your fork with the main repository on GitHub \(`Sync fork`\) as some structural changes were made and new files were added. Then clone or pull the repository to your local PC and re-open it in the dev container using VSC. Rebuild the updated packages `colcon build --symlink-install`, and source the workspace `source install/setup.bash`.)

## Task 1: Colour detection

 * The tutorial package provides the [detector_basic.py](https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/cmp9767_tutorial/detector_basic.py) node which demonstrates how to subscribe to LIMO's image topics, perform colour thresholding and object detection. To test the node, run the simulator and insert a coloured object (e.g. a red *Cricket ball*) from the object library in Gazebo and place the object in front of the robot. You might need to move the robot and the ball manually into a location with more free space around. Then run your detector node from a different terminal window. You should see the debug windows visualising the image processing pipeline. The node outputs the detected objects as the `/object_polygon` topic.

 * Place more objects around and note the change in the detector's output. Try out different colours of the objects and adjust the range of the RGB colour filter accordingly. To change the colour of the simulated objects, right-click on the object and select "Edit model". In the Model Editor, right-click on the object again and select "Open Link Inspector". In the Visual tab, select the visual/Material/Scrip/Name field and change its value to a different Gazebo material (e.g. Gazebo/Green). Click OK, save the model as `unit_sphere_green` for example and close the Model Editor. Restart the simulator if needed. See the following [list](https://wiki.ros.org/simulator_gazebo/Tutorials/ListOfMaterials) for more information about the Gazebo materials.

 * Try out the object detector on a real robot. You will need to change the subscribed image topic to `/camera/color/image_raw` as this differs from the simulation and adjust the colour range in the RGB colour filter.

## Task 2: Object detection
* Use the simulation scenario with some objects present in front of the robot as above.
* Install the [find_object_2d](https://github.com/ros2-gbp/find_object_2d-release) package: `sudo apt-get install ros-humble-find-object-2d`. Then run the application as `ros2 run find_object_2d find_object_2d image:=/limo/depth_camera_link/image_raw`. "Train" an object detector (simply mark a rectangular area of the image to indicate the object's binding box) and save the model (i.e. a simple image) into a directory. Inspect the `objects` topic (see [find_object_2d](http://wiki.ros.org/find_object_2d)) and see if you can find the size and location of the object.
* Compare the detection robustness against the colour detector from the previous task.
* Try running the node in a non-interactive mode with your saved model: `ros2 run find_object_2d find_object_2d --ros-args -r image:=/limo/depth_camera_link/image_raw -p objects_path:=[path_to_your_objects] -p gui:=false`.
* Try it out on LIMO with a real object!

### Compare the detectors

Test the colour detector and `find_object_2d` on the same object under the
following conditions:

- Close to and further from the camera.
- At the centre and near the edge of the image.
- Fully visible and partially obscured.
- Against a background with a similar colour.

For each condition, note whether each detector finds the object, misses it,
or detects something else. Try a textured object as well as a plain coloured
one. Which detector performs better in each situation, and why?

 ## Task 3: Vision-based control
* Implement a simple vision-based controller so that the robot always aims at the centre of the detected object.
* Use one of the above detectors to provide the centre location of the object.
* Calculate the difference between the image centre and the object's location (it is sufficient to do that for the horizontal axis only).
* Publish a suitable velocity command (`cmd_vel`) based on the following different controllers:
  - Bang-bang controller: turn in place in the opposite direction to the sign of the calculated difference with a fixed velocity. Try out different speeds and observe the behaviour of the robot.
  - Bang-bang controller with dead-zone: for less reactive behaviour, introduce a "dead zone" where the robot only corrects its orientation if the difference exceeds a certain threshold. Again, try different combinations of threshold and speed values.
  - Proportional controller: adjust the speed of the robot based on the magnitude of the calculated difference. This would require some scaling parameter  (i.e. gain) to map the pixel difference into the speed values. Try out different values of the scaling parameter.

### Test what happens when the object is lost

1. Run your controller and allow the robot to turn towards the object.
2. Obscure or remove the object from the camera's view.
3. Observe what the robot does when detections stop arriving.
4. Modify the controller to publish zero velocity if no detection has been
   received for a short period.
5. Make the object visible again and check that the robot resumes centring it.

What might happen if the robot continues to use the last detected position?

## Task 4: CNN-based object detection [optional]

Try out the above tasks but with a CNN-based object detector instead. Keep your simulator (or the real robot) running.

First, read about [YOLO](https://pjreddie.com/darknet/yolo/), and even the original [paper](https://pjreddie.com/media/files/papers/yolo_1.pdf).

* Clone a humble branch of the darknet_ros fork from our repository into the `src` folder of your workspace `git clone -b humble_cpu --recursive https://github.com/LCAS/darknet_ros.git`
* Edit `darknet_ros/config/ros.yaml` to use the correct image topic (`/limo/depth_camera_link/image_raw` for the simulated and `/camera/color/image_raw` for the real robot), e.g.: 
    ```
      darknet_ros:
         ros__parameters:
            subscribers:
               camera_reading:
                  topic: /limo/depth_camera_link/image_raw
    ```
* Build the package: `colcon build --symlink-install`
* Source your workspace `source install/setup.bash` and run the node as `ros2 launch darknet_ros darknet_ros.launch.py`. Check the [darknet_ros](https://github.com/leggedrobotics/darknet_ros) repo for details on how the object information is being published.
* Adapt the detector to your vision-based controller from the previous task.




## Custom simulated worlds (Obsolete - Refer to the Localization's [workshop](https://github.com/LCAS/CMP9767/wiki/Workshop-7-%E2%80%90-Localisation#task-2---build-your-custom-world))

This task is designed to help you create custom simulated scenarios needed for the assessment. The package now contains a folder called `worlds` which contains a simple custom-made Gazebo world called [`custom_world.world`](https://github.com/LCAS/CMP9767/blob/main/src/cmp9767_tutorial/worlds/custom_world.world) which you can use it with the simulated limo robot by running the following command: `ros2 launch limo_gazebosim limo_gazebo_diff.launch.py world:=src/cmp9767_tutorial/worlds/custom_world.world`.)

You can easily create your own worlds in the Gazebo simulator (to run it, simply type `gazebo` in the command line), starting from scratch. To test that functionality, add several objects to the scene and then save the world in the `src/cmp9767_tutorial/worlds` folder. Relaunch the robot simulator with your newly created world to test that everything works as expected.)   


