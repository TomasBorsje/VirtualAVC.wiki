# Testing & Results

## Example Test Case

Use this test case as a template for your own test cases. Write what is being tested here.

### Results

[1 June] : Results of this test here.

## Test Case: Robot encounters the white line

In this test case, the robot encounters the white line it is meant to follow. What happens?

### Results

[11 June] : It 'bounces' along the white line using the waddle method and follows it completely.

[15 June] : In core it follows the line and works its way to the end well. 

[15 June] : Tested core code in completion to see what happens, it went round in a loop from the start to the first dead end over and over.

[17 June] : Tested Tomas' completion code and the robot went off the maze and kept going at the second intersection.

[17 June] : Tested my (Rose) edits to Tomas' completion code. Didn't work the first 3 times and kept going off the maze at the same place, the second intersection and then kept going off the map. The fourth edit worked and got the robot to the end. More testing is required to make sure the robot does make it to the end more times.

## Test Case: Robot encounters an obstacle

In this test case, the robot encounters an obstacle on the course. What happens?

### Results

[11 June] : No obstacles encountered yet, at least in core. More testing required.

[16 June] : In core when duck is near the white line it is drawn to the white surrounding the duck, making it become stuck.

[19th June] : challenge robot currently gets stuck on its first 180 degree turn in the challenge maze. I tested changing the turning ratio to see if this would solve the issue. default ratio is one motor only turns 0.4 as times as much as the other to turn. I tested values from 0.2 to 0.7. using values 0.2 and 0.3 the robot was able to get around the corner however it would turn far to early into the next corner and would get stuck. using large values such as 0.7 meant the robot would not even complete the turn and would just run into the wall. I think the solution is to implement a recovery method if the robot gets stuck in the same position for multiple cycles. the recovery should make the robot move backwards and then turn left until it finds the left wall?

[17 June] : No obstacles encountered yet for completion. More testing required

## Test Case: Robot starts off the line 

In this test case, the robot starts moving when it isn't on the white line. What happens?

### Results

[16 June] : In core if the robot starts off the white line with the white line still visible in the camera view, it turns and moves towards the white line and then completes the course like normal.

[16 June] : In core if the robot starts off the white line and doesn't have the white line in its camera view, with the same y value as its original starting position, it moves it a straight line and then senses the white on the duck picture and moves towards it.

[17 June] : Not tested yet for completion. Testing required.

## Test Case: edited completion maze

## results: 
[17th June]: tested using standard completion maze and slightly edited completion maze   
[link to edited maze](https://docs.google.com/document/d/1iPzWr__jbqtcDYE3rXRjC5-32vKc9BXJX1u02B1Rk1E/edit?usp=sharing)
please note the blue lines on the maze were white for the testing, they are blue in the image to show what was changed
robot completed both edited maze and original maze robot completely ignored the first edited line, indicating the its turning logic of going left whenever possible is working robot completely ignored second edited line for same reasons.
important note during the tests when the robot reached the bottom right corner it did one of two things: it either went left straight away, seeing both directions to turn and correctly choosing left. or it missed the left turn at first, went right, reached the dead end, turned clockwise until it saw the white line again and then correctly went down the path to the finish. this means some inconsistencies due to the exact same piece of maze leading to two different outcomes. (Tomas has said similar situations for the same part of the maze) however, even when the robot did go wrong it was able to recover.

possible solution:
robot often follows the white line parallel but not directly on top of it. if there is a was to make the robot stay more precisely on the line (perhaps increasing how much it turns when not exactly on the line) it will be more centered and will see intersections more accurately instead of a bias towards whatever side

## Challenge Testing

Testing challenge code

### Results

[19 June] : Tested challenge code. It got stuck on the first U bend. So I altered the code a bit and got it going around the first bend and then got stuck on the second. It was getting stuck by running into the corner at the top. It now gets stuck going around the bend.
[19 June] : Tweaked and tested challenge code multiple times. Robot can pass the first corner and then the first bend, but gets too close to the 2nd bend line to cross around it. Although the robot is not visually touching the line, SFML considers it a collision - possibly due to poor collision detection? ![Collision](https://cdn.discordapp.com/attachments/715037753116721194/723430300214100039/unknown.png) Collision\
[19 June] : Tweaked robot yet again to make it attempt to center itself in the hallway it is travelling down.
It seems to do this averagely well but still cannot make the second bend. It is still considered to be colliding with the wall. Changing turn rates, wall detection areas & ratios does not help the robot pass the second bend.

[19 June]: Tested challenge code and it got stuck at the same point as when Tomas tested it.
