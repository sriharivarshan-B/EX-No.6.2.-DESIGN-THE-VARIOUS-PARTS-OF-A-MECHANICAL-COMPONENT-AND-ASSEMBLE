<h1 align="center">EX No.6.2. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE</h1>

## AIM:

To design the various parts of a mechanical component and assemble it using a bottom-up approach, then convert it into the orthographic view.

## REQUIREMENTS:

1.  Autodesk Fusion 360
2.  Windows 10
3.  4 GB of RAM (integrated graphics recommend 6 GB or more)
4.  2.5 Mbps or faster download; 500 Kbps or faster upload

## COMMANDS USED:

**ALIGN:**

With the Align tool, you can line up, space out, or organise chosen  
elements, annotations, tags, and text along a specified axis. In addition, the Arrange feature automatically positions your tags tidily around the current view. The Autodesk Revit Align plug-in helps you work faster when creating detailed drawings that contain many annotations. Simply pick a few elements, and the Align tool will organise them for you.

**DERIVE:**

Bring design elements, including Components, Bodies, Sketches, Work geometry, Flat patterns, or parameters, into your design from a different one. Whenever the source design is modified, the imported elements are updated to match.

Name: Sri Harivarshan B  |  Roll Number: 26018662

---

**MOVE:**

Shifts the chosen face, body, sketch, or construction geometry by a set distance or angle. Pick the objects you want to change, then enter the distance or angle. To relocate the manipulator, use Set Pivot.

## PROCEDURE:

1.  Start Autodesk Fusion 360 and navigate to the Create Sketch option. Before starting the 3D design, change the workspace from Part Design to Hybrid Design.

<img width="592" height="665" alt="fig_01" src="https://github.com/user-attachments/assets/6cbbb30f-a531-4649-a792-70ebc9462f92" />


2.  Component 1 (Base): Select the Top Plane and click Create Sketch. Using the 2-Point Rectangle tool, draw a rectangle measuring 47 mm × 50 mm. Apply the dimensions with the Sketch Dimension tool, then hit Finish Sketch.

---

3.  Activate the Extrude command, choose the rectangular profile, and input 6 mm as the value. Under the Operation option, select New Component and click OK. The seat is now complete.

<img width="312" height="463" alt="fig_02" src="https://github.com/user-attachments/assets/034cf7a8-f190-481a-b4f4-a2c5341f6092" />


4.  Component 2 (Left side – Back Post and Rear Leg): Select the Left Plane and click Create Sketch. Using the Line tool, draw the side profile of the back post and rear leg as one continuous shape. Apply the dimensions indicated in the drawing: 40 mm (leg height), 6 mm (width), and 40 mm and 56 mm (back post height).
5.  Use the Fillet tool with R2 and R3 to round the upper corners of the back post. Click Finish Sketch.

---

<img width="652" height="726" alt="fig_03" src="https://github.com/user-attachments/assets/d385f78c-0166-45fc-81ef-71f8a0f6f064" />


6.  Activate Extrude, choose the profile, and input 6 mm as the value. Select New Component and click OK.
7.  Slots: Select the component's inner face and click Create Sketch. Draw a 4 mm × 4 mm rectangle positioned 20 mm above the seat. Then draw a second 4 mm × 4 mm rectangle 16 mm above the first one. Click Finish Sketch.

---

<img width="407" height="502" alt="fig_04" src="https://github.com/user-attachments/assets/18f185a5-d61a-46ad-923a-47615e6bedd8" />


8.  Activate Extrude, choose the two rectangles, and set Operation to Cut with a 4 mm depth. Click OK. The ladder slats will be inserted into these slots.
9.  Component 3 (Right side – Back Post and Rear Leg): Select the Right Plane and click Create Sketch. Repeat the same steps as for the left side, using identical dimensions and R2 and R3 fillets. Using New Component, extrude the profile by 6 mm.
10. Repeat the slot-making process to cut two 4 mm × 4 mm slots on the inner face.

---

11. Component 4: Select the Front Plane and click Create Sketch. Draw a 35 mm × 4 mm rectangle, then click Finish Sketch.
12. Activate Extrude and input 4 mm as the value. Select New Component and click OK.
13. In the Browser panel, select the slat component, then press Ctrl + C and Ctrl + V to create the second slat. Position it correctly using the Move command.
14. Component 5 (Front Legs): Select the Front Plane and click Create Sketch. Using the dimensions from the drawing, draw a 6 mm × 40 mm rectangle. Click Finish Sketch.
15. Activate Extrude and input 6 mm as the value. Select New Component and click OK.
16. Select the front leg component, then press Ctrl + C and Ctrl + V to create the second front leg.
17. Assembly: Open the Assemble menu and select Joint. Pick the two faces to be connected, for example the end face of a slat and the slot face on the back post. Set Joint Type to Rigid and click OK.

---

<img width="362" height="527" alt="fig_05" src="https://github.com/user-attachments/assets/19845f26-fe31-4af3-8088-d84fccf80cb2" />


18. Repeat the same process to connect the seat, rear legs, front legs, and the two slats. Make sure every component is fixed correctly and stays in place.
19. Final Drawing: Once the assembly is finished, switch to the Drawing workspace and prepare the drawing in ISO standard format. Insert the front, side, and isometric views along with their dimensions. Review all the views, then save the final drawing.

---

<img width="327" height="437" alt="fig_06" src="https://github.com/user-attachments/assets/05f645e1-269a-474e-b714-b578cc590d2d" />


## INPUT:

<img width="1077" height="586" alt="fig_07" src="https://github.com/user-attachments/assets/64642daf-41b7-4dd1-a1a3-cc696ac7f57a" />


---

## OUTPUT:

<img width="822" height="732" alt="fig_08" src="https://github.com/user-attachments/assets/581722c0-2ff9-404e-b12d-ee42d5cba293" />


---

<img width="1502" height="1067" alt="fig_09" src="https://github.com/user-attachments/assets/df23c54d-f4a4-42ee-8e6b-50a7458d6e3b" />


RESULT:  
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done.
