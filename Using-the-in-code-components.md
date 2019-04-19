The main code for the scene is in the file ecsMain.js located in JS\Client there you can find an init method allowing you to personnalise your scene more in depth.

Currently threr are 8 systems and 21 components

The most basic things we would need in order to run the application would be a renderer, a camera, a scene, and a controllable character

To set this up we first create the entitys :

* the camera :
`ent = new entity();
		ent.addComponent(new cameraComponent());
		this._entitys[ent._entityId]=ent;`

in those few lines we create an entity containing a camera, lastly we store the entity

* the renderer
`let ent = new entity();
		ent.addComponent(new renderComponent());
		this._entitys[ent._entityId]=ent;`

Here we create an entity and add a renderer component

* the scene
`let ent = new entity();
		ent.addComponent(new sceneComponent());
		this._entitys[ent._entityId]=ent;`

Hereby we create a new entity add a scene component and store it;

* the player
`ent = new entity();
		ent.addComponent(new playerComponent());
		ent.addComponent(new moveLeftComponent());
		ent.addComponent(new moveRightComponent());
		ent.addComponent(new moveDownComponent());
		ent.addComponent(new moveUpComponent());
		this._entitys[ent._entityId]=ent;`

The player needs more components each one saying if he is moving in a specific direction

Now we need a few systems to get this working :

* a rendering system 
`this._systems["_renderingSystem"] = renderingSystem.getInstance();
		this.addComponents(this._systems._renderingSystem,this._entitys[Object.keys(this._entitys)[0]]);
		this.addComponents(this._systems._renderingSystem,this._entitys[Object.keys(this._entitys)[1]]);
		this.addComponents(this._systems._renderingSystem,this._entitys[Object.keys(this._entitys)[2]]);`

Hereby we add a system to our system list (which will be executed every frame)
Then we add All the components of our scene (here the camera,the scene and the renderer)

the addComponents method takes two parameters 
1. a system which here is the rendering system
2. a list of components here stored in an entity 

Every system also has a static getInstance method with which prevents from having multiple systems of the same type and allows us to get the single running instance of this system

* a object adding system which adds the mesh of our player component to the scene
`this._systems["_addObjectSystem"] = addObjectSystem.getInstance();
		this.addComponents(this._systems._addObjectSystem,this._entitys[Object.keys(this._entitys)[3]]);
		this._systems._addObjectSystem._injectedSystems["renderingSystem"] = this._systems._renderingSystem;`

This system needs the rendering system so it's an injected system

* an event management system :
`this._systems["_eventsSystem"] = eventsSystem.getInstance();
		this.addComponents(this._systems._eventsSystem,this._entitys[Object.keys(this._entitys)[3]]);
		`
The event management system takes care of all the keyboard events and checks if something has happend in the program which causes a change it updates the program

* a moving system which allows us to steer our cube
`this._systems["_moveSystem"] = moveSystem.getInstance();
		this.addComponents(this._systems._moveSystem,this._entitys[Object.keys(this._entitys)[3]]);`

This updates the components if for instance our player is moving up it states our player to move up and shows the player at its new position

You can always play around with the other components and systems

Those are the available things that SchnitzlerEngine provides at the moment.