## Algorithm used by the robot

What possible algorithms could we use to detect the white line and react accordingly?

* Get the average Y coorindate of any white pixels in the robot's camera. (HSV Saturation > ~95). Turn either the right or the left motor more/less depending on how far the average pixel is from the middle height of the camera. ~Tomas

Most discussion is on a google doc: `https://docs.google.com/document/d/128oOSQ2hzfmJ_QiiKFmtFxNPc0ZGYNqJtyCzMtPo0zg`
