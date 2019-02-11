# Running wanderbot
Start the simulator
```
roslaunch turtlebot_gazebo turtlebot_world.launch
```
Control node
```
./src/red_light_green_light.py cmd_vel:=cmd_vel_mux/input/teleop
```
Range ahead node
```
./src/range_ahead.py
```
Wander node
```
./src/wander.py cmd_vel:=cmd_vel_mux/input/teleop
```
