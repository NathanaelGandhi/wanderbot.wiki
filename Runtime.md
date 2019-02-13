### Start the simulator
```
roslaunch turtlebot_gazebo turtlebot_world.launch
```
### Control node
```
./src/red_light_green_light.py cmd_vel:=cmd_vel_mux/input/teleop
```
### Range ahead node
```
./src/range_ahead.py
```
### Wander node
```
./src/wander.py cmd_vel:=cmd_vel_mux/input/teleop
```

#### Using a different sim
```
sudo apt install ros-kinetic-turtlebot-stage 
export TURTLEBOT_STAGE_WORLD_FILE="/opt/ros/indigo/share/turtlebot_stage/maps/stage/maze.world"
export TURTLEBOT_STAGE_MAP_FILE="/opt/ros/indigo/share/turtlebot_stage/maps/maze.yaml"
roslaunch turtlebot_stage turtlebot_in_stage.launch
./src/wander.py cmd_vel:=cmd_vel_mux/input/teleop