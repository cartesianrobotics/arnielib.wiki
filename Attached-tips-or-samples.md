Some tools may have certain parts attached to them. For example, pipette may have tips attached, gripper may have sample grabbed in. Naturally, the length of a tool with a something in it will be longer than the empty tool. This should be accounted for when planning for movements.

This is managed with function tool.getStalagmyteCoord(). The function returns modified stalagmyte coordinates as if the tool was calibrated while having that thing attached to it. Since all other functions try to use stalagmyte coordinates, that automatically adjusts all other coordinates.

The function rack.calcRackCenterFullCalibration(tool) returns calibration accounted for extra thing sticking out of the tool.

