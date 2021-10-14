# File translation standards:

TSCN --> JSON
1. Most things in tscn are stored as nodes, we will have a different structure
1. "Nodes" should be an array called objects
1. Attributes that don't need to be added:
	1. node: 
		* type, z_index, collision_mask, collision_layer, contacts_reported, contact_monitor, linear_damp, angular_damp, scale, any data about edges
	1. ext_resource: type
1. Objects/variables that don't need to be added:
	1. gdscene
	1. Edges node and its resources
1. Replace 'parent' with 'type' when it makes sense (When parent is 'warpgate', add that, but not '.')
1. Some attributes aren't within the [ ... ] but if they are directly below they still apply to the object above. Example: 
	* [node name="Sol System" instance=ExtResource( 5 )]
	* position = Vector2( 148.049, 407.134 )	
	* ^ Position is included in that object
1. Make sure to add position to object like above, but don't include Vector2, write {x: 148, y: 407}
1. ext_resource --> links as an array of objects, for things like links with reference ids
1. Replace instance=ExtResource( 5 ) with link=5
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