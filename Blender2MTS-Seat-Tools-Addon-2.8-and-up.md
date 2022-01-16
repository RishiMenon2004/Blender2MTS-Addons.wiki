# Instructions:

## 1. Installation

  ### 1.1. Installing the addon

  > NOTE: Please note that this will not work on any version below 2.8!

  1. Edit —> Preferences —> Add-ons

  2. On the top of the window, click on "Install..."
    
  3. Select the "mts_seat_pos_2-8X_2-9X.py" file and click install

## 2. Using the addon
  
  ### 2.1. Navigating to the panel
    
  1. Create an object (any solid or empty works)
    
  2. Go to the "Object Properties tab"
      
  ![2.8+](https://i.imgur.com/aP8EOoi.png)
  
  3. Scroll down until you find the "MTS/IV Seat Properties"
      
  ![2.8+](https://i.imgur.com/mrmZaWQ.png)

  ### 2.2. Making seats
    
  1. With the object selected click on the "Seat" checkbox to set it as true. There you go! You have an object marked as a seat marker

  2. Set the seat's properties and the dismount offset.

  3. The offset is relative to the object, To understand this, read the below table

     |       Name      | X |  Y  |  Z  |
     |-----------------|---|-----|-----|
     |    Object Pos   | 3 | -10 |  2  |
     | Dismount Offset | 1 |  2  | -1  |
     |   Dismount Pos  | 4 | -8  |  1  |

     The exported dismount pos is a sum of each of the axis in the Object's position and the offset.

  4. For any of the axis that uses world pos, it'll export that directly without considering it an offset.

  3. Click on "Export Seat Positions" and save the file.

## 3. Seat marker array tool

  ### 3.1. Operator Location

   1. Numbers Panel (Open with N key) –> MTS/IV Tab –> MTS/IV Seat Tools -> (MTS/IV) Seat Marker Array

  ### 3.2. Usage
    
  > NOTE: This only creates an array on the Y axis, so make sure you create a row of seat markers in X axis.

  1. Select the seat marker objects you want to make an array of.

  2. Click on the operator button. This should make a new row of seat markers.

  3. On the bottom left corner, there is a UI panel. If collapsed, then click on the arrow to expand it.

     Inside the panel, you will see 2 properties:
       * Spacing - The gap between each row
       * Count - The number of rows

   4. Adjust the properties to your liking. And that's it!


## 4. Dismount position preview tool

  ### 4.1. Operator Location

  1. Numbers Panel (Open with N key) –> MTS/IV Tab –> MTS/IV Seat Tools -> (MTS/IV) Seat DismountPos Preview

  ### 4.2. Usage
    
  1. Select the seat markers you want preview the seat position of.

  2. Clicking the operator button will create an empty arrow object at the dismount pos of each seat object. You can pan, zoom and orbit around the scene to your heart's content.

  3. This is a modal operator so you have to either left/right click or press esc to get out of it.

     When you press either of these keys, it will also remove all the dismountPos markers.