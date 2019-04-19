In order to achieve mesh importation to the scene you can modify a file called 3DModels.json which is located in JS/Client/Ressources

The file is writen like this :

`let meshesToImport = {
	"lowPolyTreeNr1" : 	{
					"path" : "assets\\3d\\trees\\lowPolyTree-1.fbx",
					"position" : {"x":0,"y":-0.1,"z":0}
				}
};`

a 3d model (here named lowPolyTreeNr1) has two properties :
1. a path which is the way to the location of the 3d model (all 3d models are located in assets\3d\
2. à position which states the position where it will be rendered in the engine

the application currently only supports fbx files

Let's say  we wish to add another 3d model named lowPolyModel located at 5 -0.1 0 we would have to add it the following way :

`let meshesToImport = {
	"lowPolyTreeNr1" : 	{
					"path" : "assets\\3d\\trees\\lowPolyTree-1.fbx",
					"position" : {"x":0,"y":-0.1,"z":0}
				},
"lowPolyModel" : 	{
					"path" : "assets\\3d\\lowPolyModel.fbx",
					"position" : {"x":5,"y":-0.1,"z":0}
				}
};`

and that's it