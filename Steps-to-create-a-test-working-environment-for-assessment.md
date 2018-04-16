# These are the steps to create the assessment workspace

1. `mkdir -p catkin_ws/src`
2. `cd catkin_ws/src`
3. `catkin_init_workspace`
4. `git clone https://github.com/lcas/teaching.git`
5. `cd teaching`
6. `git checkout indigo-devel` (in 2018, use `fixed_test` instead of `indigo-devel`)
7. `catkin_make -C ../.. --pkg uol_turtlebot_simulator`
8. `source ../../devel/setup.bash`
9. `roslaunch uol_turtlebot_simulator object_search_test.launch`