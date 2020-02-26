
# Coursework Assignment 19/20

Make sure you read the [assignment brief and CRG on Blackboard](https://blackboard.lincoln.ac.uk/webapps/blackboard/content/listContent.jsp?course_id=_144384_1&content_id=_2652606_1) and understand it. Ask the module team if anything is unclear!

The assignment is meant to be challenging and open-ended. 
 There is no single "correct" solution you need to find, there are very many. You should be innovative and creative to devise algorithmic solutions that can solve the problem given, and you will be rewarded for good ideas and a coherent, comprehensive concept and implementation. 
Remember: The actual robot performance (i.e., if it reaches the goal in time) is only a very small fraction of your mark. More important is that you submit working code, make clever use of the robot's sensing capabilities, and overall present a coherent solution. You should focus on a well-thought-out solution and be confident in understanding and presenting it. 

To facilitate the search for the goal square the mazes feature some blue marker tiles along the best (correct) path. You can detect them in your solution to guide the robot. The blue colour, therefore, can help you to devise an optimal/faster solution, but please note that it is not required to use them! 
It is **strongly recommended** to initially complete a simple solution to the problem (ignoring the additional hints). Don't worry if your robot takes long or even doesn't reach the destination. It is not required to use the colours. There are plenty of resources available on the web giving you ideas on how to solve a maze problem. Only you need to avoid driving onto red squares.

## Simulation Environments

For the coursework assignment, 3 solvable mazes have been generated and released. 
* Your solution should work on all of them as it will be tested in one of them chosen randomly (or even yet another one with the same characteristics).
* Hence, don't devise solutions specific to anyone specific maze. Your solution must be generic!

Here is how to launch the simulation environments for the 3 different mazes:

### Maze 1
 `roslaunch uol_turtlebot_simulator maze1.launch`

### Maze 2
 `roslaunch uol_turtlebot_simulator maze2.launch`

### Maze 3
 `roslaunch uol_turtlebot_simulator maze3.launch`