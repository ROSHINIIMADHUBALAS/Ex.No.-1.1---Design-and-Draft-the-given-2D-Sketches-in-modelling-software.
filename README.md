# Ex.No.-1.1 – Design and Draft the Given 2D Sketches in Modelling Software
# Date: 28/11/26
```
ROSHINII MADHUBALA S
26007010
```
## AIM : 
  
To create a fully constrained 2D sketch and 3D model of the given mechanical component using Autodesk Fusion according to the specified dimensions and geometric relationships


## SYSTEM REQUIREMENTS :
 
* Operating System: Windows 10/11 (64-bit) or macOS 
* Software: Autodesk Fusion (Educational / Commercial License)
* Input Devices: Standard Keyboard, 3-Button Mouse / Precision Trackpad
* Hardware: Minimum 8 GB RAM, Dedicated Graphics Card with OpenGL 4.5 support

## PROCEDURE

### Step 1: Document & Workspace Setup

- Open Autodesk Fusion and create a new design file.
- Ensure active units are set to Millimeters (mm) under Document Settings in the Browser Tree.
- Click Create Sketch from the Solid toolbar and select the XY Plane (Front Plane).
<img width="246" height="422" alt="Screenshot 2026-11-28 193902" src="https://github.com/user-attachments/assets/4039152d-d3ea-4db6-a90e-6c1a1d5b4e09" />


### Step 2: Establish Origin & Center Construction Lines

- Select the Line Tool (L) and enable Construction (X) in the Sketch Palette.
- Draw a vertical construction line passing through the Origin (0,0), extending upward and downward.
- Draw a horizontal construction line passing through the Origin (0,0).

### Step 3: Draw Center Hub Features
<img width="452" height="487" alt="Screenshot 2026-10-11 173044" src="https://github.com/user-attachments/assets/ef3d993a-4eba-4d20-8247-f7b7935d30ea" />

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
<img width="358" height="400" alt="Screenshot 2026-11-28 232053" src="https://github.com/user-attachments/assets/a6c9cc89-c476-4fd5-8a98-436d437bbcf6" />

### Step 6: Trim & Finalize Sketch

- Select the Trim Tool (T) and remove all excess internal arc segments to yield a clean, closed planar profile.
- Verify that all sketch lines turn black, indicating that the sketch is fully constrained.
- Click Finish Sketch in the top-right corner of the canvas.
  


### Step 7: 3D Extrusion


- Select Create > Extrude (E) from the Solid toolbar.
- Select the closed planar face profile, excluding all inner hole cutouts.
- Set Direction to Symmetric (or One Side) and enter the desired plate thickness (e.g., 10 mm).
- Set Operation to New Body and click

<img width="331" height="360" alt="Screenshot 2026-11-28 232214" src="https://github.com/user-attachments/assets/89bacc84-9647-40da-99be-bc9c3db46207" />



## OUTPUT
<img width="827" height="752" alt="Screenshot 2026-10-08 140045" src="https://github.com/user-attachments/assets/17028600-c699-4263-9b17-238b9c104fac" />

<img width="767" height="615" alt="Screenshot 2026-10-08 095623" src="https://github.com/user-attachments/assets/5a00cbcb-8cfe-45ca-a10f-3d1efd089867" />
ROSHINII MADHUBALA S
26007010

## RESULT

Thus, the given sketch was drawn and drafted using Autodesk Fusion 360.
