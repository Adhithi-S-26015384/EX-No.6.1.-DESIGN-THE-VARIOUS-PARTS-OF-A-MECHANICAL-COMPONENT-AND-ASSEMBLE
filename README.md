# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 25-11-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE: 

1. Launch Fusion 360 and create a new design

   <img width="557" height="546" alt="image" src="https://github.com/user-attachments/assets/6ce923b6-0b58-4414-85c4-e4596956ca9f" />

2. Open the design settings and switch the design type from Parametric (Part
Design) to Hybrid.

<img width="297" height="157" alt="image" src="https://github.com/user-attachments/assets/6fb899ea-86a2-4507-bda5-967a7c2920a8" />



### 3. Base plate:

   ● Select the Top plane and begin a new sketch.
    
   ● Referring to the front view of the drawing, sketch the outline of the
     plate using the Line tool.

   <img width="486" height="396" alt="image" src="https://github.com/user-attachments/assets/b00ccbc3-032e-4681-992c-cd060cd4a583" />

   ● Input the given dimensions: 30.3 mm, 14.1 mm and 17.6 mm.
   
   ● Sketch the small mounting holes as circles of 3 mm diameter and
position them as per the dimensions in the drawing.

  ● Sketch a single circle of 17 mm diameter at the centre

  <img width="327" height="313" alt="image" src="https://github.com/user-attachments/assets/0608457e-85d3-4e0a-b1b0-ce529b86e4d2" />

  ● Apply the remaining dimensions and constraints (horizontal, vertical,
concentric, etc.) until the sketch is fully defined, then select Finish
Sketch.

  ● Extrude the sketch by 3 mm, matching the other parts so that every
part has the same thickness.

<img width="378" height="432" alt="image" src="https://github.com/user-attachments/assets/87b9260d-1164-4bea-9364-b77c3d9a2e9f" />




### 4. Gear: 

● Begin a new sketch on the Top plane and draw a circle at the centre
point.
● Navigate to Utilities → Add-Ins → Scripts and Add-Ins and execute
the Spur Gear script.

<img width="667" height="62" alt="image" src="https://github.com/user-attachments/assets/cec5f67c-82ae-41ff-96c4-69258717c493" />


<img width="523" height="286" alt="image" src="https://github.com/user-attachments/assets/0cc19e8c-90c0-4b86-80ea-0d9e8760af72" />

● Enter these values: Module: 1.125, Thickness: 3 mm, Root fillet
radius: 0.1 mm, Centre hole diameter: 3 mm

● Generate the gear and position it correctly over the plate.

● Finish the sketch and extrude the gear by 3 mm.




### 5. Gear arm:

● Begin a sketch on the Top plane.

● Sketch an arm that starts from the gear profile and extends to the
round end on the opposite side.

● Draw a circle at the free end of the arm. The distance between the
two hole centres should be 31 mm.

● Create a hole of 3 mm diameter at this free end.

● Extrude by 3 mm and set the operation to New Component.



### 6. Connecting link:

● Begin a sketch on the Top plane.

● Sketch a straight link using the Line tool.

● Draw a circle at each end. The distance between the hole centres is
31 mm.

● Make the diameter of one circle 7 mm and the other 3 mm

● Connect the two circles with lines to form the body of the link.

● Extrude by 3 mm and set the operation to New Component.




### 7. Clamp (gripping finger):

● Begin a sketch on the Top plane.

● Sketch a 10 mm circle for the rounded base and a 3 mm circle at the
opposite end. The centre-to-centre distance is 22 mm.

● Using the Line tool, draw the slanted gripping portion at an angle of
157.65°.

● Complete the outline with lines and arcs. The overall length is 34.39
mm.

● Extrude by 3 mm and set the operation to New Component.




### 8. Assembly:

● In the Browser panel, review each body.

● Right-click and select Create Components from Bodies to convert
each body into a separate component.

● Set the main plate as the base component and ground it.

● Align the centre hole of the gear with the mounting hole on the plate.

● Attach the link through its corresponding holes.

● Use the Joint command to connect the parts. Apply a Revolute joint
to the parts that rotate (gear, link, clamp) and a Rigid joint to the
parts that remain fixed.

<img width="462" height="548" alt="image" src="https://github.com/user-attachments/assets/60ba31dc-cef2-4b0c-b286-8163100fac9b" />



9. Select the revolute joint on the gear and use Drive Joints to rotate it. Verify
that the gripper opens and closes smoothly without any parts colliding.


10. Select each component and go to Modify → Appearance. Assign
aluminium or steel and apply different colours to the base plate, gear, links
and clamps.


11.Go to the file option, click new and then click Drawing, and create the
drawing sketches.

## OUTPUT: 

<img width="585" height="362" alt="image" src="https://github.com/user-attachments/assets/94c147e1-f0d7-44be-880b-2df72563915d" />


<img width="530" height="377" alt="image" src="https://github.com/user-attachments/assets/13ce529b-7648-420d-8213-3d3fc0b98838" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
