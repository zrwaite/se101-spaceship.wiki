# File translation standards:

TSCN --> JSON
1. Most things in tscn are stored as nodes, we will have a different structure
2. Attributes that don't need to be added:
	1. node: parent
	2. node: type
	3. ext_resource: type
3. Objects/variables that don't need to be added:
	1. gdscene
	2. startingNodePath
2. Resources should be an array of objects, for things like links
3. 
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