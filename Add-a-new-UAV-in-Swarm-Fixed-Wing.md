# ROS launcher configuration

First, access the ROS launcher **~/catkin_ws/aircraft_gazebo/launch/cessna_swarm.launch**. When opening the file, there will be some sections of code in <group> *** </group>. It is in this part that the characteristics for the respective model of the aircraft are inserted.

```
<!-- UAV 1 -->
  <group ns="/uav1">

      <!-- Load the URDF into the ROS Parameter Server -->
      <param name="/uav1/robot_description" command="cat $(find aircraft_models)/cessna_c172/model.sdf"/>

      <!-- Run a python script to the send a service call to gazebo_ros to spawn a URDF robot -->
      <node name="sdf_spawner" pkg="gazebo_ros" type="spawn_model" respawn="false" output="screen"
            args="-sdf -model uav1 -param robot_description -x 0 -y 0 -z 0.1"/>

      <node pkg="aircraft_communication" name="Client" type="Client.py" output="screen"> </node>
      <node pkg="aircraft_communication" name="Odometry" type="Odometry.py" output="screen"> </node>
  </group>
```

To add a new aircraft, it is only necessary to copy this section, using the same name that was defined in **ns**. The aircraft name is standardized in the form **uav + ID**, as the **aircraft_communication** package uses the aircraft's numbering **ID** to properly associate the aircraft and the odometric data of neighboring aircraft.

You can define the initial position of the aircraft (X_0, Y_0, Z_0) in the sdf_spawner node, which takes the form **-x** X_0 **-y** Y_0 **-z** Z_0.

# Simulink model update
Once the new aircraft is added to the simulator, just add its respective block in the Simulink model. To do this, initially, one of the existing blocks is copied (drawn in red).

![](https://i.ibb.co/Wt0FX3H/simulink-blockswarm.png)

> Note: You can download this model example here for MATLAB 2020b.

Then access the ROS Communication block. It is in this block that the ROS topics settings are located.

![](https://i.ibb.co/YjCm2PX/send-receive-simulink.png)

> Note: Make sure you have run the command ``` roslaunch aircraft_gazebo cessna_swarm.launch ```

In MATLAB, modify the Publish/Subscribe settings. For each block, select the topics /cmd_control_surfaces, /ground_truth/Odometry and /Communication of the respective ID added aircraft.