# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :29/11/2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
## Step 1: Sketch the base plate:

Open Autodesk Fusion and start a new design.
Click Create Sketch and select the XY (top) plane.
Draw two circles of Ø36 mm with their centres on the horizontal axis, one on each side of the origin.
Draw a concentric Ø16 mm circle inside each Ø36 mm circle for the holes.
Draw two tangent lines joining the top and bottom of the outer circles, then trim the inner arcs to form the slot shape.
Apply tangent and symmetry constraints, then click Finish Sketch.

<img width="1089" height="405" alt="Screenshot 2026-11-27 160604" src="https://github.com/user-attachments/assets/07c32272-c5f1-4706-8c78-94af7de20d31" />


## Step 2: Extrude the base plate:

Select the outer profile (leaving the two holes unselected) and use the Extrude command.
Enter the thickness as 9 mm and choose New Body.
Click OK. The slotted plate with two holes is created.
Start a new sketch on the top face of the plate and draw a rectangle using the 2-Point Rectangle tool for the vertical block.

<img width="1649" height="686" alt="Screenshot 2026-11-27 160623" src="https://github.com/user-attachments/assets/009880ac-a079-4e4d-a460-3fbe580a656e" />


## Step 3: Extrude the vertical block and sketch the lug:

Extrude the rectangle upward to form the vertical block and choose Join.
Create a sketch on the front face of the block.
Draw the tapered lug outline with angled lines meeting a rounded end, and add a circle at the centre of the rounded end for the hole.

<img width="1264" height="922" alt="Screenshot 2026-11-27 160643" src="https://github.com/user-attachments/assets/c7a48c03-26fa-43fb-a75f-3fcd862f2f57" />


## Step 4: Extrude the lug:

Finish the sketch and click Extrude.
Select the lug profile and enter -10 mm as the distance.
Choose Join so the lug merges with the block. The hole is cut through the lug.

<img width="1233" height="852" alt="Screenshot 2026-11-27 160652" src="https://github.com/user-attachments/assets/ce084d88-317a-4d55-8772-c295ad1aab44" />


## Step 5: Sketch the boss circle

Create a sketch on the top face of the lug.
Draw a circle concentric with the hole, slightly larger than the lug end, to form the ring around the hole.
Finish the sketch.

<img width="1269" height="823" alt="Screenshot 2026-11-27 160709" src="https://github.com/user-attachments/assets/9e293397-c3ec-4242-8e16-2341d3641fe8" />


## Step 6: Extrude the boss

Use Extrude on the ring profile and give it the required height.
Choose Join. The raised cylindrical boss with the through hole is formed.

<img width="1194" height="936" alt="Screenshot 2026-11-27 160729" src="https://github.com/user-attachments/assets/5d808f01-7186-49a0-83f5-19950dba9580" />


## Step 7: Draw the line for the rib

Create a sketch on the side face of the block (or a mid-plane).
Draw a line from the top of the block down to the edge of the base plate. This defines the slope of the triangular rib.

<img width="1197" height="938" alt="Screenshot 2026-11-27 160744" src="https://github.com/user-attachments/assets/f32c8674-52fd-46be-b03b-0033905daa35" />


## Step 8: Create the triangular rib (final model)

Complete the right triangle profile for the rib and finish the sketch.
Click Extrude, enter a small thickness, and choose Join.
The final component is obtained: slotted base plate with two holes, vertical block, tapered lug with boss, and a triangular rib.
<img width="1086" height="877" alt="Screenshot 2026-11-27 160755" src="https://github.com/user-attachments/assets/fbf2136b-c18c-4a73-9112-414df76fb9dd" />


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

## Output:
<img width="975" height="728" alt="image" src="https://github.com/user-attachments/assets/d304fe0e-e9fc-406a-a934-10f13826d0cd" />



## RESULT: 
Thus, the 3D model is created from given isometric drawing.


