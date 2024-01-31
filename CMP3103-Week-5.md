

Besides the following tasks, make sure you have caught up with all the previous tasks. 

**IMPORTANT:** You are expected to bring your source code from the previous workshop(s) to every workshop again. Also you are expected to take your own notes, e.g. about the commands you use, how things worked, etc, and have them available for every session. The workshops are successively building on top of each other. You need the knowledge from the previous workshops to engage in this one. It is strongly advised to store all your coding after every session. Best recommendation for this to use a source code repository, free to use from various providers, such as http://github.com or https://bitbucket.org/, for instance.

# Tasks for this week:

## Task 1 Control to reference pose

![Control to reference pose](control_pose.png)
- It is required to reach the target position where the final orientation is not prescribed, hence the direction of the reference position  $\Phi_r(t) = arctan\frac{y_{ref}-y(t)}{x_{ref}-x(t)},  \omega(t) = K_1(\Phi_r(t)-\Phi(t))$
      $\mathbf{v(t)} = K_2\sqrt{((x_{ref}(t)-x(t))^2 + (y_{ref}(t)-y(t))^2)}$

## Task 2 Control to reference pose via an intermediate point

![Control to reference pose](intermediate_direction.png)    
- Intermediate point is determined by $x_t = x_{ref} - r\;cos(\Phi_{ref}), $ $y_t = y_{ref} - r\; sin(\Phi_{ref})$, where the distance from the reference point to the intermediate point denoted r
- If distance between current and intermediate position $\sqrt{(x-x_t)^2+(y-y_t)^2} < d_{tol}$, where term $d_{tol}$ depicts threshold, robot starts controlling to reference point 


## Remarks
* This is the last of the mini tasks, so make sure you complete this and you really fully understand what the code you produced does. From now on, you will be working towards your individual assignment. Make sure you read the assessment brief again and ask anything unclear as soon as possible.
