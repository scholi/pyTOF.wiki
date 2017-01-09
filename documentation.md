# ITA module
The basics in an example:

`## Loading the module`

`from pyTOF import ITA`

`## Loading the file`

`filename = "Please edit this to the path of your ITA file"`

`A = ITA.ITA(filename)`

`## Getting basic informations`

`print("The ITA image has {N} scans and a size of {x}x{y} pixels".format(N=A.Nscan,x=A.sx,y=A.sy))`

`A.showMassInt()`

`## Retrieving the image for specific masses and scans`

`# This example sum the channels for the mass 33 and 42u and skip the first 10 scans.`

`B = A.getSumImageByMass([33,42],range(10,A.Nscan))`

Please look at https://github.com/scholi/pyTOF/blob/master/doc/pyTOF%20Documentation.ipynb for more details