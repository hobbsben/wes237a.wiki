Benjamin Hobbs and Brad Bi. Contact email is bhobbs@eng.ucsd.edu and zebi@eng.ucsd.edu.

[Home](https://bitbucket.org/bradbi1/team-b/wiki/Home)

[ASSIGNMENT 1 PROBLEM 3 Push button on GPIO with de-bounce](https://www.youtube.com/watch?v=VjZMTKZyi1Q)

[ASSIGNMENT 1 PROBLEM 4: Ultrasonic Sensor](https://www.youtube.com/watch?v=375FpHQOrA4)

[ASSIGNMENT 1 PROBLEM 6: Interrupt implementation of button and sensor](https://www.youtube.com/watch?v=eCBoWWo-Mng)

[ASSIGNMENT 1 PROBLEM 7: Step Motor Forward and Backwards](https://www.youtube.com/watch?v=HwYAihhZPP8)

[ASSIGNMENT 1 PROBLEM 8: Radar Station](https://www.youtube.com/watch?v=5Kkx-P2aWw)

Benjamin Hobbs and Brad Bi. Contact email is bhobbs@eng.ucsd.edu and zebi@eng.ucsd.edu.

[Home](https://bitbucket.org/bradbi1/team-b/wiki/Home)

[ASSIGNMENT 2 PROBLEM 4 Printing Text on oLED](https://www.youtube.com/watch?v=eMevpT2vSqY)

[ASSIGNMENT 2 PROBLEM 5 Radar Graphic oLED Screen](https://www.youtube.com/watch?v=sJAvePbw7sQ)

[ASSIGNMENT 2 PROBLEM 8 Integrate Sweeping oLED into Radar Program](https://www.youtube.com/watch?v=IAq_znuVtEA&feature=youtu.be)

[ASSIGNMENT 2 PROBLEM 4 Adding Compass to Radar Station](https://www.youtube.com/watch?v=G7oXGkoRv6o)

The priority scheduler just made up of three circular buffer with three priority levels (P1, P2, P3). The main loop just pops threads that are added to the queue for all three buffer from highest priority to lowest. Below are the main tasks need to run in my program, what priority I put them as, and a brief description why:

1. Push button Interrupt to Pause/Resume Program - P1 : This was made a priority 1 interrupt because we interpreted this button as something like a emergency stop button. Thus we made this higher priority over the rest of the event. When this button is press, all other actions are put on hold and makes sure nothing else executes when we expect everything to be paused.

2. Ultrasonic Distance Sensor Triggers - P2: All this interrupts and handlers were made priority 2. This is the most important automatically reoccurring event since this affects the accuracy of the display and the other systems. If this goes down or doesn't get run at the right time, things are bad. For example, the reading will not happen every 0.5 seconds as defined in spec, causing loss of coverage in our radar sweep. Another example is the processing of the distance data from the sensor. If this interrupt gets pushed back, the distance reading might be read wrongly.

3. Draw Detected Objects on oLED - P2: This is also made a P2 interrupt to make sure the proper graphics gets updated as soon as there is a reading. Since the oLED, is the only output to the user, if there is a measured object, this should get communicated as soon as possible in the right spot.

4. Draw moving pin/background - P3: This was made a P3 task since the graphic drawing isn't time sensitive. The moving pin and background don't have to be completely accurate and isn't time sensitive. If this gets delayed or stutters, the effect is minimal.

5. Move the motor - P3: This is a P3 task that will continuously run and re-add itself to the P3 queue after it  finishes every time. This is the base task and should always be running if there is nothing else ahead of it. However, this isn't as time sensitive and user-impacting like the other if it gets pushed back by other tasks.


Benjamin Hobbs and Brad Bi. Contact email is bhobbs@eng.ucsd.edu and zebi@eng.ucsd.edu.

[Home](https://bitbucket.org/bradbi1/team-b/wiki/Home)

[ASSIGNMENT 3 Mode 1: Location](https://www.youtube.com/watch?v=VUJB_ZV4IAE)

[ASSIGNMENT 3 Mode 2: Route](https://www.youtube.com/watch?v=LVRfPl0OYcA)

[ASSIGNMENT 3 Mode 3: Wander](https://www.youtube.com/watch?v=aP4JqMav4oI)

Benjamin Hobbs and Brad Bi. Contact email is bhobbs@eng.ucsd.edu and zebi@eng.ucsd.edu.

[Home](https://bitbucket.org/bradbi1/team-b/wiki/Home)

[ASSIGNMENT 4 Robot Wireless Control](https://www.youtube.com/watch?v=6r4jd3qHkXo)

WES 237A
TEAM B
Brad Bi / Ben Hobbs

# Project description #
** Name: Mailbot**
### Description: 
Line Follower Robot will be able to follow a set path up to a certain destination. Once it reaches that destination, it will know to stop and wait for a package. Upon reception of package, it will route its way back to the origin. Once it has successfully delivered its package to the origin, it will play a song to indicate the package is ready for pickup.

# Achievable milestones #
1. Set up the IR sensors to detect a line.
a.Set up robot to be able to follow a straight line once robot is placed on path.
b.Set up the robot to stop when detecting a “T” in the pathing.
c.Set up the robot to follow curvy lines.
d.Set up the robot to make sharper turns of  θ≤60°
	
2. Set up the Sonar sensor to detect the presence of a package.
a.Set up the robot to begin backtracking to origin once package received. 
b.Ensure that the robot will not stop until it has completed the route, regardless if it has received a package mid route.

3. Set up the robot to completely backtrack from route-end to route-origin following the line.
	
4. Have the robot play a song.
 a.Make the robot play the song only when robot has reached the origin.
 b.Make the robot play the song when the robot has received a package, and when it has reached the origin.
 c.Make the robot play different songs when receiving package and when reaching origin.

5. Robot decision making/ navigation
a.Set up the route to have a + and a T at minimum with 4 possible pick up locations. Be able to find the correct location and pick up package.
b.Ensure proper decision making protocol exists to find the package.
c.Memorize the correct/shortest route to come back to origin.	

 	
![Screen Shot 2018-03-03 at 11.02.34.png](https://bitbucket.org/repo/kMR8aag/images/1185725076-Screen%20Shot%202018-03-03%20at%2011.02.34.png)

# Planned approach / division of work #
Team B’s approach to the MAILBOT line following robot will be a two pronged approach: 
	
1. Establishing the sensors on the mbed. When the IR has detected the line, create conditions on what kind of data to send. In combination with this, make sure to check for stop markers and package receptions.  

2. Sending sensor data to iRobot and moving/playing music in accordance to mbed data sent.


Putting Together Mechanical components/ robot - Ben

IR sensor input- Brad

All Device Communication - Brad + Ben

Line Following Algorithm - Brad

End Node Processing - Ben

Intersection Processing ( T, +, k) - Ben + Brad

Route Tracking - Brad

Home Re-Routing - Ben

Code Merging - Brad


# Presentation Video: #
[Presentation Video](https://www.youtube.com/watch?v=E4kh7ZfIuWk)

# System Architecture Diagram #
![System Architecture-1.jpg](https://bitbucket.org/repo/kMR8aag/images/1420223099-System%20Architecture-1.jpg)

# Flow diagrams summary: #
![Flow.jpg](https://bitbucket.org/repo/kMR8aag/images/1492215960-Flow.jpg)

# Optional Features: #

## Stretch Goal 1:  Multiple paths ##
	
Set different paths differentiated by color. User will input correct color path. Robot will search between each path, and follow the correct one.
## Stretch Goal 2:  Memorizing Forward/Backwards pathing##
	
Have the robot following path forward from historic data, and also follow this path backwards upon receiving package. No line will need to be displayed for neither forward, nor backtrack path.
## Stretch Goal 3:  Email/Notification ##
	Have robot Email users when package has been delivered to origin.
## Stretch Goal 4: OLED ##
a.	“Searching for line”
b.	“Line Detected”
c.	“Package Received”
d.	“Backtracking”
e.	“Package Delivered”

# Equipment requirements #
For Equipment requirements, Team B has proactively purchased their own supplies. However, we are hoping to receive compensation. In combination with the IR sensors showed in the picture below, we also will be using the standard
1. iRobot
2. Mbed
3. RPI
4. Sonar Sensor