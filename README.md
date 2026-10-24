# Ex.No.-1.1 – Design and Draft the Given 2D Sketches in Modelling Software
```
ROSHINII MADHUBALA S
26007010
```
## AIM

To create a fully constrained 2D sketch and 3D model of the given mechanical component using Autodesk Fusion according to the specified dimensions and geometric relationships.

## REQUIREMENTS

### SYSTEM REQUIREMENTS

- Operating System: Windows 10/11 (64-bit) or macOS
- Software: Autodesk Fusion (Educational / Commercial License)
- Input Devices: Standard Keyboard, 3-Button Mouse / Precision Trackpad
- Hardware: Minimum 8 GB RAM, Dedicated Graphics Card with OpenGL 4.5 support

## PROCEDURE

### Step 1: Document & Workspace Setup

- Open Autodesk Fusion and create a new design file.
- Ensure active units are set to Millimeters (mm) under Document Settings in the Browser Tree.
- Click Create Sketch from the Solid toolbar and select the XY Plane (Front Plane).
- <img width="601" height="788" alt="Screenshot 2026-10-08 143226" src="https://github.com/user-attachments/assets/a276720e-e86d-4e14-bbb6-c580d93c2118" />


### Step 2: Establish Origin & Center Construction Lines
<img width="601" height="788" alt="Screenshot 2026-10-08 143226" src="https://github.com/user-attachments/assets/92e3265f-9b20-4f34-ba67-018948043f47" />


- Select the Line Tool (L) and enable Construction (X) in the Sketch Palette.
- Draw a vertical construction line passing through the Origin (0,0), extending upward and downward.
- Draw a horizontal construction line passing through the Origin (0,0).

### Step 3: Draw Center Hub Features

- Disable Construction (X).
- Select the Center Diameter Circle Tool (C), snap to the Origin (0,0), and draw two concentric circles:
  - Inner Circle: Ø 40 mm
  - Outer Circle: Ø 66 mm
- **Internal Spline Detail:**
  - Draw a circle of radius R6 mm (Ø 12 mm) with its center placed on the Ø 40 mm inner circle circumference.
  - Select Create > Circular Pattern, set the R6 mm circle as the object, select the Origin (0,0) as the Center Point, and set Quantity to 6.
  - Use the Trim Tool (T) to remove interior intersecting segments to complete the central cutout profile.
  - <img width="431" height="552" alt="Screenshot 2026-10-08 143300" src="https://github.com/user-attachments/assets/16272e7a-cf38-4652-8dee-7c317575c8a4" />


### Step 4: Position and Sketch Bosses

**Top Boss:**
- Dimension upward from the Origin (0,0) by 65 mm to locate the top center point.
- At (0, 65), draw two concentric circles:
  - Inner hole: Ø 20 mm
  - Outer profile: Ø 32 mm (R16 mm)

**Bottom Center Boss:**
- Dimension downward from the Origin (0,0) by 50 mm (26 mm + 24 mm).
- At (0, -50), draw two concentric circles:
  - Inner hole: Ø 10 mm
  - Outer profile: Ø 20 mm (R10 mm)

**Bottom Side Bosses (Left & Right):**
- Specify a horizontal distance of 47 mm on both sides of the vertical centerline.
- Specify a vertical distance downward from the Origin by 26 mm.
- At the left point (-47, -26) and right point (47, -26), draw two sets of concentric circles:
  - Inner holes: R7 mm (Ø 14 mm)
  - Outer profiles: R10 mm (Ø 20 mm)
  - <img width="751" height="717" alt="Screenshot 2026-10-08 143318" src="https://github.com/user-attachments/assets/634ca8f9-4291-4ce6-8020-92030b289ccf" />


### Step 5: Create Connecting Tangent Arcs & Fillets

**Upper Outer Transition Arcs (R64):**
- Select Create > Arc > 3-Point Arc to draw arcs on the left and right sides connecting the top outer circle (Ø 32 mm) to the center hub outer circle (Ø 66 mm).
- Apply a Tangent Constraint between each arc and its adjacent circles.
- Use the Dimension Tool (D) to set the radius to R64 mm on both sides.

**Center-to-Side Boss Fillets (R20):**
- Draw arcs connecting the outer boundary of the central hub (Ø 66 mm) to the outer boundaries of the left and right side bosses (R10 mm).
- Apply Tangent Constraints to both ends of each arc and set the radius dimension to R20 mm.

**Side-to-Bottom Fillets:**
- Right Side Transition: Add a tangent arc connecting the right side boss (R10 mm) to the bottom center boss (R10 mm) and set its radius to R10 mm.
- Left Side Transition: Add a tangent arc connecting the left side boss (R10 mm) to the bottom center boss (R10 mm) and set its radius to R20 mm.

### Step 6: Trim & Finalize Sketch

- Select the Trim Tool (T) and remove all excess internal arc segments to yield a clean, closed planar profile.
- Verify that all sketch lines turn black, indicating that the sketch is fully constrained.
- Click Finish Sketch in the top-right corner of the canvas.
- <img width="988" height="482" alt="Screenshot 2026-10-08 143338" src="https://github.com/user-attachments/assets/da262068-e75d-47f5-b70f-357b0e0ba4e9" />


### Step 7: 3D Extrusion
<img width="612" height="252" alt="Screenshot 2026-10-08 143355" src="https://github.com/user-attachments/assets/47e10f1f-3115-402b-b9ce-e14536d5811d" />

- Select Create > Extrude (E) from the Solid toolbar.
- Select the closed planar face profile, excluding all inner hole cutouts.
- Set Direction to Symmetric (or One Side) and enter the desired plate thickness (e.g., 10 mm).
- Set Operation to New Body and click OK.
- <img width="431" height="552" alt="Screenshot 2026-10-08 143300" src="https://github.com/user-attachments/assets/4a3c5abe-ea29-425d-b5a1-7ca5496f0b09" />


### Step 8: Use Sketch Modifying Features

Use sketch-modifying features such as Cut, Trim, Mirror, Move, and other relevant tools to edit the sketch.

### Step 9: Use Inspect Feature to Measure Dimensions

Use the Inspect feature to measure the dimensions of the sketch and verify that they match the specified values.


### Step 10: Finish the Sketch

After finishing the sketch, click the Finish Sketch option to finalize the sketch.



### Step 11: Switch to Drawing Mode and Plot the Sketch in ISO Standard

- After finishing the sketch, switch to Drawing mode.
- Create a drawing from the design.
- Select the appropriate drawing sheet and place the required views.
- Generate the isometric view according to ISO standards and add the necessary dimensions.



## SKETCHS
<img width="767" height="615" alt="Screenshot 2026-10-08 095623" src="https://github.com/user-attachments/assets/99ce28a3-1684-4017-bdfe-1d270bb56172" />



## OUTPUT
<img width="827" height="752" alt="Screenshot 2026-10-08 140045" src="https://github.com/user-attachments/assets/15ec6837-832b-4ce4-98bb-42b7ab3c9c06" />



## RESULT

Thus, the given sketch was drawn and drafted using Autodesk Fusion 360.
