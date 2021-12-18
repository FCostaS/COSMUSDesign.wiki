The project has some custom messages that need to be installed initially. They were created to avoid unnecessary data bundling and thus generate potential bottlenecks in the network.

MATLAB 2020b works with ROS using Python 2.7 and Microsoft Visual C++ 2017, if these compilers are not installed on the machine, it will not be possible to install custom messages. Once these requirements are met, run the command:

```
$ rosgenmsg( fullfile(strcat(pwd,'\Custom_RosMsgs')) )
```
> Note: The rosgenmsg function is introduced in R2019b, for R2017a-R2019a versions use [this package](https://www.mathworks.com/matlabcentral/fileexchange/49810-ros-toolbox-interface-for-ros-custom-messages).

The **Custom_RosMsgs** folder contains custom messages for the control surfaces and communication network between aircraft. This command will generate a folder with the compiled messages, to be added to the MATLAB set, just execute the following commands.

```
$ addpath(strcat(pwd,'\Custom_RosMsgs\matlab_msg_gen_ros1\win64\install\m'));
$ savepath
$ clear classes
$ rehash toolboxcache
```
