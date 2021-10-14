# File translation standards:

TSCN --> JSON
1. Most things in tscn are stored as nodes, we will have a different structure
1. "Nodes" should be an array called objects = [{name='', type=''},{etc}]
1. [ ext_resource ] --> links [{object}, {object}]
	* ^Add all ext_resource into one array
1. File should look at a basic level like this:
	``` 
	{	
		links: [
			{
				path="res://Sandbox/Scenes/GalaxyMaps/GalaxyMapNode.tscn",
				type: "PackedScene",
				id:1
			},
			{
				path: "res://Sandbox/Sprites/SpaceObjects/Asteroid.png",
				type: "Texture",
				id:2
			},
		]
		objects: [
			{
				name: "Sol System",
				link: 1,
				position: {x:5, y:6}
			},
			{
				name: "Asteroid1",
				type: "Asteroid",
				img: 2,
				position: {x:50, y:60}
			},
		],
	} 
	```
1. Some attributes aren't within the [ ... ] but if they are directly below they still apply to the object above. Example: 
	* [node name="Sol System" instance=ExtResource( 5 )]
	* position = Vector2( 148.049, 407.134 )	
	* ^ Position is included in that object
1. Objects/variables that don't need to be added:
	1. gdscene
	1. editable
	1. Edges node and its resources
1. Attributes that don't need to be added:
	1. node: 
		* type, z_index, collision_mask, collision_layer, contacts_reported, contact_monitor, linear_damp, angular_damp, scale, materialSignatureNodePath, collisionShapeNodePath, any data about edges
1. Replace 'parent' with 'type' when it makes sense (When parent is 'warpgate', add that, but not '.', 'Nodes', 'Node2D', etc)
1. position = Vector2(5,6) --> {x:5, y:6}
1. instance=ExtResource( 5 ) --> link=5
1. script=ExtResource( 5 ) --> script=5
1. resource=ExtResource( 5 ) --> img=5
1. destinationSolarSystemName = "Sirius System" --> to = "Sirius System"
1. Round any numbers to save time 196.7749 --> 197
1. ext_resource types:
	* Texture --> img
	* PackedScene --> json
	* Script --> script
# This is a list of files that have to be translated:
* ## Scenes
	* ### GalaxyMaps
		* GalaxyMapAlpha.tscn
		* GalaxyMapBeta.tscn
		* GalaxyMapEdge.tscn
		* GalaxyMapGamma.tscn
		* GalaxyMapNode.tscn
		* GalaxyMapNodeSprite.cs
	* ### Ships
		* ColonyShip.tscn
		* Thruster.cs
		* Thruster.tscn
		* Turret.tscn
		* VelocityRecord.cs
	* ### SolarSystems
		* Yennefer System.tscn
		* Wolf 359 System.tscn
		* Sol System.tscn
		* Sirius System.tscn
		* Quaid System.tscn
		* Luyten System.tscn
		* Kruger System.tscn
		* Kepler 438 System.tscn
		* Indi System.tscn
		* Groombridge System.tscn
		* Cygni System.tscn
		* Barnard's Star System.tscn
		* Aquarii System.tscn
		* Alpha Centauri System.tscn
	* ### SpaceObjects
		* WarpGate.tscn
		* TurbulenceField.tscn
		* TurbulenceField.cs
		* SpaceObject.tscn
		* Torpedo.tscn
		* LargeBody.tscn
		* LargeBody.cs
		* GravityWell.tscn
		* AsteroidSpawnLauncher.tscn
		* AsteroidSpawnLauncher.cs
		* AsteroidDebris.tscn
		* Asteroid.tscn
	* ### UIScenes
		* SubsystemInfoPanel.tscn
		* ShipSelectPanel.tscn
		* ShipSelectPanel.cs
		* ShipInfoPanels.tscn
		* ShipInfoPanels.cs
		* SensorsSubsystemInformationPanel.tscn
		* SensorsSubsystemInformationPanel.cs
		* PropulsionSubsystemInfoPanel.tscn
		* PropulsionSubsystemInfoPanel.cs
		* MissionAccomplishedUI.tscn
		* DefenceSubsystemInformationPanel.tscn
		* DefenceSubsystemInformationPanel.cs
	* ### VFX
		* RegularExplosion.cs
		* RegularExplosion.tscn
		* ThursterParticles.tscn
		* UFODriveParticles.cs
		* UFODriveParticles.cs
	* GameCore.tscn
* ## Scripts
	* ### Galaxy
		* GalaxyMapNodeData.cs
		* GalaxyMapNode.cs
		* GalaxyMapEdgeData.cs
		* GalaxyMapEdge.cs
		* GalaxyMap.cs
	* ### SpaceObjects
		* WarpGate.cs
		* Torpedo.cs
		* SpaceObject.cs
		* SpaceMaterialSignature.cs
		* IHasScanSignature.cs
		* IHasCollisionRadius.cs
		* IDamageReceiver.cs
		* AsteroidDebris.cs
		* Asteroid.cs
	* ### UIScripts
		* MissionAccomplishedUI.cs
	* GameCore.cs