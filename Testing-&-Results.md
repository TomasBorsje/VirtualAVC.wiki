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

## Test Case: Robot encounters an obstacle

In this test case, the robot encounters an obstacle on the course. What happens?

### Results

[11 June] : No obstacles encountered yet, at least in core. More testing required.

[16 June] : In core when duck is near the white line it is drawn to the white surrounding the duck, making it become stuck.

## Test Case: Robot starts off the line

In this test case, the robot starts moving when it isn't on the white line. What happens?

### Results

[16 June] : In core if the robot starts off the white line with the white line still visible in the camera view, it turns and moves towards the white line and then completes the course like normal.

[16 June] : In core if the robot starts off the white line and doesn't have the white line in its camera view, with the same y value as its original starting position, it moves it a straight line and then senses the white on the duck picture and moves towards it.
