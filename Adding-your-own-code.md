If you'd like to add your own improvements to SchnitzlerEngine, here is the way to go :

The programe is based on an ecs pattern : Entity,Component, System

Components are located in JS\Client\Components
Systems are located in JS\Client\Systems

à component should only contain datas and therefor be composed of only a constructor(for the attributes). For instance if you want to add a red light :
`class directionalLightComponent
{
	constructor()
	{
		this._object = new THREE.DirectionalLight( 0xffffff, 0.75 );
		this._addScene = false;
	}
}`

every mesh is stored in an _object property and an _addScene property allows to the addObjectSystem to add it to à group

Entitys are only here to make the link between the systems and the components but you can add your own assemblages of entity in the JS\Client\Entity folder
for instance a player with already moving components :
`class playerAssemblage extends entity
{
	constructor()
  {
  	this.addComponents(new moveUpComponent());
    this.addComponents(new moveDownComponent());
    this.addComponents(new moveLeftComponent());
    this.addComponents(new moveRightComponent());
  }
}`

Systems are the core of this program because they make all the calculation and they are executed once per frame 
A system is composed of several methods :
* execute which is called every frame
* getInstance which is a singleton that ensures that only one instance of a selected system is running at a time

but you can add other methods depending on your needs.

Mostly I tried to avoid going through every system every frame by putting several if statement that would prevent the execute method from doing all the operation if it was not necessary.

Every new assemblage,system,component needs to be added in the main.js file located in the JS folder

Unit tests are also available in the folder JS\Tests\Spec

Tests were writen in jasminejs if you don't have any knowledge with jasminejs don't worry it's not very hard to learn.

In order to write a test for your code you have to create a new file in the Spec folder and add it to the test array in the mainTest.js file

then you can run the specRunner.html to see if the spec works

Keep in mind that all things listed here are only recommandations 