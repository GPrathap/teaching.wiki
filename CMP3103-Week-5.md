

Besides the following tasks, make sure you have caught up with all the previous tasks. 

**IMPORTANT:** You are expected to bring your source code from the previous workshop(s) to every workshop again. Also you are expected to take your own notes, e.g. about the commands you use, how things worked, etc, and have them available for every session. The workshops are successively building on top of each other. You need the knowledge from the previous workshops to engage in this one. It is strongly advised to store all your coding after every session. Best recommendation for this to use a source code repository, free to use from various providers, such as http://github.com or https://bitbucket.org/, for instance.

# Tasks for this week:

## Task 1 Control to reference pose

![control_pose](https://github.com/GPrathap/teaching/assets/7587302/94401091-4791-428c-ab48-3f9c1caa2b53)

- To achieve the target pose without specifying the final orientation, the direction of the reference orientation can be determined using the formula $\Phi_r(t) = \arctan\frac{y_{\text{ref}}-y(t)}{x_{\text{ref}}-x(t)}$. The control commands necessary to reach the target pose can then be computed as follows:

     $\omega(t) = K_1(\Phi_r(t)-\Phi(t))$

     $\mathbf{v(t)} = K_2\sqrt{((x_{ref}(t)-x(t))^2 + (y_{ref}(t)-y(t))^2)}$



## Task 2 Control to reference pose via an intermediate point

![intermediate_direction](https://github.com/GPrathap/teaching/assets/7587302/a09a4763-9dae-43d9-b8be-9c96b83a94c0)

- The intermediate point is calculated using the formulas $x_t = x_{\text{ref}} - r \cos(\Phi_{\text{ref}})$ and $y_t = y_{\text{ref}} - r \sin(\Phi_{\text{ref}})$, where $r$ represents the distance from the reference point to the intermediate point. If the distance between the current position and the intermediate position, given by $\sqrt{(x-x_t)^2+(y-y_t)^2}$, is less than the threshold $d_{\text{tol}}$, the robot initiates control towards the reference point (Task 1).


## Remarks

* This is the last of the mini tasks, so make sure you complete this and you fully understand what the code you produced does. From now on, you will be working towards your individual assignment. Make sure you read the assessment brief again and ask anything unclear as soon as possible.
