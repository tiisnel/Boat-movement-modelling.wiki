Welcome to the Boat-movement-modelling wiki!

This wiki is a summary of my school-project research: how to simulate boat movement on water, and how to control its movement.
It is divided into three parts: First two parts are for creating my own environment(first part is acceleration and braking, while second parts add  steering) and third part switches to school provided environment, and focuses more on actually directing the boat to desired location.
Those boat models are not tested in real life and thus might be inaccurate!

# Boat model(ling)
in folder 'Simulink'

First part: creating environment


## Theory

The goal was to create Simulink environment, where boat can move or stop, depending directly on movement inputs given to it at any timestamp. For simplicity, the environment is infinite and does not contain any objects to collide boat with.

### Acceleration

A rowing boat is moved in the water by strokes of the oars. [1] Each stroke creates both a forward and lateral force. In the beginning, I did not focus on the turning the boat yet, so only the propulsive force is important. To find this, I found online statistics about the force made by oars [2].
![force/angle](https://www.rowinginmotion.com/wp-content/uploads/Screenshot_2014-08-05-22-23-38.jpg) 

By knowing the force, it is easy to find boat acceleration. (a=F/m)[3] and integrating the result gives speed or double integration: location.
### Friction

There are a lot of forces, that are stopping boat’s movement [5], but for standard sized and speed rowboat, the most important should be the skin friction force.  It is calculated using the formula F=(c*p*v^2)/2*A, [6] where c is a constant, p is the density of water, v is the speed of the body (boat), and A is the contact area between the body and the water. Since the density of the water and the shape of the boat remain almost constant, the formula can be simplified: F=C*v^2.

### Friction accuracy

The given resistance model is not very convenient for realistic simulation of the boat's motion, because the quadratic dependence on the speed means that as the speed approaches zero, the resistance becomes essentially non-existent, which is why the boat never stops. Also, varying the coefficient C allows changing only the maximum speed of the boat, and to influence the acceleration at the same maximum speed, the mass should be affected or accept that, depending on the mass of the used boat, the boat may stop immediately or maintain a lower speed for a very long time. Therefore, I also added a constant resistance with significantly lower (at high speeds) force to my model, which should make the output more realistic.

## Simulink modelling

### Model units
I used the Repeating Sequence block to simulate the force exerted by the oars [2]. Since in reality the oar pull is very fast (estimated to be about a second for the pull + a second for the recovery cycle, [7]) but Simulink allows only full seconds to be considered as its time unit, the model is created with the calculation that every hundred time-units corresponds to one second in the real world. Therefore, to get the correct output (velocity m/s and position(m(x,y))) in the simulation, the mass of the boat must also be specified as a hundredfold value (params.m in matlab file). NB! For the model to work (generate the input quantity correctly), the step length of the system must be fixed at one unit.[8]

### Recovery cycle
Since there must also be a recovery time between each oar stroke, I converted the input signal to discrete signal and fed it to an N-sample switch, which outputs 101 timestamps (the length of one stroke) of the initial signal and then switches to a zero signal. When the output is a zero signal, however, the timer works, counting numbers up to one hundred. It then resets itself and resets the output of the previous circuit to show the original signal again. It is possible to change the length of the pause by changing the amount that the timer adds to itself with each repetition (the 2nd practicum control system calculates it by itself. You can specify the minimum value in the parameters file with the min_paus variable). Since the initial signal is continuous and does not depend on the zero signal shown in between, it can in theory be at any value during the switchback. To avoid this, instead of the initial signal, I display a delayed signal (Variable Time Delay) in the output, the value of which increases by one every time the timer value differs from zero. If the delay of the signal becomes greater than the length of the signal itself, the delay can be reset, so it is not necessary to give the delay block a lot of memory space (the length of the paddle stroke is enough).  
![Single oar movement](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/oarstroke.png)
![boat acceleration](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/accceleration.png)

## Boat movement
In this model, after some experiments, it seemed most reasonable to use the formula F=〖10*v〗^2+1 to calculate the drag force. In this case, the average maximum speed of the boat remains approximately at the real (measured in professional competitions) top speed (about 5 m/s) [9] and also remains stationary for a reasonable time. Since the direction of the boat's movement is also affected by the rotation of the boat itself in space (measured in relation to the x-axis), I consider that the forward force generated by the oars acts in the direction of the boat's nose, and the corresponding transformations must be made to obtain the real direction of movement: speed*sin(angle) gives the speed y- in the direction of the axis and multiplying by the cosine gives the force in the direction of the x-axis. [10] As an example, the following images show the speed and position change of the boat in a situation where the boat travels for 20 seconds in the positive direction of the Y-axis.
![speed over time of stroke](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/speed.png)
![Boat moving straight](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/strightmoving.png)

At this point the boat is not yet moveable as there is only one oar and its perpendicular force isn’t calculated. Now, it would be pretty easy to add wind, waves or other extra forces(at least if they are constant over time). But, as the next goal is to make boat drivable, those forces would soon become problematic: especially for stopping the boat at given spot.

# Adding movement
## Theory
![Coordinates from rower standpoint](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/self_coords.png)
![force to movement](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/force_angle.png)


In order to describe the motion of the boat, I created a temporary coordinate system centered on the observed rower. With normal technique, the right oar moved by him should move from -60 to 40 degrees during the stroke. [2] At each position, the oar pushes the water in one direction (angle + 90) and the boat moves with the same force in the opposite direction (angle -90). [11]
 
Since the boat is moving backwards relative to the rower, it makes sense to convert these angles so that the force driving the boat forward is positive. To do this, I multiply the coordinate axis by -1. For each oar position, the resulting force vector can be resolved into x- and y-axis forces. Then all co-directed forces can be added together, leaving only the co-axial main forces. They can then be converted into motion vectors in the environment according to the angle of the boat with respect to the x-axis, and the resulting vectors can be reduced to x- and y-directions again.

The fact that a real boat cannot move sideways in the water is also important here (except in case of very strong environmental effects). Therefore, the boat must try to turn so that the movement is towards the bow of the boat. The rotation of the boat results from the fact that the lateral force acting on the boat does not pass through the center of mass of the boat. [12] Although this feature causes the boat to spin, it has no effect on the amount of forward displacement of the boat. [13]

![center of mass: rotation](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/CenterOfPercussion2.svg/1024px-CenterOfPercussion2.svg.png) 
## Back to Simulink

### Movement relative to boat
I created two subsystems from the previously discussed rowing function, the output of which are the forces exerted on the boat. (One for each oar; lateral forces indicated as opposite). I also had to add a system that would know what position the oar is currently in. For this purpose, I added a clock to the system, from the current value of which I subtracted the delay time of the corresponding oar signal. Since one oar pull consists of 101 timesteps, I got the current state of this stroke, using the rem block, whose output is the remainder of the oar position signal when divided by 101. Then I found out the actual forces moving the boat (respectively direct and lateral) from the product of the sine or cosine of the direct and sideways forces.

### Movement relative to the environment
It is possible to combine the forces in the same direction reaching from the output of both paddles. For equal inputs, this would mean that the forces along the x-axis would cancel out. Since the boat does not always move directly in the positive direction of the y-axis, both forces had to be resolved into components again (now into forces acting on the environment) according to the angle of the boat. Then the forces in the same direction can be added together again. (NB! Since Matlab / Simulink does not calculate the value of the pi() function exactly, it may happen that when the boat moves parallel to one axis, a very small, but still noticeable, regular lateral force occurs with sufficient magnification.)
Further, the calculation of the boat's acceleration, speed and change of position works analogously to the simpler one oar model. Since the input force of the boat is greater due to the simultaneous operation of two oars, the drag force formula with a higher coefficient was also suitable: F=20*v^2. Boat rotation is also included here. To do this, I assumed that due to the position of the rower and the length of the oar, the average lateral force is about 0.3 m away from the center of mass of the boat. Thus, by multiplying the corresponding force and its shoulder [14], I can find out the rate of change of the angle of the boat (rad/s). Since in this model one second corresponds to one hundred timesteps, the obtained value must be divided by another hundred and only then can the value of the current angle of the boat be updated.

Steering
As general ideas for moving boat should remain the same, regardless of exact physic implementation, this function is better described in part 2. Here are more info about choosing specific parameters.
First, it is necessary to check whether the boat is steerable at all. For that, I made a simple test  model with only one oar working from standing start.

![360 degree test turning](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/steertest.png)  
As of can be seen, the boat will remain making small circles around itself and is fully steerable. Then, by modifing pauses between oar strokes, for both oars separately, it should be possible to reach any destination.
Since the distance required for the boat to stop depends directly on the speed at the moment of stopping rowing, I chose 20 meters as the allowable error. In this case, a boat running at full speed will stop shortly after crossing the real destination, but a boat moving more slowly may stop much earlier. When testing the model, I used initial coordinates that are a few hundred meters away from the destination, so it may be necessary to increase the total length of the simulation time when testing longer distances.

![Error in stop range](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/stop.png) 
In this example image, the boat will stop a bit after reaching destination. For more precision, there could be implemented function to move oars backward, and redo the overdriven distance backwards.

![After passing target, boat should turn around](https://github.com/tiisnel/Boat-movement-modelling/blob/main/images/turnangle.png)
The second image shows that model understands, that directly after passing the destination, the turning error is now 180 degrees. However boat is close enough that it will not try to repair the mistake and is just waiting for full stop.


# Second part

In folder 'c juhtprogramm'
Given model: bmdl.cpp + bparams.h;
my solution: juhtimismudel.cpp

The model provided is simple: boat input force is a directly time-independent quantity that can only be changed through the control system. Also, the boat is not affected by any force perpendicular to the direction of movement and the rotation of the boat is caused only by the difference in input forces and the moment of inertia arising from the position of the rowers in the boat (the input force does not pass through the center of mass). Thus, such a boat has the ability to rotate around itself, without actually moving (doing small circles).

## Stopping
As the model is purely theoretical, there is no time delay for communication. It means that boat current co-ordinates, as well as co-ordinates of destination are known to everybody in each timestep. There was a plan to import the system to tinyOS and make it to connect two microcontrollers representing oars, but there was not enough time in the course for that.

This model setup allows to measure distance to desired location easily with Pythagoras theorem: D=√(〖(X-Xok)〗^2+〖(Y-Yok)〗^2 ), where D = distance left, X and Y are representing boat current location and Xok, Yok are standing for desired location.
Testing model on straight line movement, showed that the boat will stop at right place, if last input was given about 1 unit length before destination. Depending on exact initial speed, the exact stopping place might vary a bit, but is always closer than the start of “no input stopping strategy”. As the goal was to get less than 20-unit mistake, this strategy works well enough.  

## Steering
To find correct steering angle, it is necessary to know destination direction from boat as well as boat current movement direction. As the given environment model does not make any checks for boat current location, it needs to be translated back to 0..360 degree range for better calculations.

While my first version(commented out) worked with each 90 degrees section separately, but is actually covered by c++ atan2() function.

The model is supposed to work with standing start, and with infinite time, The program terminates only if the boat is staying still close enough to its destination. For my self-made physics version there is a bug if boat initial position is about 180 degrees wrong as both oars want to start working, resulting in abnormally long angle correction time.

Program is also printing out after each time unit:  X“(x-coordinate of the boat); "Y" (y-coordinate of the boat); "t" (angle of the boat relative to the x-axis); "need(s)" (the angle the boat is missing to reach the spot); "error" (distance of the boat from the desired end point); "A" (the force exerted on the first oar) and "B" (the force exerted on the second oar).


# Materials used in this research:


* [1] http://eodg.atm.ox.ac.uk/user/dudhia/rowing/physics/basics.html   
* [2] https://www.rowinginmotion.com/designing-measurement-system-rowing-force-power-oar/ 
* [3] http://zonalandeducation.com/mstm/physics/mechanics/forces/newton/mightyFEqMA/mightyFEqMA.html  
* [4] http://vfedun.staff.shef.ac.uk/Integration%20and%20Differential%20Equations/ACS123_lecture_4.html  
* [5] https://en.wikipedia.org/wiki/Ship_resistance_and_propulsion   
* [6] https://en.wikipedia.org/wiki/Skin_friction_drag   
* [7] https://www.concept2.com/service/monitors/pm3/how-to-use/understanding-stroke-rate   
* [8] https://se.mathworks.com/matlabcentral/answers/338902-repeating-sequence-error  
* [9] https://en.wikipedia.org/wiki/List_of_world_records_in_rowing  
* [10] https://www.dummies.com/education/science/physics/how-to-find-vector-components/  
* [11] https://pdfs.semanticscholar.org/2311/bc69fcefdfc9f589fbcbafa333d851b6b7db.pdf  
* [12] https://en.wikipedia.org/wiki/Center_of_percussion   
* [13] https://physics.stackexchange.com/questions/147870/will-an-object-rotate-when-we-apply-a-force-to-it 
* [14] https://en.wikipedia.org/wiki/Torque      
* [15] http://www.cplusplus.com/reference/cmath/atan2/   
* [16] https://ubuntuforums.org/showthread.php?t=2395629 

