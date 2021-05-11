# Instructions:

## 1. Installation

  1.1. Installing the addon (2.8 and above)

    1.1.1. Edit —> Preferences —> Add-ons

    1.1.2. On the top of the window, click on "Install..."
    
    1.1.3. Select the "Blender2MTS - Instrument Tools.zip" file and click install

## 2. Using the addon (2.8 and above)
  
  2.1. Making instruments
    
    2.1.1. Numbers Panel (Open with N key) –> MTS/IV Tab –> MTS/IV Instrument Tools -> (MTS/IV) Add Instrument

    2.1.2. This should add a vertical plane to the scene at 0, 0, 0.
           Position it, scale it, rotate it, but never apply the transformations, and don't go to edit mode ever!
           
    2.1.3. Adjust the hudPos and hudScale using the panel in Properties Panel –> Object Properties –> MTS/IV Instrument Properties

   Object Properties tab
      
   ![2.8+](https://i.imgur.com/aP8EOoi.png)

   MTS/IV Instrument Properties

   ![2.8+](https://i.imgur.com/wTjYlNu.png)

## 3. Hud Pos Tool

  3.1. Operator Location

    3.1.1. Numbers Panel (Open with N key) –> MTS/IV Tab –> MTS/IV Instrument Tools -> (MTS/IV) Instrument HudPos

  3.2. Useage

    3.2.1. Select the instrument object you want to edit the hudPos and hudScale.

    3.2.2. Click on the operator button. This should make an overlay with the hud panel and the instrument
     Note: If you have other instruments, it'll show a square gauge texture with "preview" over it.

    3.2.3. To move the instrument you can click and drag it, or use the arrow keys. The arrow keys make it move 10 px normally, and 1px when holding shift.

    3.2.4. Right clicking the instrument will being a context menu allowing to change the scale and hudX/Y.

    3.2.5. To save the changes, press spacebar or esc.

## 4. Import/Export

  4.1. Location
    
    4.1.1. There are three locations where the import and export buttons can be found.
           1. MTS/IV Instrument Properties Panel in the Properties Panel
           2. MTS/IV Instrument Tools Panel in the MTS/IV tab in the Numbers Panel
           3. File –> Import/Export

  4.2. Import

    4.2.1. Clicking on the import button should open the file browser. Navigate to the vehicle json or the json exported with the addon.
           Click on "Import Instruments" or hit enter.

    4.2.2. After you import it, the addon should create instruments in the right positions/rotations/scales with the hud setup as well.

  4.3. Export

    4.3.1. Clicking on the export button should open the file browser. Navigate to where you want to save the file and set the name.
           Click on "Export Instruments" or hit enter.