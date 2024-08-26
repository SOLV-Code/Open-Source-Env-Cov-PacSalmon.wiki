## Purpose

Even the most polished plots are still limited to page or screen. Interactive tools like Shiny Apps allow us to get closer to the data and look at it in different ways, but turning data series into tangible, physical objects can encourage even more active engagement. With the increasing accessibility of 3D printing this is becoming feasible on a small scale, and you can use R for the first step.


## Step-By-Step Guide

### Step 1: Use R to generate an *.stl file

* Plot the time series of interest in R, exploring various options for smoothing and rescaling
* Use the [ts2persp()](https://raw.githubusercontent.com/SOLV-Code/FigRs/master/3D%20Prints/Time%20Series/FUNCTION_r2stlMOD.R) custom function to convert a single time series into a surface plot with a base to stand on.
* Use the [](https://raw.githubusercontent.com/SOLV-Code/FigRs/master/3D%20Prints/Time%20Series/FUNCTION_r2stlMOD.R) custom function to convert the surface plot into an *.stl file. *Note:* this function is modified from [this original version](http://drianwalker.com/r2stl.r), which has since evolved into a [CRAN package](https://cran.r-project.org/web/packages/r2stl/index.html).


[This script](https://github.com/SOLV-Code/Open-Source-Env-Cov-PacSalmon/blob/main/CODE/5_Create_3D_Prints.R) loads the required functions and creates a few stl files (PDO, ONI, NPGO). 

![PerspScreenshot](https://github.com/user-attachments/assets/fb9c3c98-4bdd-4143-8cac-dd101d5af35b)


### Step 2: Check and clean up the surface object

* Check your stl file using an stl viewer: [ViewSTL](https://www.viewstl.com/) is browser-based and you can just drop in your file. 
* Import your stl into an stl editor to polish up the design. We use [Blender](https://www.blender.org/). Note that Blender is extremely powerful and 
has a very steep learning curve, but to do a little polishing of the 3D print you only need a [few basic functions](https://github.com/SOLV-Code/Open-Source-Env-Cov-PacSalmon/wiki/Tangible-Data:-3D-Prints#blender-tips--shortcuts). 

The modifications you need to make to your stl file will depend on the specific materials and printer you are working with:

* *Powder&Laser*: Printers that use laser to melt the shape out of plastic powder can create much finer surface details, such as small text. These laser-based prints can also be hollow, and hollowing them out reduces the cost (less material used).
* *Filaments*: Printers that build the object using layers of melted plastic (like squeezing a tube of toothpaste) need larger text and a solid base.

![BlenderScreenshot](https://github.com/user-attachments/assets/1c4a4710-c344-4d5a-9450-f0ec7683fe22)


### Step 3: Find a 3D Printing service to work with

* There are many online services for 3D printing (e.g., [CraftCloud](https://craftcloud3d.com/), [ProtoLabs](https://www.protolabs.com/), [Xometry](https://www.xometry.com/)). These have a wide variety of printing technology and materials to choose from. If you want prints with fine detail, you'll likely need one of the laser-based options these services provide. The downside is that these may have substantial turn-around time (weeks to months), which can add up when you are fixing a design by printing prototypes. Shipping charges and customs fees can also add up quickly when you are only doing a few prints at a time.

* Local 3D print shops are starting to pop up in more locations. If there is one in your area, you can avoid the time-delay and costs of shipping, plus they'll provide much more help with fixing up your 3D objects. The downside is that selection of printing technology and materials will be more limited than the large online services. The prints below were done by [3DSmith in Vancouver](https://www.3dsmith.ca/).

![3dprints_cropped](https://github.com/user-attachments/assets/3be6fb3d-3831-4d39-b9e4-7f7d3689fa58)






# Blender Tips & Shortcuts

*To be included*

https://raw.githubusercontent.com/nachazo/blender-cheat-sheet/main/blender-cheat-sheet.png