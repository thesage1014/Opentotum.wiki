CAM Software
------------

CAM software (Computer Aided Manufacturing) are software to generate gcode.

**List of CAM software**

- [[MakerCAM|http://www.makercam.com/]] Web based software ([[MakerCAM tutorial|http://www.makercam.com/tutorial.html]]) - A MakerCAM postprocessor can be found [[here|https://github.com/alessiocavalieri/MakerCAM2FABtotum]]

- [[Jscut|http://jscut.org/]] Web based software ([[Jscut tutorial|https://swansea.hackspace.org.uk/Tutorials/JSCut]])

- [[HeeksCNC|http://heeks.net/]] Linux/Windows CNC CAD - A HeekCNC postprocessor can be found [[here|https://github.com/imarin2/Fabtotum4Heeks]]

- [[Camotics|http://camotics.org/]]  Gcode simulator ([[manual|http://camotics.org/manual.html]]). This program allows you to verify whether your gcode is valid

- [[Autodesk Fusion 360|http://www.autodesk.com/products/fusion-360/overview]]

For more resources check [[ShapeOko wiki|http://www.shapeoko.com/wiki/index.php/CAM]]

**Required Start Gcode:**

All the milling operations should start with the commands that start the brushless motor:

M3 S10000 ; set starting speed  
G4 S3  ;give it 3 seconds to start the brushless motor.

**Required End Gcode:**

all the milling operations should end with:  

G4 S5 ; five seconds before stopping the mill  
M5 ; stop the milling motor  

If your CAM editor doesn't add those commands, open it with a text editor (ex: notepad, textedit) and add previous codes.
