## Setting ROS in Ubuntu

Setting up ROS communication between MATLAB/Simulink and Gazebo is simple. On Ubuntu, use the ```hostaname -I``` command to get the IP address of the ROS master. Then, using the address obtained, execute the commands:

```
echo "export ROS_MASTER_URI=http://X.X.X.X:11311" >> ~/.bashrc
echo "export ROS_HOSTNAME=X.X.X.X" >> ~/.bashrc
```
> Note: X.X.X.X is the IP address obtained with the hostname command.

Close the bash terminal and open it again to validate these settings.

## Setting ROS in Simulink

In Simulink, the configuration can be done directly in the graphical interface. Access Simulation > ROS Network

![](https://i.ibb.co/ZX11Zvy/Simulink-ROS.png)

A new windows will open, insert ROS Master IP and press OK.

![](https://i.ibb.co/LNfY8L2/Simulink-ROS2.png)



