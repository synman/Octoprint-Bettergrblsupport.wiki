![](https://user-images.githubusercontent.com/1299716/147988860-0661226b-612e-41b3-9971-7c7ae3b1b907.png)

## Assumptions

All GCode files for your job have been generated and uploaded to Octoprint

Your machine does not have an adjustable Z axis


## Steps

1. Jog your laser to an area out of the way of where you will be placing your workpiece
1. Place your workpiece
1. Machine Home via Machine Home button
1. Jog X/Y to the same starting point (Datum) you identified in your slicer in relation to the workpiece you've placed
1. Select XY axis in the axis selection panel
1. Set Working Plane Home/Origin (Crosshairs button below the axis selection panel) for XY
1. Adjust your laser focus / z position manually (or via Z jogging if available)
1. Machine Home via Machine Home button
1. Working Plane Home your XY axes (home button in the middle of the jogging panel)
1. Verify your starting point is in the same place you set it in 6.  If it is wrong, go back to step 4
1. (Optional) Use bgs's Framing tool to verify placement / alignment
1. If changes are required go back to step 4
1. Start your job


## Some Notes

If you using Lightburn, I suggest using `Current Position` for your `Start From` setting.  I have had mixed results setting it to `User Origin`.  For reasons I'm not sure of, I've seen it add an offset of 10mm when `User Origin` is selected.

![](https://user-images.githubusercontent.com/1299716/147989349-896f0ac9-fd17-4181-8335-820ee45bde3a.png)


***

![](https://user-images.githubusercontent.com/1299716/147916286-cfd84110-21fd-4bed-852b-800aad2cc897.png)
