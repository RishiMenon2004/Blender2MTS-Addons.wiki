# Instructions:

## 1. Installation
  
  ### 1.1. Installing the addon

  > NOTE: Please note that this will not work on any version above 2.79! 
  
  1. File —> User Preferences —> Add-ons
    
  2. On the bottom of the window, click on "Install Add-on from file"
    
  3. Select the "mts_collision_exporter_2-79.py" file and click install

## 2. Using the addon
  
  ### 2.1. Navigating to the panel
    
  1. Create a cube
    
  2. Go to the "Object Properties tab"
      
   ![2.79](https://i.imgur.com/mhNyV1f.png)
  
  3. Scroll down until you find the "MTS/IV Collision Properties"
      
   ![2.79](https://i.imgur.com/ZT8fYVj.png)
   
  ### 2.2. Making collisions
    
  1. With the cube selected click on the "Collision" checkbox, in the "Collision Box Properties" sub-panel, to set it as true. 
    There you go! You have a cube marked as a collision box
    
  2. Set the collision box's properties as you wish.
    
  3. Scale the cube to your liking. If the X and Y dimensions are not the same, the box will automatically be divided into boxes the size of whichever side is shorter.

     [OR]
          
     Scale the cube to cover the area you want, and set the subdivision width and height to subdivide the cube into multiple collision boxes of that size, that span the covered area
    
  4. If you want the boxes to be on a diagonal, rotate the cube in the desired direction, please make sure this operation is done in OBJECT MODE and not in EDIT MODE
    
  5. Click on "Export Collisions" and save the file (I hope you know what to do after this)
    
  ### 2.3. Making doors
  
  1. With the cube selected click on the "Door" checkbox, in the "Door Collision Properties" sub-panel, to set it as true. Now you have a cube marked as a door box
    
  2. Set the door's properties as you wish.
    
  3. Scale the cube to your liking, but make sure that the X and Y dimensions are the same.
          
  > Note: Subdivision on the door box doesn't work
          
  4. Make a new cube or duplicate the existing cube (which we'll call cube 2). Next, click on cube 1 and go to the "Open Pos Box" object selector, and selected cube 2.
    
  5. Position cube 2 as you like. DON'T TOUCH THE DOOR OR COLLISION PROPERTIES OR IT'LL BUG OUT!
    
  6. Click on "Export Collisions" and save the file. This will export both the doors.
    
## 3. Mark all selected as Collision tool
  
  ### 3.1. Operator Location
  
  1. Tools Panel (Open with T key) –> MTS/IV Tab –> MTS/IV Collision Tools -> (MTS/IV) Mark all selected collision
    
  ### 3.2. Usage
    
  1. Select the cubes you want to use as collision or door boxes
    
  2. Click on the operator search result. This should bring a popup with two options, "Collision" and "Door".
    
  3. If you want to mark the selected boxes as collision boxes, select "Collision".
           
     If you want to mark the selected boxes as door hitboxes, select "Door". 
           
     This is will set the "Collision" or "Door" property of the cubes as true.
     One thing you have to make sure to do is to manually set the Open Pos Box of the door hitboxes. This is will not be automatically set.