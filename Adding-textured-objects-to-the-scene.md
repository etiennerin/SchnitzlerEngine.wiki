There is a file called map.json which is located in JS\Client\Ressources which allows us to add our custom shapes

This file is written like so :

`let mapToImport = {
	"object1":{
		"type" : "CubeGeometry",
		"material" : "grassTextureNr1",
		"size" : {"x":1,"y":1,"z":1},
		"position":{"x":3,"y":0.5,"z":0}
	}
};`

where Object1 is the object you want to import
An object has several properties :
* type is the THREE type of the object 
* material is the material referenced in the textures.json file located in JS\Client\Ressources  (see below)
* size is the dimension of the object here 1 1 1 
* position is where the object will appear in the engine

The textures.json file is made like the following :

`let texturesToImport = {
	"grassTextureNr1" : "assets\\textures\\grass-1.dds"
};`

you just have to give a name(grassTextureNr1 here in the example) and a path("assets\\textures\\grass-1.dds" here in the example) to your texture 
adding another texture would be done like this :

`let texturesToImport = {
	"grassTextureNr1" : "assets\\textures\\grass-1.dds",
"myTexture" : "assets\\textures\\myTexture.dds"
};`

only DDS files are supported at the moment

So if we wish to add another object to the scene we'd have to do something like this :

`let mapToImport = {
	"object1":{
		"type" : "CubeGeometry",
		"material" : "grassTextureNr1",
		"size" : {"x":1,"y":1,"z":1},
		"position":{"x":3,"y":0.5,"z":0}
	}
	"object2":{
		"type" : "CubeGeometry",
		"material" : "myTexture",
		"size" : {"x":1,"y":1,"z":1},
		"position":{"x":-3,"y":0.5,"z":0}
	}
};`

that settles it.