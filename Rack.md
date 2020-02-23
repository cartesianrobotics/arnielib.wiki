Arnielib treats anything that is installed at the [[floor slot]] as a rack.

![Rack schema](https://drive.google.com/uc?export=view&id=1SeIALEGirnv_R0ne9L8K6gLZLGy75WkF)

Handled by a [[class rack]]. 

May contain a [[sample]]. A sample is anything that can be in a rack:
* A [[mobile tool]]
* A [[test tube]]
* A [[pipettor tip]]
* A [[bottle]]

Rack have positions for a samples. Positions may be 2d-matrix organized (each position has column and row coordinates), or random organized (not implemented yet).

Examples:
1. A pipettor tool that is resting in its own rack. The pipettor tool is considered a [[sample]], a rack is a rack with 1 column and 1 row.
2. Magnetic rack with 2 rows and 8 columns, each sample position is designed for 1.5 mL eppendorf tubes
3. Tip box for 1000 uL pipettor tips; has 8 rows and 12 columns; the tips are considered [[sample]]s.