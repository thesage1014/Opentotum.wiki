Fusion 360 CAM Setting

With [Autodesk Fusion 360](https://www.autodesk.com/campaigns/fusion-360-for-hobbyists)'s 'Manufacturing' workflow, you can generate CAM gcodes. Fusion 360 is free for students and hobbyists.

Model your object using the “Model” section (you can also import files modeled with other programs).

Go to “CAM” section. Click on “Setup”: Here You can setup the origin, the orientation, the dimensions of on the stock.
In this section be careful the zero point have to be on the left-bottom corner, and the “Z” direction have to be concordant to the z direction of the printer (the tip of the arrow is where the bit enters).

Generate the toolpaths. You can choose to create 2D or 3D paths. You can find generic resources online on how to do that in Fusion.

Select the tool from the list or generate a new one, for example `Samples/1/8" Flat Endmill`

After you generate toolpaths you have to postprocess the gcode.

Download the FABtotum's CAM postprocessor [Here](https://raw.githubusercontent.com/FABtotum/FAB_Configs/master/Autodesk%20Inventor%20%26%20Fusion%20360%20CAM/FABcnc.cps)

Unzip it and copy the .cps file in Fusion 360's folder.

    Path for Win: C:\Users\{username}\AppData\Local\Autodesk\webdeploy\production\{randomID}\Applications\CAM360\Data\Posts
    Path for Mac: Macintosh HD ▸ Applica ▸ Fusion360 ▸ Contents ▸ Libraries ▸ Applications ▸ CAM360 ▸ Data ▸ Posts

In the Post Process menu, under Post Configuration, select `RepRap / FABcnc`

It can be helpful to change the output folder. Upload the file to FABui under Make/Mill and follow [[these instructions|hello-world-cnc]] from there.
