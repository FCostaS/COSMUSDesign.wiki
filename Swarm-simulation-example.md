First, download the project in:

```git clone https://github.com/FCostaS/FixedWing-Autopilot.git```

Access main.m and define the parameters of the aircraft simulation and control algorithm.

```
%%% Waypoints parameters

%%% Swarm parameters
Altitude_ref = 500;

% variables to be set
p_swarm.is_active_migration = 1;
p_swarm.is_active_arena = 0;
p_swarm.is_active_spheres = 0;
p_swarm.is_active_cyl = 0;

p_swarm.nb_agents = 5; % number of agents
p_swarm.r = 150; % max radius of influence - metric distance
p_swarm.max_neig = 5; % max number of neighbors - Topological distance
p_swarm.r_coll = 5; % radius of collision

% Olfati-Saber parameters
% coefficients for velocity matching
p_swarm.c_vm = 3;
p_swarm.a = 1;
p_swarm.b = 5;
p_swarm.c = (p_swarm.b-p_swarm.a)/(2*sqrt(p_swarm.a*p_swarm.b));
p_swarm.delta = 0.2;
p_swarm.k = 2;

% obstacle parameters
p_swarm.r0 = 10;
p_swarm.lambda = 1; % (0,1]
p_swarm.c_pm_obs = 5;
p_swarm.c_vm_obs = 3;

% wall parameters
p_swarm.d_arena = 1.5000;
p_swarm.c_arena = 10;
p_swarm.n_spheres = 3;
p_swarm.n_cyl = 14;
p_swarm.spheres = [-70 70 0; 50 50 200; 5 5 5; 50 50 50];
p_swarm.x_arena = [-100   100; -100   100; -100   100];
p_swarm.cylinders = [];

% % Reference values
p_swarm.d_ref = 60; % Inter-agent distance
p_swarm.v_ref = 39; % Speed
p_swarm.max_a = 60; % Velocity bounds for the agents
p_swarm.max_v = 45; % Acceleration bounds for the agents
```

Now, run the simulation with command
```
sim_time = '500'
dt = '0.01';
out = sim('SIL_Autopilot', 'StartTime', '0', 'StopTime', sim_time, 'FixedStep',dt);
```
> Note: Make sure you have run the command ```roslaunch aircraft_gazebo cessna_swarm.launch```. You can download this Simulink model [here](http:/).

**[Insert VIDEO Here]**

For data analysis of swarm task, click [here](https://github.com/FCostaS/Swarm-Fixed-Wing/wiki/Swarm-navigation-task-analysis).