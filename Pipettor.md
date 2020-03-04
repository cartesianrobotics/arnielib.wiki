Tool to pipette common liquid from one place to the other.

Pipettor may be:
* [[Single-channel pipettor]]
* [[Multi-channel pipettor]]

# Electronics

Like other tools for Arnie, pipettor bear its own electronics based on Arduino Uno. As of 3/4/2020, it uses classic Arduino Uno form factor with USB micro.

# Firmware

Firmware is based on GRBL modified for Servo operation.

## Firmware commands used for pipettor

| Command | Description | Examples |
|------- | --------- | --------- |
| $H | Home | |
| G0 X{number} | Move plunger to specified position | G0 X0 - move to highest possible position; G0 X40 - move to the lowest possible position |
| M5 | Lower servo lever (Tip dropping off) | |
| M3 S90 | Raise servo lever (normal pipetting) | | 
| $110={number} | Set speed to {specified value}, 0-1000 | $110=750 |
| ? | Immediately return current status | |
