If you want to analyse the performance of a single Cessna 172 during the navigation task to visit the waypoints, you can run the following command:

```
$ roslaunch cosmus_gazebo cessna172_spawn.launch
```
And run, in Simulink, the model and parameters script start_Cessna172.m in the "COSMUS_gnc/Cessna172" folder. 

### Example

Waypoints:

> 1: X =  1000   Y = -1000

> 2: X = -1000   Y =  1000

> 3: X =  1000   Y =  1000

> 4: X = -1000   Y = -1000