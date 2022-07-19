If you want to analyse the performance of a single Cessna 172 during the navigation task to visit the waypoints, you can run the following command:

```
$ roslaunch cosmus_gazebo cessna172_spawn.launch
```
And run, in Simulink, the model and parameters script start_Cessna172.m in the "COSMUS_gnc/Cessna172" folder. 

## Example

Waypoints:

1. Waypoint 1
- X = 1000
- Y = -1000

2. Waypoint 2
- X = -1000
- Y = 1000

3. Waypoint 3
- X = 1000
- Y = 1000

4. Waypoint 4
- X = -1000
- Y = -1000

### Simulation Video


### Graphs
> Trajectory
<img width="300" src="https://github.com/FCostaS/COSMUSDesign/blob/main/graph_examples/Trajectory.png">

> Altitude and Velocity
<img width="300" src="https://github.com/FCostaS/COSMUSDesign/blob/main/graph_examples/Airspeed_error.png">
<img width="300" src="https://github.com/FCostaS/COSMUSDesign/blob/main/graph_examples/Altitude_error.png">

> Errors
<img width="300" src="https://github.com/FCostaS/COSMUSDesign/blob/main/graph_examples/Pitch_error.png">
<img width="300" src="https://github.com/FCostaS/COSMUSDesign/blob/main/graph_examples/Roll_error.png">
<img width="300" src="https://github.com/FCostaS/COSMUSDesign/blob/main/graph_examples/Yaw_error.png">