tested using standard completion maze and slightly edited completion maze
[link to photo maze](https://docs.google.com/document/d/1iPzWr__jbqtcDYE3rXRjC5-32vKc9BXJX1u02B1Rk1E/edit?usp=sharing)
please note the blue lines on the maze were white for the testing, they are blue in the image to show what was changed

robot completed both edited maze and original maze
robot completely ignored the first edited line, indicating the its turning logic of going left whenever possible is working
robot completely ignored second edited line for same reasons.

important note
during the tests when the robot reached the bottom right corner it did one of two things: it either went left straight away, seeing both directions to turn and correctly choosing left. or it missed the left turn at first, went right, reached the dead end, turned clockwise until it saw the white line again and then correctly went down the path to the finish. this means some inconsistencies due to the exact same piece of maze leading to two different outcomes. ( tomas has said similar situations for the same part of the maze) however, even when the robot did go wrong it was able to recover.

possible solution: robot often follows the white line parallel but not directly on top of it. if there is a was to make the robot stay more precisely on the line (perhaps increasing how much it turns when not exactly on the line) it will be more centered and will see intersections more accurately instead of a bias towards whatever side