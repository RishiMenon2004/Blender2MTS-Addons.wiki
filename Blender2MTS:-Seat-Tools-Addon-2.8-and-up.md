# Instructions:

## 1. Installation

  1.1. Installing the addon (2.8 and above)

    1.1.1. Edit —> Preferences —> Add-ons

    1.1.2. On the top of the window, click on "Install..."
    
    1.1.3. Select the "mts_seat_pos_2-8X_2-9X.py" file and click install

## 2. Using the addon (2.8 and above)
  
  2.1. Navigating to the panel
    
    2.1.1. Create an object (any solid or empty works)
    
    2.1.2. Go to the "Object Properties tab"
      
   In 2.8 and above
      
   ![2.8+](https://i.imgur.com/aP8EOoi.png)
  
    2.1.3. Scroll down until you find the "MTS/IV Seat Properties"
      
   In 2.8 and above
      
   ![2.8+](https://i.imgur.com/mrmZaWQ.png)

  2.2. Making seats
    
    2.2.1. With the object selected click on the "Seat" checkbox to set it as true. 
           There you go! You have an object marked as a seat marker

    2.2.2. Set the seat's properties and the dismount offset.
           The offset is relative to the object, so with an object at | X:3 | Y:-10 | Z:2 |,
           and with dismount offset as | X:1 | Y:0 | Z:0 |, the dismount position will be at | X:4 | Y:-10 | Z:2 |

    2.2.3. Click on "Export Seat Positions" and save the file.

## 3. Seat marker array tool

  3.1. Operator Location

    3.1.1. Numbers Panel (Open with N key) –> MTS/IV Tab –> MTS/IV Seat Tools -> (MTS/IV) Seat Marker Array

  3.2. Useage
    
    Note: This only creates an array on the Y axis, so make sure you create a row of seat markers in X axis.

    3.2.1. Select the seat marker objects you want to make an array of.

    3.2.2. Click on the operator button. This should make a new row of seat markers.

    3.2.3. On the bottom left corner, there should be UI panel. If it is collapsed, then click on the arrow to expand it.
           Inside the panel, you will see 2 properties:
             • Spacing - The gap between each row
             • Count - The number of rows

    3.2.4. Adjust the properties to your liking. And that's it!


## 4. Dismount position preview tool

  4.1. Operator Location

    4.1.1. Numbers Panel (Open with N key) –> MTS/IV Tab –> MTS/IV Seat Tools -> (MTS/IV) Seat DismountPos Preview

  4.2. Useage
    
    4.2.1. Select the seat markers you want preview the seat position of.

    4.2.2. When you click on the operator button, it tries to fit in all the objects into frame,
           so make sure you set the view angle to something that is easy to understand what is where.
           (You'll know what I mean when you click it. Oh and you can't change the view when you click the on the button).
           Clicking the button will create an empty arrow object at the dismount pos of each seat object.

    4.2.3. This is a modal operator so you have to either left/right click or press esc to get out of it.
           When you press either of these keys, it will also remove all the dismount pos markers.
           (Again, you'll see what I mean when you use it.)