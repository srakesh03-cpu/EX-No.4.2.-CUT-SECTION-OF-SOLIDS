# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

## STEP 1: Diamentions

- Base diameter: 90 mm
- Base thickness: 6 mm
- Stem diameter: 10 mm
- Stem height: 35 mm
- Bowl outside diameter: 60 mm
- Bowl height: 25 mm
- Wall thickness: 3 mm


## STEP 2. Create the circular base


1. Select the XY Plane.
2. Click Create Sketch.
3. Draw a circle centered on the origin.
4. Set the circle diameter to approximately 90 mm.
5. Click Finish Sketch.
6. Select Extrude.
7. Enter 6 mm.
8. Click OK.

   
## STEP 3. Create the stem


1. Select the top face of the base.
2. Click Create Sketch.
3. Draw a circle at the center.
4. Set its diameter to approximately 10 mm.
5. Click Finish Sketch.
6. Select Extrude.
7. Enter the stem height, for example 35 mm.
8. Set the operation to Join.
9. Click OK.


<img width="1176" height="597" alt="Screenshot 2026-12-02 211452" src="https://github.com/user-attachments/assets/95737a63-8102-43cb-be08-6fcce3ae9107" />


## STEP 4. Create the outside of the bowl


1. Select the XZ Plane.
2. Click Create Sketch.
3. Press L and draw a vertical construction line through the origin. This is the revolve axis.
4. Draw the bowl’s half-profile:
   - Start near the top of the stem.
   - Use a smooth arc or spline to create the rounded outside.
   - Continue upward and outward to the bowl rim.
   - Draw a horizontal line from the rim back to the center axis.
   - Close the profile along the center axis.
5. Add dimensions for the bowl height and radius.
6. Click Finish Sketch.
7. Select Create > Revolve.
8. Select the closed bowl profile.
9. Select the vertical construction line as the Axis.
10. Set the angle to 360°.
11. Set the operation to Join.
12. Click OK.


## STEP 5. Cut the inside of the bowl


1. Select the same XZ Plane again.
2. Click Create Sketch.
3. Draw the inner bowl profile:
   - Start on the center axis slightly above the bowl bottom.
   - Draw a smaller curved profile inside the outer bowl.
   - Finish at the inside edge of the rim.
   - Draw a line back to the center axis at the top.
   - Close the profile along the axis.
4. Make the inner profile approximately 3 mm smaller than the outside profile.
5. Click Finish Sketch.
6. Select Create > Revolve.
7. Select the inner profile.
8. Select the vertical centerline as the axis.
9. Set the angle to 360°.
10. Set the operation to Cut.
11. Click OK.
This creates the hollow bowl and leaves a wall thickness.

<img width="1206" height="567" alt="Screenshot 2026-12-02 211421" src="https://github.com/user-attachments/assets/8f7d24d8-3b3c-4e0c-9a12-ffe768bce361" />



## STEP 6. Add the rim


If the rim is too thin:
1. Select the top edge of the bowl.
2. Click Modify > Fillet.
3. Enter a small radius, such as 1–2 mm.
4. Click OK.
7. Finish the model
1. Apply a fillet to the base edge if required.
2. Use Inspect > Measure to check the dimensions.
3. Use Modify > Appearance to apply a material or color.
4. Save the design.
  





## INPUT:

![image](https://user-images.githubusercontent.com/113594316/199409656-c021c100-857a-4ae4-9752-9ae59465c9c2.png)

## OUTPUT:
<img width="1142" height="577" alt="Screenshot 2026-12-02 211332" src="https://github.com/user-attachments/assets/cc511bb8-c405-4c40-99a3-2f95e94f9449" />


## RESULT:
Thus, the cut section for solid model is created.


