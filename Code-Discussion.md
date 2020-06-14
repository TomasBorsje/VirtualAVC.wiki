## Algorithm used by the robot

What possible algorithms could we use to detect the white line and react accordingly?

* Get the average Y coorindate of any white pixels in the robot's camera. (HSV Saturation > ~95). Turn either the right or the left motor more/less depending on how far the average pixel is from the middle height of the camera. ~Tomas

Most discussion is on a google doc: `https://docs.google.com/document/d/128oOSQ2hzfmJ_QiiKFmtFxNPc0ZGYNqJtyCzMtPo0zg`

* PID explanation. uses a ratio to decide turning based on how far the camera is away from the centre of the white line (error). but also factors in previous error values to further smooth the 'wobble'. (eg: if the error is small. but the sign of the error has just changed (the robot has done too much turning right and now has just started turning left again) it will overcompensate how much left turning is being done. im not sure this will even be required but if the robot wobbles too much its a possibility

* completion problem: 90 degree turns. solution: don't only scan a horizontal line in the middle off the photo. also scan vertical lines on either side. then when a vertical line picks up a white line at the same time as the middle line then you can work out the exact distance until the robot needs to turn 90 degrees (I think its 75 pixels from the middle of the image to the middle of the robot)

* completion problem: multiple pathways. 
1. solution: always turn left if multiple/no paths are available. hierarchy: 
if path is straight: go forward
if path has right turn and doesn't have left turn: turn right
else: turn left
2. Alternative solution, turn left hierarchy:
If path has left turn, turn left.
If no path presented turn around. 
If no cross section move forward.
This method was previously used in comp112/comp102 to solve a maze problem and so can be applied to challenge with little changes.
Note: uses horizontal line detection as previously mentioned.

remember to move the robot forward (75 pixels?) before turning
* challenge problem: multiple pathways. solution: same as completion but with walls instead of a path hierarchy: 
if path has walls on both sides but no wall in front: go forward
if path has walls to the left and in front: turn right
else: turn left
remember to move the robot forward (75 pixels?) before turning
* challenge problem: no path. solution: read wall sides either using vertical line same as completion or by using multiple, staggered horizontal lines
* possible challenge problem: if robot is wobbling camera wont see both walls in one photo. solution: as all directions are 90 degrees, make the robot move straight forward until it sees a wall in front. then make it do a 360 so it can see where every wall is/isn't. then use the turning hierarchy mentioned earlier. and repeat
*alternate solution: make it hug the left wall always. 